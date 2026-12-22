# fomo-instagram-scrape-and-analyze-pipeline

Turns UCSD student-org Instagram accounts into a clean event feed for **FOMO**.

The pipeline scrapes Instagram posts with Playwright, asks Gemini which posts are events (and when and where they happen), removes duplicate events, copies the main images to our own S3 bucket, and pushes the result to FOMO.

```
            ┌──────────────── FOMO (source of truth) ────────────────┐
            │                                                        ▲
     align  ▼                                                        │ push
  ┌──────────────┐   ┌───────────┐   ┌────────┐   ┌──────────┐   ┌───────┐
  │ local        │ → │ scrape    │ → │ AI     │ → │ dedup    │ → │ S3    │
  │ instagram_   │   │ Instagram │   │ analyze│   │ events   │   │ image │
  │ posts table  │   └───────────┘   └────────┘   └──────────┘   └───────┘
  └──────────────┘
```

Every module reads from and writes to one Postgres table, `instagram_posts`. Modules never call each other. The database is how they pass work along.

---

## Quick start

```bash
# 1. Python env
python3.12 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
playwright install firefox

# 2. Config
cp .env.example .env          # then fill in the keys (see "Configuration")
# put your Instagram cookie export at ./instagram_cookies_firefox.json

# 3. Run everything
python app/run_all.py
```

`run_all.py` starts Postgres, creates the tables, and runs each step in order. It stops at the first step that fails and tells you which one.

---

## The pipeline

| # | Step | Script | What it does |
|---|------|--------|--------------|
| 0 | Start Postgres | `docker compose up -d --wait` | Postgres 17 on host port **5439** |
| 1 | Create tables | `Blueprint_db.py` | Creates any missing tables. Existing tables are left as they are. |
| 2 | Align from FOMO | `app/fomo_align/align_from_fomo.py` | Makes the local table match FOMO exactly, ids included |
| 3 | Scrape Instagram | `app/instagram_scraper/sync_ins.py` | Scrolls each account in `tempdata.py` and saves the posts it finds |
| 4 | AI analyze | `app/ai_analyze_service_mutithread/ai_analyze.py` | Gemini labels each post: is it an event, plus title, time and place. Runs 8 threads. |
| 5 | Deduplicate | `app/event_deduplication_module/deduplicate_events.py` | Groups events that start at the same time and lets Gemini pick which ones are the same event |
| 6 | S3 backfill | `app/add_our_own_s3_url/add_our_own_s3_url.py` | Copies event main images to our own S3 bucket |
| 7 | Push to FOMO | `app/fomo_sync/sync_service.py` | Sends only rows that are new or changed |
| 8 | Align again | `app/fomo_align/align_from_fomo.py` | Pulls the pushed rows back, so new local rows get FOMO's ids |

To run one step by hand, use the commands in `useful_command.txt`. Always run them from the repo root so `.env` is found.

### Why align twice?

FOMO is the source of truth, and the scraper can run on any machine.

- The **first align** brings the local table up to date with FOMO, so a fresh machine skips posts that were already scraped or analyzed.
- The **second align** runs after the push. It replaces the local ids with the ids FOMO assigned.

Align only goes from FOMO to local. Local rows that FOMO doesn't have are **deleted**, so anything you never pushed is lost.

---

## Configuration

All settings live in `.env` at the repo root. Use plain `KEY=value` lines only, because Docker Compose reads this file too.

