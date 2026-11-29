# Provenance: Florida 2026 Special Session D

This repo is the archive of one finished legislative session: **Florida 2026 Special Session D**
(OpenStates session id `2026D`, 2026-04-28 to 2026-05-01). It holds only that session's folder:

    country:us/state:fl/sessions/2026D/

| | |
|---|---|
| Bills | 6 |
| Files | 16 |
| Bills with roll-call votes | 4 |
| OpenStates' count when copied | 6 (API 2026-11-27 (FL pull)) |
| Source | the raw history: [`govbot-history/fl-legislation-scraper`](https://github.com/govbot-history/fl-legislation-scraper) |
| Source commit | [`6a4f7f2ff236bf1edaaafae242dc14d4613e3aca`](https://github.com/govbot-history/fl-legislation-scraper/tree/6a4f7f2ff236bf1edaaafae242dc14d4613e3aca) (2026-06-01T13:32:51+00:00) |
| Built on | 2026-11-29 |

**How it was built**

- The source commit above is the last scrape that held this session. Its `_data/fl/` was formatted
  by Govbot's formatter (`actions/format/main.py`, govbot main at [`c254de996cd164a123d0a7739968c4c5d13cc50a`](https://github.com/chihacknight/govbot/tree/c254de996cd164a123d0a7739968c4c5d13cc50a)) into an empty repo.
- `backfill_logs.py` then replayed every scrape in the source repo (351 scrapes), so
  **`first_seen` = the date of the first scrape that had the item**.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
