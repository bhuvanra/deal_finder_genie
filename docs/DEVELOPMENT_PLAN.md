# Deal Finder Genie — Development Plan

Goal: a web app that regularly pulls current **deals, price drops and offers** from Walmart, Amazon,
Best Buy, eBay, Home Depot, Lowe's, Costco and Target, normalises them, tracks price history, and
shows them in a searchable deals feed with alerts. Hosted on an **IONOS Linux VPS without Docker**.

See [API_RESEARCH.md](API_RESEARCH.md) for the data-source research and [DATA_STRATEGY.md](DATA_STRATEGY.md) for the API-vs-scraping decision and per-retailer source chain.

## 1. Architecture

```
                 ┌───────────── IONOS VPS (Ubuntu 24.04 LTS) ─────────────┐
 Internet ──443──► Nginx (TLS via certbot) ──► Gunicorn+Uvicorn: FastAPI  │
                 │                               │  (web UI + REST API)    │
                 │                               ▼                         │
                 │   systemd: dealgenie-worker   PostgreSQL 16 (prices,    │
                 │   (APScheduler / RQ jobs) ──► products, deals, users)   │
                 │          │                    Redis (cache, queue,      │
                 │          ▼                    rate-limit buckets)       │
                 │   Connectors ──HTTPS──► Walmart.io · Amazon Creators ·  │
                 │                         BestBuy · eBay · SerpApi ·      │
                 │                         BigBox/Unwrangle · Apify · Keepa│
                 └─────────────────────────────────────────────────────────┘
```

**Stack (one language, easy to run without Docker):**
- **Python 3.12**, **FastAPI**, **SQLAlchemy 2 + Alembic**, **httpx** (async), **Pydantic v2** settings.
- **PostgreSQL 16** (with `pg_trgm` for fuzzy search) and **Redis 7**.
- Jobs: **APScheduler** in a dedicated worker process (simple), or **RQ** if you need parallel
  workers later.
- Frontend: server-rendered **Jinja2 + HTMX + Tailwind** (no Node build on the server). A React/Next
  SPA can come later and use the same REST API.
- Process management: **systemd** units. Python env: **uv** or `venv`. Reverse proxy: **Nginx**.
  TLS: **certbot**.

## 2. Core domain model

| Table | Key columns |
|---|---|
| `retailers` | id, slug (walmart, amazon…), name, affiliate_tag, enabled |
| `products` | id, retailer_id, retailer_sku, upc/gtin, title, brand, category, image_url, url, affiliate_url |
| `price_snapshots` | product_id, price, list_price, currency, in_stock, captured_at, source (connector name) |
| `deals` | id, product_id, deal_price, reference_price, discount_pct, deal_type (sale, clearance, rollback, lightning, open_box, coupon), score, starts_at, expires_at, first_seen, last_seen, is_active |
| `watchlists` / `alerts` | user_id, query or product_id, target_price / min_discount, channel (email, Telegram, push) |
| `connector_runs` | connector, started_at, finished_at, items, errors, quota_used |

**Product matching across retailers:** match on UPC/GTIN first, then on brand + model number, then on
fuzzy title (`pg_trgm`). This drives the "same item is cheaper at X" comparison.

## 3. Connector design (the most important abstraction)

```python
class Connector(Protocol):
    name: str                     # "walmart_official", "homedepot_serpapi" …
    retailer: str                 # "walmart"
    rate_limit: RateLimit         # req/sec + daily quota (Redis token bucket)
    async def fetch_deals(self, ctx) -> AsyncIterator[RawOffer]: ...
    async def search(self, query: str, ctx) -> AsyncIterator[RawOffer]: ...
    async def lookup(self, sku_or_upc: str, ctx) -> RawOffer | None: ...
```
- Each connector maps its vendor payload to one `RawOffer` Pydantic model. A shared pipeline then
  **normalises → upserts product → appends snapshot → runs deal detection**.
- Connectors are enabled and configured in `config/connectors.yaml` plus env secrets, so you can
  swap vendors (e.g. Home Depot via SerpApi ↔ BigBox) without code changes.
- Built in: retries with exponential backoff, circuit breaker, per-connector **quota accounting**
  (critical for paid vendors), and a raw-payload sample log for debugging.

**Connector rollout order:**
1. Best Buy (official, free, has the best deal filters, easiest auth). Use it to prove the pipeline.
2. eBay Deal + Browse API.
3. Walmart.io Affiliate API (needs approval and RSA signing).
4. Amazon Creators API (needs Associates approval), plus Keepa for history and lightning deals.
5. Home Depot (SerpApi or BigBox) and Lowe's (Unwrangle).
6. Costco and Target (Apify actors), best-effort.
7. Optional: SerpApi Google Shopping for cross-store price checks on hot items.

