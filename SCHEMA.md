# RescueTime archive — schema

`~/drive.unsynced/rescuetime/rescuetime.sqlite`, written by
[`rescuetime_archive`](rescuetime_archive). Ordinary SQLite: opens in Datasette,
`sqlite3`, or DuckDB's `sqlite` extension with no conversion step.

Raw gzipped API responses are kept forever under
`~/drive.unsynced/rescuetime/raw/YYYY/MM/`. Every table below is reconstructible
from those files; the reverse is not true, so they are the real record.

> **Location matters.** The DB is deliberately outside `~/drive` and `~/Dropbox`.
> It is a multi-hundred-MB WAL-mode file rewritten daily — exactly the workload
> that wedged the Google Drive sync engine on 2026-07-25.

## Design principles

Each of these exists because of something the API actually does, not because of
a general preference.

| Principle | Forced by |
|---|---|
| Surrogate `id`, never a natural key | The API returns **byte-identical duplicate rows** — 79 groups in this archive. A natural-key upsert discards them. |
| Per-day *replace*, never append or merge | Activity names, categories and productivity scores are **rewritten retroactively**. An appended archive diverges silently. |
| Separate authoritative checksum table | The only way to detect a retroactive edit or a late arrival is to re-ask and compare. |
| Per-**source** checksums, not per-day | An unfiltered query **omits mobile time entirely** on some days. A per-day baseline would flag correct data as broken and hide the real gap. |
| Fetch log keyed by (endpoint, params, instant) | Resumability, and failures kept as history rather than overwritten. |
| Content-hashed snapshots for reference data | Those endpoints have no server-side history; re-snapshotting daily costs one row per actual change. |

## Tables

### `intervals` — the facts

One row per 5-minute bucket × activity × document × device class. 3.2 M rows.

| Column | Type | Notes |
|---|---|---|
| `id` | INTEGER PK | Surrogate. **Not** `(ts, activity, document)` — that tuple is not unique. |
| `day` | TEXT | `YYYY-MM-DD`, local wall clock. The replace key and the main filter. |
| `ts` | TEXT | `YYYY-MM-DDTHH:MM:SS`, naive local, always on a 5-minute boundary. |
| `source` | TEXT | `computers` \| `mobile` \| `offline`. Fetched as three separate passes. |
| `seconds` | INTEGER | Time spent in this bucket. |
| `activity` | TEXT | App name or bare domain. **Mutable** — RescueTime renames these retroactively. |
| `document` | TEXT | Window or page title; the literal `No Details` when absent. **Hard-truncated at 255 chars upstream, unmarked.** |
| `category` | TEXT | Sub-category (`Editing & IDEs`), *not* the top-level overview bucket. |
| `productivity` | INTEGER | `-2`…`2`. Reflects *current* rules applied to all history. |
| `fetched_at` | TEXT | When this day's snapshot was pulled. |

Indexes: `(day, source)` — the replace key; `(ts)`; `(activity, seconds)` — covering,
turns a full-archive activity rollup from seconds into milliseconds.

### `day_source_totals` — the completeness proof

Authoritative seconds per `(day, source)`, from an independent day-resolution
pass. **This is the baseline `verify` compares against.**

| Column | Notes |
|---|---|
| `day`, `source` | Composite PK |
| `api_seconds` | What the API says the total is |
| `checked_at` | Last sweep that confirmed it |
| `prev_seconds`, `changed_at` | Set when a re-sweep finds a *different* total — i.e. a late arrival or a retroactive edit |

The invariant, and the whole point of the table:

```sql
SELECT t.day, t.source, t.api_seconds, COALESCE(SUM(i.seconds),0) AS stored
FROM day_source_totals t
LEFT JOIN intervals i ON i.day = t.day AND i.source = t.source
GROUP BY t.day, t.source
HAVING stored != t.api_seconds;          -- must be empty (today excepted)
```

### `day_totals` — what a naive archive would have lost

Same sweep, *without* `restrict_source_type`. Not authoritative and not used for
verification — kept because the gap against `day_source_totals` measures the data
an unfiltered single-pass archive silently drops (28 days, ~98 hours here).

```sql
SELECT t.day, t.api_seconds AS unfiltered, s.secs AS true_total
FROM day_totals t
JOIN (SELECT day, SUM(api_seconds) secs FROM day_source_totals GROUP BY day) s
  ON s.day = t.day
WHERE s.secs > t.api_seconds;
```

