# Hourly API Fetch to Zip

A GitHub Actions workflow ([`.github/workflows/hourly-api-fetch.yml`](.github/workflows/hourly-api-fetch.yml)) that periodically fetches JSON data per category from an API, compresses each response into a `.zip` archive, and commits the snapshots back to the repository.

## How It Works

1. **Schedule / Trigger**: Runs hourly at minute 17 (`cron: '17 * * * *'`) or manually via **Actions → Hourly API Fetch to Zip → Run workflow**.
2. **Start-Time Gating**: Each category in `CATEGORIES` has a start timestamp evaluated in `TIMEZONE`. Categories whose start time has not been reached are skipped unless `IGNORE_START_TIME` is enabled.
3. **Rate-Limit Friendly Delays**: Waits a random delay between `MIN_DELAY_SEC` and `MAX_DELAY_SEC` seconds between category requests.
4. **Retries**: Retries failed requests up to `MAX_RETRIES` times with `RETRY_DELAY_SEC` seconds between attempts.
5. **Archive & Commit**: Saves each response as `<DATA>/<category>/<category>_<YYYY-MM-DD_HH-MM-SS>.zip` and pushes any new files to the repository.

## Configuration

Edit the `env` block in [`.github/workflows/hourly-api-fetch.yml`](.github/workflows/hourly-api-fetch.yml):

| Variable | Description | Default |
| --- | --- | --- |
| `API_BASE_URL` | Base endpoint URL; each URL-encoded category is appended as `/<category>` | `"https://example.com/api/v1"` |
| `DATA` | Output directory in the repository where category folders and zips are stored | `"slu-2025"` |
| `TIMEZONE` | IANA timezone used for start-time checks, filenames, and commit messages | `"Asia/Jakarta"` |
| `MIN_DELAY_SEC` | Minimum random delay (seconds) between fetching categories | `"1"` |
| `MAX_DELAY_SEC` | Maximum random delay (seconds) between fetching categories | `"15"` |
| `MAX_RETRIES` | Number of retries per category on error | `"3"` |
| `RETRY_DELAY_SEC` | Delay (seconds) between retry attempts | `"5"` |
| `IGNORE_START_TIME` | Set to `"true"` to ignore category start times on scheduled runs | `"false"` |
| `CATEGORIES` | JSON object mapping category names (spaces supported) to `YYYY-MM-DD HH:MM:SS` start times | — |

> **Note:** `CATEGORIES` must be valid JSON (no trailing commas).

## Manual Run

When triggering manually via `workflow_dispatch`, the `ignore_start_time` input (default `true`) overrides `env.IGNORE_START_TIME` for that run.
