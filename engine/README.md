# FitCheck engine

The Python package `fitcheck`: domain types, the verdict rules, one adapter per slot (closet store, tagger, cutout, try-on, weather, calendar, stylist), the HTTP API the web app calls and the `fitcheck` CLI the agent skill drives.

## Run it

```sh
cd engine
uv sync --all-extras        # every adapter's dependencies; the core needs none of them
uv run fitcheck serve       # API on http://localhost:8000, offline on fakes by default
uv run fitcheck --help      # serve, health, scan, judge, week, chat, render, closet, add, forget, seed and openapi, all printing JSON
```

With nothing configured, the engine keeps closets in SQLite under `.fitcheck/` at the repo root, tags with a color-only fake, uses a fixture week and pastes garments flat for try-on, so a fresh clone runs with no accounts or GPU.

## Run it offline

No API keys, accounts or GPU are needed. With no env vars set, the defaults are `FITCHECK_STORE=sqlite`, `FITCHECK_TAGGER=fake`, `FITCHECK_CUTOUT=none`, `FITCHECK_TRYON=overlay`, `FITCHECK_WEATHER=fixture`, `FITCHECK_CALENDAR=fixture` and `FITCHECK_STYLIST=template`, so every command below works on a fresh clone using fakes and fixtures:

```sh
uv run fitcheck seed        # load demo/closet.json into the SQLite closet
uv run fitcheck health      # confirm which adapter fills each slot
uv run fitcheck week        # fixture forecast and calendar
uv run fitcheck judge --tags '<GarmentTags JSON>'
```

## CLI commands

Every command prints JSON to stdout; adapters come from the same `FITCHECK_*` env vars as the server. Exit codes: `2` invalid input, `3` adapter unavailable, `4` not found, `1` other errors.

| Command | What it does |
| --- | --- |
| `serve [--host] [--port] [--reload]` | Run the HTTP API (default `0.0.0.0:8000`) |
| `openapi OUT` | Write the OpenAPI contract as JSON to `OUT` |
| `health` | Show the adapter in every slot |
| `scan IMAGE [--cutout PATH]` | Cut out and tag a garment photo; stores nothing |
| `judge (--image PATH \| --tags JSON \| --url URL) [--owner] [--lat --lon]` | Verdict for a candidate: BUY, SKIP or TRY_WITH |
| `week [--owner] [--lat --lon]` | Forecast and calendar for the coming days |
| `chat MESSAGE [--tags JSON] [--owner] [--lat --lon]` | Ask the stylist one question about the closet |
| `render PERSON GARMENT --region REGION --out PATH` | Render a garment on a person photo |
| `closet [--owner]` | List the closet |
| `add IMAGE [--tags JSON] [--price N] [--owner]` | Add a garment photo to the closet |
| `forget --yes [--owner]` | Delete every garment and image for an owner |
| `seed [--file PATH]` | Load the seed closet (default `FITCHECK_SEED_PATH`) into the configured store |

## Configure it

Every setting is a field in `src/fitcheck/settings.py`, read from a `FITCHECK_<FIELD>` env var or from `engine/.env`. Copy `.env.example` to `.env` (git ignores it) for keys and per-machine values. The presets in `../env/` pick adapters for the open path and the Snowflake path; `make api-open` and `make api-snowflake` load them.

Key environment variables:

| Variable | Default | Purpose |
| --- | --- | --- |
| `FITCHECK_STORE` | `sqlite` | Closet store: `sqlite`, `memory`, `postgres` or `snowflake` |
| `FITCHECK_TAGGER` | `fake` | Garment tagger: `fake` or `openai_compat` |
| `FITCHECK_CUTOUT` | `none` | Background removal: `none` or `rembg` |
| `FITCHECK_TRYON` | `overlay` | Try-on adapter: `overlay`, `remote` or `hf_space` |
| `FITCHECK_TRYON_FALLBACK` | `none` | Try-on adapter used while the first is unavailable: `none`, `overlay`, `remote` or `hf_space` |
| `FITCHECK_TRYON_WORKER_URL` | unset | URL of the remote try-on worker, used when `FITCHECK_TRYON=remote` |
| `FITCHECK_TRYON_WORKER_TOKEN` | unset | Token sent to the remote try-on worker |
| `FITCHECK_TRYON_HF_SPACE` | `franciszzj/Leffa` | Hugging Face Space used when `FITCHECK_TRYON=hf_space` |
| `FITCHECK_HF_TOKEN` (or `HF_TOKEN`) | unset | Hugging Face read token for a larger Space allowance |
| `FITCHECK_WEATHER` | `fixture` | Weather: `fixture` or `open_meteo` |
| `FITCHECK_CALENDAR` | `fixture` | Calendar: `none`, `fixture` or `ics` |
| `FITCHECK_CALENDAR_ICS_URL` | unset | Private iCal address, used when `FITCHECK_CALENDAR=ics` |
| `FITCHECK_STYLIST` | `template` | Stylist: `template`, `openai_compat` or `cortex` |
| `FITCHECK_DATABASE_URL` | `postgresql://fitcheck:fitcheck@localhost:5432/fitcheck` | Postgres URL, used when `FITCHECK_STORE=postgres` |
| `FITCHECK_DATA_DIR` | `.fitcheck/` at the repo root | Where garment images and the SQLite closet live |
| `FITCHECK_SEED_PATH` | `demo/closet.json` | Seed closet for `fitcheck seed` |
| `FITCHECK_DEFAULT_OWNER` | `ricky` | Owner used when a command gets no `--owner` |
| `FITCHECK_VISION_BASE_URL`, `FITCHECK_VISION_API_KEY`, `FITCHECK_VISION_MODEL` | Featherless, unset, `Qwen/Qwen3-VL-8B-Instruct` | OpenAI-compatible vision endpoint for `FITCHECK_TAGGER=openai_compat` |
| `FITCHECK_CHAT_BASE_URL`, `FITCHECK_CHAT_API_KEY`, `FITCHECK_CHAT_MODEL` | Featherless, unset, `Qwen/Qwen3-30B-A3B-Instruct-2507` | OpenAI-compatible chat endpoint for `FITCHECK_STYLIST=openai_compat` |
| `FITCHECK_SNOWFLAKE_*` | unset | Snowflake account, user and credentials for the Snowflake path |


## Change it

`make check` from the repo root runs ruff, mypy in strict mode and pytest; it must pass before a PR. Tests that need a real service are marked `live` and run only with `FITCHECK_LIVE=1`. After changing a route or wire schema, run `make openapi` so the web app's types follow.

Read `../AGENTS.md` for how the modules fit together and the rules every change keeps, and `../docs/adapters.md` before adding an adapter.
