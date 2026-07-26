# rescuetime-archive

A complete, resumable local archive of everything the RescueTime API will give
back — 12 years of activity at 5-minute resolution — in one SQLite file that
opens directly in [Datasette](https://datasette.io).

**[→ Read the report](https://yaroslavvb.github.io/rescuetime-archive/)**

## Why this exists

RescueTime has no bulk export. The API is the only way out, and it has enough
undocumented behaviour that a naive exporter loses data without ever reporting
an error. The findings that drove this design, all measured rather than read:

- **An unfiltered query silently omits mobile time.** Asking for a day without
  `restrict_source_type` returns, on some days, only the desktop portion — with
  nothing to indicate the phone's hours are missing. On one day an unfiltered
  call reports 13,812 s while `restrict_source_type=mobile` returns a further
  40,321 s. Fetching each source separately costs 3× the requests and is not
  optional.
- **History is rewritten retroactively.** Activity names mutate, and categories
  and productivity scores for 2014 are re-derived under today's rules. Data also
  arrives arbitrarily late. An archive that appends and never revisits diverges
  silently from its source.
- **The API returns byte-identical duplicate rows,** so the obvious primary key
  (timestamp + activity + document) is not unique and an upsert on it discards
  real records.
- **The documented span limits are wrong in both directions,** and rate limiting
  answers HTTP 420, which appears nowhere in the documentation.

## Usage

```bash
export RESCUETIME_API_KEY=...      # rescuetime.com/anapi/manage

./rescuetime_archive backfill      # full history; ~900 requests, ~78 min
./rescuetime_archive daily         # trailing 30 days + expiring feeds
./rescuetime_archive sweep         # re-checksum all history
./rescuetime_archive verify        # prove stored == authoritative
./rescuetime_archive status
```

Every command is idempotent and resumes from its own fetch log, so an
interrupted backfill picks up exactly where it stopped.

Then:

```bash
uv tool install datasette
datasette ~/…/rescuetime.sqlite
```

The scripts are self-contained [`uv`](https://docs.astral.sh/uv/) scripts with
inline PEP-723 dependencies — no virtualenv setup.

## What it captures

Activity intervals (5-minute buckets with app/domain, window title, category,
productivity score and device class), frozen point-in-time daily rollups, the
full reference taxonomy including personal categorization overrides, and the two
feeds that expire upstream — client events (**today only**) and alert triggers
(~4 days). Anything older than those windows was already unrecoverable before
this script existed.

See [SCHEMA.md](SCHEMA.md) for the tables, the invariants, and the API
constraints each one exists to handle.

## Verification

Completeness is proved rather than assumed. A second, independent pass at day
resolution produces an authoritative second-count for every `(day, source)` pair;
`verify` asserts that what was stored matches it exactly. A day that could not be
fetched is never allowed to look like a day with no activity.

## Limits worth knowing before you rely on this

RescueTime will not return sub-5-minute resolution, full URLs (domain only),
per-device attribution of individual rows, or the original categorization of any
day it has since recategorized. Window titles are hard-truncated at 255
characters server-side with no marker, so two long URLs sharing a prefix are
merged upstream and cannot be separated afterwards.

## License

MIT