| Variable | Used by | Notes |
|----------|---------|-------|
| `DB_USERNAME`, `DB_PASSWORD`, `DB_HOSTNAME`, `DB_PORT`, `DB_DATABASE` | everything | Defaults are `fomo_instagram_data_pipeline` / `localhost` / `5439` |
| `GEMINI_API_KEY` | AI analyze, dedup | Required |
| `GEMINI_MODEL`, `GEMINI_MODEL_FALLBACK` | dedup | Optional model override |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, `S3_BUCKET` | S3 backfill | `AWS_REGION` defaults to `us-east-1` |
| `FOMO_SYNC_URL` | align, push | For example `http://localhost:8002/sync/instagram-posts` |
| `FOMO_SYNC_API_KEY` | align, push | Shared secret, sent as a Bearer token |
| `FOMO_SYNC_AUTH_MODE` | push | `bearer` (default), `x_api_key` or `authorization_raw` |
| `FOMO_SYNC_BATCH_SIZE`, `FOMO_SYNC_TIMEOUT_SECONDS` | push | Defaults are 250 rows and 300 s |

### Instagram login

The scraper opens a visible Firefox window (Playwright) with a persistent profile stored in `.playwright_instagram_profile/`. It logs in with cookies exported from your own Firefox session:

1. Log in to Instagram in Firefox.
2. Export the cookies as JSON and save the file as `instagram_cookies_firefox.json` in the repo root.
3. To change which accounts get scraped, edit `TARGET_URLS` in `app/instagram_scraper/tempdata.py`.

The cookie file and the browser profile are gitignored. Keep it that way.

---

## Database

The only table is `instagram_posts` (defined in `Blueprint_db.py`). Each post is one row, unique on `(profile_username, post_shortcode)`.

The columns come in groups:

- **Scraped**: url, caption, comments, image urls, post time
- **AI**: `is_event`, `event_title` (50 characters max), `event_start_at` / `event_end_at`, `location`, `confidence`, `ai_analyzed`
- **Dedup**: `is_duplicated`. `null` means not decided yet, `false` means this is the canonical post, `true` means it is a duplicate. Once set to `true` or `false`, the value never changes, so a published event never disappears from FOMO.
- **S3**: `own_s3_url_for_main_image`

Useful commands:

```bash
docker compose down        # stop Postgres, keep the data
docker compose down -v     # stop Postgres and wipe the data
psql "postgresql://fomo_instagram_data_pipeline:fomo_instagram_data_pipeline@127.0.0.1:5439/fomo_instagram_data_pipeline"
```

There is also a throwaway test database on port **5440**:

```bash
docker compose --project-directory fomo-instagram-data-pipeline-test up -d
```

---

## How this codebase is built: Contract-Oriented Programming

Most of this code is written by AI agents, and each module is built from a **contract**: a markdown file that states the module's inputs, outputs and rules. The contract is the spec. The Python file is what the AI "compiles" from it.

```
app/<module>/contract/contract.md   ← the spec (edit this first)
app/<module>/<module>.py            ← the generated implementation
```

House rules:

- **Modules are isolated.** A module never imports code from another module in `app/`. The only shared code is `Blueprint_db.py`. If you need a helper from another module, copy it in.
- **Change the contract, then the code.** If the behavior isn't in the contract, it isn't part of the system.
- **Keep code plain.** Code reads top to bottom, function signatures have types, and logic uses explicit `for` loops and `if` statements instead of clever one-liners.

The full idea is written up in [`contract_oriented_programming_principle.md`](contract_oriented_programming_principle.md). The overall pipeline contract is in [`app/contract.md`](app/contract.md).

---

## Repo map

```
.
├── app/
│   ├── run_all.py                        # runs the whole pipeline
│   ├── fomo_align/                       # FOMO → local
│   ├── instagram_scraper/                # Playwright scraper + TARGET_URLS
│   ├── ai_analyze_service_mutithread/    # Gemini event extraction (thread pool)
│   ├── event_deduplication_module/       # Gemini-assisted dedup
│   ├── add_our_own_s3_url/               # image backfill to S3
│   └── fomo_sync/                        # local → FOMO
├── Blueprint_db.py                       # SQLAlchemy model + session (shared)
├── docker-compose.yml                    # Postgres (port 5439)
├── fomo-instagram-data-pipeline-test/    # test Postgres (port 5440)
├── useful_command.txt                    # one-line commands for each step
└── contract_oriented_programming_principle.md
```