### `fetch_log` — resumability and the watermark

Every request attempt. PK `(endpoint, params_key, fetched_at)`, so a retry after
a failure adds a row rather than erasing the failure.

`params_key` is canonical, e.g. `kind=document;src=mobile;2019-06-01..2019-06-15`.
A chunk is considered done when a row exists with `ok=1` for its key — which is
why an interrupted backfill resumes exactly where it stopped, and why `--refresh`
is needed to deliberately re-pull.

### `daily_summaries` — frozen rollups

RescueTime's own 59-field daily summary, stored whole as JSON in `raw`.

PK `(day, snapshot)`: a new row appears only when the content hash changes, so a
day that gets recategorized upstream produces a *second* row instead of
overwriting the original. These are genuinely different from re-deriving totals
from `intervals`, because `intervals` reflects today's rules — the frozen rollup
is the only surviving trace of how a day was scored at the time.

### `ref_snapshots` — taxonomy and configuration

PK `(endpoint, sha256)`. 13 endpoints with no server-side history: `categories`,
`overviews`, `productivities`, `device_types`, `devices`, `schedules`, `goals`,
`alerts`, `profile_entities`, `users`, `users/settings`, `accounts`,
`taxonomies/overview_tree`.

`profile_entities` is the interesting one — the personal categorization overrides,
which appear in no other surface and are what explain why a given row carries the
score it does.

### `categories`

The current taxonomy flattened out of the latest `categories` snapshot: 117 rows
mapping `id → name, short_name, overview_id, overview_name, score`. Needed to
interpret the integers stored elsewhere.

### `client_events` — capture-or-lose-forever

`/api/resource/user_client_events` returns **today only** and ignores pagination.
Every past day of it is already unrecoverable, which is why the daily job fetches
it first, before anything that might fail. Includes `ip_geo` (city / region /
country), a coarse travel signal. PK is a content hash — the API supplies no id.

### `alert_triggers`

Alert firings. Upstream window is roughly 4 days; not backfillable.

### `documents` — the search dimension

Distinct window titles with first/last seen and totals (435 k rows), plus an FTS5
index over `(document, activity)` with triggers.

Deliberately **not** an FTS index over the 3.2 M fact rows: that costs ~2 GB and
indexes millions of copies of `Google Chrome — No Details`. Searching the
dimension and joining back is smaller and faster.

## Operations

```bash
rescuetime_archive backfill    # 2014-04-01 → today; ~900 requests, ~78 min
rescuetime_archive daily       # ephemeral feeds, trailing 30 days, changed days
rescuetime_archive sweep       # re-checksum all history (~596 requests)
rescuetime_archive verify      # assert stored == authoritative
rescuetime_archive status      # coverage, watermark, row counts
```

Ordering inside `daily` is not arbitrary: expiring feeds first, then the trailing
window, then any day the sweep flagged as changed, then rollups and reference
snapshots. A non-zero exit means something is genuinely wrong — a day that could
not be fetched must never be indistinguishable from a day with no activity.

### API constraints the schema is built around

Measured, not documented — the published error strings are wrong in both directions.

| `resolution_time` | Max inclusive span | What the error claims |
|---|---|---|
| `minute` (5-min buckets) | 31 days | "1 month" |
| `hour` | 93 days | "3 months" |
| `day` | 366 days | "3 months" ✗ |
| `week` | 31 days | "3 months" ✗ |
| `month`, `year` | never valid | documented, but dead |

Chunks are **15 days**, not 31: a 60-second gateway timeout bites well before the
span cap, and the same 30-day query can succeed at 59 s once and 504 the next
time. Rate limiting answers **HTTP 420** (undocumented, absent from the API docs
entirely), clears in ~5 minutes, and is cost-weighted — no throttling was
observed in ~300 requests kept at or under 31-day spans.

Silent-failure traps worth knowing: an invalid `restrict_source_type` returns 200
with the *unfiltered* dataset; a reversed date range returns 200 with `rows: []`,
indistinguishable from a genuine gap; and `restrict_thing` **drops a column from
the response schema**, so any positional parser silently mis-maps its fields.
`rescuetime_archive` reads columns by name from `row_headers` for this reason.