## 4. Deal detection and scoring
A product counts as a **deal** when any of these hold:
- the retailer flags it (sale / rollback / clearance / lightning / open box), or
- `price <= list_price * (1 - min_discount)` (default 20 %), or
- `price <= 0.85 × median(price, last 30 days)` (needs history), or
- `price == all-time low` from our own snapshots or Keepa.

`score = w1·discount_pct + w2·(drop vs 30-day median) + w3·all_time_low + w4·rating·log(reviews) − w5·age_hours`
Deals expire when a later snapshot shows the price back above the threshold, or after a TTL.

## 5. Scheduling (respect quotas)
| Job | Frequency |
|---|---|
| Official "deal feeds" (Best Buy onSale, eBay Deal API, Walmart Trending, Amazon deals) | every 30–60 min |
| Category sweeps (paid vendors) | 1–4× per day, sized to the monthly budget |
| Re-price watched / hot products | every 15–60 min (Amazon display rules need ≤ 24 h freshness) |
| Expire stale deals, recompute scores | every 10 min |
| Alerts dispatcher | every 5 min |
| Nightly: DB vacuum/backup (`pg_dump` to IONOS S3 Object Storage), snapshot roll-ups | daily |

## 6. Features by phase

**Phase 0: Setup (≈ 2–3 days)**
- Repo skeleton, settings, Alembic, pre-commit (ruff, mypy), pytest, GitHub Actions CI.
- Provision the VPS: `deploy/provision.sh` (apt packages, Postgres, Redis, Nginx, firewall, user, venv).

**Phase 1: MVP (≈ 2 weeks)**
- Connector framework, plus Best Buy, eBay and Walmart connectors.
- Pipeline, price history, deal detection.
- Web UI: deals feed (filters: retailer, category, min discount, price range, sort by score/newest),
  search, product page with price-history chart.
- REST API: `/api/deals`, `/api/products/{id}`, `/api/search`, `/api/health`.
- Deployed to IONOS with systemd + Nginx + HTTPS.

**Phase 2: Coverage (≈ 2 weeks)**
- Amazon Creators API + Keepa; Home Depot, Lowe's, Costco and Target via vendors.
- Cross-retailer product matching and a "best price across stores" view.
- Admin page: connector health, quota usage, last run, error samples.

**Phase 3: Users and alerts (≈ 1–2 weeks)**
- Accounts (email magic link), watchlists, price-target alerts by email (SMTP / Amazon SES) and Telegram bot.
- Daily digest email. Affiliate link rewriting.

**Phase 4: Hardening**
- Caching (Redis) for hot pages, rate limiting, Sentry or self-hosted GlitchTip, Prometheus node
  exporter + Uptime Kuma, log rotation, backups with restore drill, load test.

## 7. Deployment on IONOS VPS (no Docker)
- OS: **Ubuntu 24.04 LTS**. Size: 4 vCPU / 8 GB (2 vCPU / 4 GB is enough for an MVP).
- IONOS **Cloud Panel firewall**: allow 22 (your IP only), 80, 443. Plus `ufw` on the host. `fail2ban`.
  SSH keys only.
- Layout: `/opt/dealgenie/{app,venv,releases}`, run as system user `dealgenie`, env file
  `/etc/dealgenie/dealgenie.env` (chmod 600).
- systemd units: `dealgenie-web.service` (gunicorn -k uvicorn.workers.UvicornWorker),
  `dealgenie-worker.service` (scheduler), and `dealgenie-backup.timer`.
- Nginx site with gzip, static file caching, `proxy_pass http://127.0.0.1:8000`. Certbot `--nginx`.
- Deploy: GitHub Actions → SSH → `deploy/deploy.sh` (git pull or rsync release, `uv sync`,
  `alembic upgrade head`, `systemctl restart`), with health-check rollback.
- Point a domain's DNS A record at the VPS IP (managed in IONOS DNS).

## 8. Accounts and keys to request now (lead time)
| Account | Lead time |
|---|---|
| Best Buy developer key | instant to 1 day |
| eBay developer + eBay Partner Network | instant (production keys need a short form) |
| Walmart.io Affiliate (and Impact) | days to weeks, needs approval |
| Amazon Associates → Creators API | needs approval and qualifying sales |
| SerpApi / Traject BigBox / Unwrangle / Apify | instant (paid; start on free/trial tiers) |
| Keepa API | instant (paid) |

## 9. Risks
- **API access approvals** (Walmart, Amazon) can block MVP coverage. Start with Best Buy and eBay.
- **Scraping-vendor breakage and cost:** keep connectors swappable and track quota per connector.
- **ToS and display rules:** show "price as of" timestamps and affiliate disclosures, and honour cache limits.
- **Single VPS:** nightly off-box backups, documented rebuild via `provision.sh`.
