# Deal Finder Genie — Data Source / API Research

_Researched: November 2026. Prices, quotas and terms change often: confirm each one on the
provider's own site before you rely on it. Items marked **(verify)** could not be confirmed
from an official source during research._

## TL;DR

| Retailer | Official public API? | Best route | Cost |
|---|---|---|---|
| **Walmart** | Yes: Walmart.io **Affiliate API** (search, item lookup, trending, recommendations, reviews) | Official API, with SerpApi Walmart engine as backup | Free once approved (needs a partner application) |
| **Amazon** | Yes: **Creators API** (OAuth 2.0). It replaced **PA-API 5.0**, which Amazon deprecated on May 15 2026 | Creators API for live prices; Keepa for price history | Free with an Associates account (usage tied to referral sales) **(verify)**; Keepa from about €49/mo |
| **Best Buy** | Yes: **Best Buy Developer API** (Products, Categories, Stores, Open Box, Recommendations) | Official API. Supports `onSale=true` and `percentSavings` filters | Free key, about 50k calls/day at 5 req/s **(verify)** |
| **eBay** | Yes: **Browse API** and **Deal API** (Buy APIs) | Official API | Free, 5,000 calls/day per API (more after eBay's "Application Growth Check") |
| **Home Depot** | No | SerpApi `home_depot` engine, Traject **BigBox API**, or **Unwrangle** | Paid. BigBox from about $18/mo; SerpApi from $25/mo |
| **Lowe's** | No | **Unwrangle** Lowe's API, or an Apify actor | Paid (credit based) |
| **Costco** | No | **Apify** Costco actors (about $1–2 per 1k results), or your own Playwright scraper | Paid / DIY |
| **Target** | No (internal "RedSky" API only) | Apify Target actors or a managed scraper | Paid. Keys rotate, so it breaks often |
| **Cross-retailer** | n/a | **SerpApi Google Shopping** engine (price comparison across stores) | Free 250 searches/mo; $25/1k; $75/5k |

**Bottom line:** Walmart, Amazon, Best Buy and eBay can be built on **official, free APIs**. Home Depot,
Lowe's, Costco and Target have **no public API**, so you need either a paid scraping-API vendor
or your own scraper (more ToS risk and more upkeep). Design the app around a **pluggable
"connector" interface** so you can swap these vendors without rewriting anything.

---

## 1. Official retailer APIs (start here: free and stable)

### Walmart: Walmart.io Affiliate API
- Portal: https://walmart.io (Affiliate API section).
- Endpoints the community wrappers use: **Search**, **Item lookup** (by item ID / UPC),
  **Paginated items** (catalog crawl by category), **Trending**, **Recommendations**, **Reviews**,
  **Taxonomy**.
- Auth: a **Consumer ID** plus an **RSA private key** that signs each request
  (`WM_CONSUMER.ID`, `WM_CONSUMER.INTIMESTAMP`, `WM_SEC.KEY_VERSION`, `WM_SEC.AUTH_SIGNATURE` headers).
- Access needs a partner/affiliate application and approval. It returns **national online catalogue
  prices only** (no per-store inventory).
- Reference wrapper: [WIOpy (Python)](https://pypi.org/project/WIOpy/).
- **Deal signal:** `msrp` vs `salePrice`, `clearance`, `rollback` flags, Trending feed.

### Amazon: Creators API (successor to PA-API 5.0)
- PA-API 5.0 was **deprecated on May 15 2026**
  ([Amazon notice](https://webservices.amazon.com/paapi5/documentation/)). Legacy calls now return 403.
- The Creators API uses **OAuth 2.0** (no more SigV4). PA-API code has to be rewritten, not just reconfigured.
- Needs an **Amazon Associates** account. Access and throttle limits have historically scaled
  with referral revenue **(verify the current Creators API rules)**.
- **Deal signal:** `Offers.Listings.Price.Savings`, `SavingBasis` (list price), deal badges.
- **Price history:** [Keepa API](https://keepa.com/api-docs/). Token-metered, from about €49/mo, no
  free tier. Gives price/sales-rank history and Lightning Deals. It is the best source for
  "all-time-low" detection.

### Best Buy: Developer API
- Portal: https://developer.bestbuy.com. Free key, about **50,000 calls/day, 5 calls/sec**
  ([api-evangelist catalog](https://raw.githubusercontent.com/api-evangelist/best-buy/refs/heads/main/plans/best-buy-plans-pricing.yml), **verify**).
- Strong deal support: `products(onSale=true&percentSavings>30)`, `regularPrice`, `salePrice`,
  `dollarSavings`, plus an **Open Box** (Buying Options) API.
- Historically refused keys for free-email domains, so register with a domain email if possible.

### eBay: Browse API and Deal API
- https://developer.ebay.com. **5,000 calls/day** each on the default tier
  ([eBay call limits](https://developer.ebay.com/develop/api/buy/api_call_limits)). Higher limits
  come after the Application Growth Check.
- **Deal API** gives eBay's curated deal items and events. **Browse API** does keyword/category search
  with price filters.
- OAuth client-credentials flow (application token).

## 2. Retailers without public APIs: third-party data vendors

| Vendor | Covers | Notes |
|---|---|---|
| [SerpApi](https://serpapi.com/pricing) | Walmart, Home Depot, Google Shopping, Amazon, eBay | One key for many engines. Free 250 searches/mo (50/hr); Starter $25/1k; Developer $75/5k; Production $150/15k. Offers a "U.S. Legal Shield". |
| [Traject Data BigBox API](https://trajectdata.com/ecommerce/big-box-api/) | Home Depot (product, search, reviews, category) | From about $18/mo ([pricing](https://trajectdata.com/pricing)). Sister product **Rainforest API** covers Amazon. |
| [Unwrangle](https://docs.unwrangle.com) | Home Depot, Lowe's, Costco, Target, Walmart, and more | Credit based. Includes store-location and inventory endpoints ([blog](https://www.unwrangle.com/blog/scrape-store-locations-data/)). |
| [Apify actors](https://apify.com/parseforge/costco-scraper) | Costco, Target, Lowe's, and others | Pay per result (about $1–2 per 1k). Quality varies by actor author, so pin to well-maintained actors. |
| Build your own (Playwright) | Anything | Cheapest per call, but you own anti-bot handling, proxies, breakage and ToS risk. Not recommended for v1. |

**Costco:** No public API. The Apify actors return price, member-only flags, item number and specs
([parseforge](https://apify.com/parseforge/costco-scraper), [sian.agency](https://apify.com/sian.agency/costco-data-scraper)).
Some prices are members-only.

**Target:** No public API. Scrapers call the internal **RedSky** API, whose keys rotate without notice
([ScrapingBee guide](https://www.scrapingbee.com/blog/how-to-scrape-target/)). Treat it as best-effort.

## 3. Community deal feeds (optional enrichment)
- **Slickdeals**: has RSS feeds for its frontpage and forum searches. The feed format and permitted
  use were **not verified** during research; read the ToS before ingesting.
- **Keepa** deals endpoint (Amazon price drops), above.
- **Retailer weekly ads** (Home Depot, Lowe's and Costco publish weekly or monthly savings pages).
  Reaching them still means using a scraping vendor.

## 4. Legal and compliance notes
- The official APIs come with **affiliate program terms**: attribution, link formats, price-display
  freshness (Amazon requires showing a price timestamp and refreshing it within 24 h), and caching limits.
  Build cache TTLs and "price as of" timestamps in from day one.
- Scraping vendors move the technical risk to the vendor, but the retailers' ToS still apply to how
  you **use and display** the data. Get legal advice before a commercial launch.
- Prefer affiliate links (Walmart via Impact, Amazon Associates, eBay Partner Network, Best Buy
  via CJ/Impact **(verify)**). That is also the app's monetisation path.

## 5. Hosting: IONOS VPS (no Docker)
- IONOS VPS Linux plans offer Ubuntu, Debian, AlmaLinux and Rocky
  ([vpsbenchmarks](https://www.vpsbenchmarks.com/hosters/ionos)). Plan names and prices vary by region
  and promotion. **Recommended: 4 vCPU / 8 GB RAM / 240 GB** (VPS L class, about $15/mo) for app + Postgres + workers.
  A 2 vCPU / 4 GB plan works for an MVP.
- Run natively with **systemd** services, **Nginx** reverse proxy, **Let's Encrypt** (certbot),
  **PostgreSQL 16** and **Redis**. All are installed with `apt`.

## Sources
- [Walmart CLI (Go) README](https://pkg.go.dev/github.com/tamnd/walmart-cli)
- [WIOpy, a Walmart.io Python wrapper](https://pypi.org/project/WIOpy/)
- [Amazon PA-API 5.0 docs / deprecation notice](https://webservices.amazon.com/paapi5/documentation/)
- [WordPress forum: PA-API deprecation](https://wordpress.org/support/topic/pa-api-deprecation-by-jan-31-2026/)
- [Create plugin v2.4.0 release notes (Creators API uses OAuth 2.0)](https://create.studio/releases/create-plugin-2-4-0)
- [Free Amazon Product API (2026)](https://apiserpent.com/blog/free-amazon-product-api)
- [Best Buy plans (api-evangelist)](https://raw.githubusercontent.com/api-evangelist/best-buy/refs/heads/main/plans/best-buy-plans-pricing.yml)
- [Best Buy: no keys for free email (2016)](https://www.apievangelist.com/2016/03/30/best-buy-will-not-issue-api-keys-to-free-email-accounts-and-wants-to-get-to-know-your-company/)
- [eBay Buy API call limits](https://developer.ebay.com/develop/api/buy/api_call_limits)
- [eBay Partner Network: optimizing and automating](https://epnpartnernetwork.ebay.com/solutions/step-4-optimizing-and-automating)
- [SerpApi pricing](https://serpapi.com/pricing)
- [SerpApi Home Depot API blog](https://serpapi.com/blog/using-the-home-depot-search-api-from-serpapi/)
- [Traject BigBox API](https://trajectdata.com/ecommerce/big-box-api/) · [Traject pricing](https://trajectdata.com/pricing)
- [Unwrangle docs](https://docs.unwrangle.com) · [Unwrangle Home Depot API](https://docs.unwrangle.com/homedepot-product-data-api) · [Unwrangle Lowe's guide](https://unwrangle.com/blog/how-to-scrape-lowes)
- [Apify Costco scraper (parseforge)](https://apify.com/parseforge/costco-scraper) · [Apify Costco (sian.agency)](https://apify.com/sian.agency/costco-data-scraper) · [Apify Costco (datascrapers)](https://apify.com/datascrapers/costco-scraper)
- [ScrapingBee: scraping Target](https://www.scrapingbee.com/blog/how-to-scrape-target/) · [Threshr RedSky wrapper](https://github-redirect.dependabot.com/Graqr/Threshr)
- [Keepa API docs](https://keepa.com/api-docs/) · [Keepa API guide (Nexscope)](https://www.nexscope.ai/blog/keepa-api-guide)
- [IONOS VPS on vpsbenchmarks](https://www.vpsbenchmarks.com/hosters/ionos) · [IONOS VPS review 2026](https://bestusavps.com/reviews/ionos/)
