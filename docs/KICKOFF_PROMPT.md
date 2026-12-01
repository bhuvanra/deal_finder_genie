# Kickoff Prompt (paste into Claude Code / your AI coding assistant)

> Copy everything inside the block below. Run it at the root of this repository.
> Read `docs/API_RESEARCH.md` and `docs/DEVELOPMENT_PLAN.md` first. The prompt refers to them.

```text
You are building "Deal Finder Genie", a production-quality web app that aggregates the latest deals,
price drops and offers from US online retailers (Best Buy, eBay, Walmart, Amazon, Home Depot, Lowe's,
Costco, Target), tracks price history, scores deals, and alerts users. Read docs/API_RESEARCH.md and
docs/DEVELOPMENT_PLAN.md and docs/DATA_STRATEGY.md before writing code and follow them. If they conflict with this prompt, ask me.

## Hard constraints
- Deploy target: a single IONOS Linux VPS (Ubuntu 24.04 LTS), NO Docker. Everything runs natively
  under systemd, behind Nginx with Let's Encrypt TLS.
- Stack: Python 3.12, FastAPI, SQLAlchemy 2 (async) + Alembic, PostgreSQL 16 (pg_trgm), Redis 7,
  httpx (async), Pydantic v2 / pydantic-settings, APScheduler worker process, Jinja2 + HTMX +
  Tailwind (CDN or prebuilt CSS committed; no Node build on the server). Package manager: uv.
- Secrets only via environment (/etc/dealgenie/dealgenie.env); never commit keys. Provide .env.example.
- Every external call goes through a Connector with rate limiting (Redis token bucket), daily/monthly
  quota accounting, retries with exponential backoff + jitter, timeouts, and a circuit breaker.
- Respect affiliate-program display rules: store captured_at on every price, show "Price as of <time>"
  in the UI, and add an affiliate disclosure in the footer.

## Repository layout to create
app/
  main.py                # FastAPI app factory, routers, templates, static
  config.py              # pydantic-settings
  db/ (models.py, session.py) ; alembic/ migrations
  connectors/
    base.py              # Connector protocol, RawOffer model, RateLimit, registry
    bestbuy.py           # official Best Buy Products API (onSale, percentSavings filters)
    ebay.py              # eBay Deal API + Browse API (OAuth client credentials)
    walmart.py           # Walmart.io Affiliate API (consumer id + RSA-signed headers)
    amazon_creators.py   # Amazon Creators API (OAuth 2.0) — stub until credentials exist
    keepa.py             # price history / deals (optional)
    serpapi.py           # generic SerpApi engines: walmart, home_depot, google_shopping
    bigbox.py            # Home Depot via Traject BigBox (alternative)
    unwrangle.py         # Lowe's / Costco / Target via Unwrangle
    apify.py             # Costco / Target Apify actors
  pipeline/ (normalize.py, matching.py, deals.py, scoring.py)
  jobs/ (scheduler.py, tasks.py)
  api/ (deals.py, products.py, search.py, health.py, admin.py)
  web/ (templates/, static/)
  alerts/ (email.py, telegram.py)
config/connectors.yaml   # enable/disable connectors, categories/queries, schedules, budgets
deploy/
  provision.sh           # idempotent: apt install python3.12 postgresql-16 redis nginx certbot ufw fail2ban; create user, dirs, db
  deploy.sh              # pull release, uv sync, alembic upgrade, restart, health-check, rollback
  systemd/dealgenie-web.service, dealgenie-worker.service, dealgenie-backup.service/.timer
  nginx/dealgenie.conf
  README-deploy.md       # step-by-step IONOS instructions (Cloud Panel firewall, DNS A record, SSH keys)
tests/ (unit tests with recorded fixtures for every connector — use respx to mock httpx; no live calls in CI)
.github/workflows/ci.yml (ruff, mypy, pytest with a Postgres+Redis service)

## Data model
retailers, products (retailer_sku, upc/gtin, brand, model, title, category, image_url, url,
affiliate_url), price_snapshots (price, list_price, in_stock, captured_at, source), deals
(deal_price, reference_price, discount_pct, deal_type, score, first_seen, last_seen, expires_at,
is_active), users, watchlists, alerts, connector_runs (items, errors, quota_used).

## Deal logic
A product is a deal if: the retailer flags it (sale/rollback/clearance/lightning/open-box), OR
discount vs list price >= MIN_DISCOUNT (default 20%), OR price <= 0.85 x 30-day median of our
snapshots, OR it is the all-time low. Score =
w1*discount_pct + w2*drop_vs_median + w3*all_time_low + w4*rating*log(1+reviews) - w5*age_hours,
with weights in config. Deactivate a deal when a newer snapshot breaks the condition.
Cross-retailer matching: UPC/GTIN > brand+model > pg_trgm title similarity (threshold configurable).

## Build order (stop and show me a summary + test results after each milestone)
M1  Skeleton: config, DB models, Alembic initial migration, health endpoint, CI, pre-commit.
M2  Connector framework + Best Buy connector + pipeline (normalize → upsert → snapshot → deal detect)
    + scheduler job + unit tests with fixtures. CLI: `python -m app.jobs.run bestbuy --once`.
M3  Web UI: deals feed (filters: retailer, category, min discount, price range; sort by score/new),
    search, product page with a price-history chart (Chart.js via CDN), admin connector-health page.
M4  eBay and Walmart connectors.
M5  deploy/ scripts, systemd units, Nginx config, README-deploy.md. Verify a clean deploy on a
    fresh Ubuntu 24.04 VPS by following the README only.
M6  Amazon Creators + Keepa, SerpApi/BigBox (Home Depot), Unwrangle (Lowe's), Apify (Costco/Target),
    all behind feature flags in connectors.yaml.
M7  Users (email magic link), watchlists, email + Telegram alerts, daily digest, affiliate links.
M8  Hardening: Redis page cache, API rate limiting, structured JSON logging, Sentry/GlitchTip hook,
    nightly pg_dump to S3-compatible storage (IONOS Object Storage) with a restore script.

## Quality bar
- Type hints everywhere; ruff + mypy clean; pytest coverage >= 80% on pipeline/ and connectors/.
- No live network calls in tests. Each connector ships a recorded-fixture test and a
  `--dry-run` mode that prints normalised offers.
- Where an API detail is uncertain (endpoint path, field name, auth header), check the vendor's
  official docs. If you can't, isolate it behind a clearly marked TODO and a config value instead of guessing.

Start with M1 now. First show me the planned file tree and the pyproject.toml dependencies, then implement.
```
