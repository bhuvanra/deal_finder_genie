# Deal Finder Genie: Data Acquisition Strategy (APIs vs Scraping)

## Decision
**API-first hybrid.** Use official APIs wherever they exist. For the big-box retailers with no
API, **buy** data from a scraping vendor rather than building scrapers ourselves. **Build**
our own scrapers only for "easy" sites (Shopify, WooCommerce, pages with JSON-LD) and for retailers
where a vendor becomes too expensive *and* our own scraper proves reliable.

Why:
| Factor | Official API | Vendor (SerpApi / BigBox / Unwrangle / Apify) | Own scraper |
|---|---|---|---|
| Cost | Free | Pay per call/result | "Free", but proxies cost $50–300/mo plus developer time |
| Reliability | High | Medium-high (vendor fixes breakage) | Low on big retailers (Akamai/HUMAN block datacenter IPs like IONOS) |
| Legal/ToS risk | Lowest (licensed) | Medium (vendor takes the technical risk) | Highest (ToS breach, anti-bot circumvention) |
| Affiliate revenue | Yes | Can still add affiliate links | Risk of an affiliate ban if the retailer detects scraping |
| Maintenance | Low | Low | High (selectors and anti-bot measures change) |

## Per-retailer plan
| Retailer | Primary source | Fallback | Fetch scope | Frequency |
|---|---|---|---|---|
| Best Buy | Official API (`onSale=true`, `percentSavings>N`) + Open Box API | none | All on-sale items by category | Hourly |
| eBay | Deal API + Browse API | none | Deal events + keyword watchlist | Hourly |
| Walmart | Walmart.io Affiliate API (trending, search, rollback/clearance) | SerpApi `walmart` engine until approval | Deal keywords + trending | 1–2 h |
| Amazon | Creators API (once Associates is approved) | Keepa API (deals + price history) | Keepa deals feed + watchlist ASINs | 1–2 h |
| Home Depot | Vendor: SerpApi `home_depot` or BigBox | Own Playwright scraper of "Special Buy" pages (later, optional) | Special Buys, clearance keywords | 2–4× / day |
| Lowe's | Vendor: Unwrangle | Apify actor | Weekly deals / clearance searches | 2× / day |
| Costco | Vendor: Apify Costco actor | Unwrangle | Monthly savings / "Online-only" deals | 1× / day |
| Target | Vendor: Apify Target actor | Unwrangle | Top deals / clearance | 2× / day (best effort) |
| Long tail (Shopify/WooCommerce/JSON-LD stores) | **Own scraper** (generic adapters) | none | Sale items only (`compare_at_price > price`) | 2–4× / day |

**Scope rule:** never crawl full catalogs from a vendor. Query only deal pages and deal keywords
("clearance", "rollback", "special buy", category plus "sale"), and re-check only items that are
already deals or on a user watchlist. This keeps vendor spend predictable.

## Rollout
1. **Phase A, $0 data cost (weeks 1–3).** Best Buy, eBay, and the generic Shopify/WooCommerce/JSON-LD
   adapter (start with about 50 curated stores). Proves the pipeline, deal scoring and UI.
   Apply for Walmart.io, Amazon Associates and eBay Partner Network **on day 1**.
2. **Phase B, big-box via vendors (weeks 3–6).** SerpApi (Walmart interim + Home Depot), Unwrangle (Lowe's),
   Keepa (Amazon). Turn on the official Walmart and Amazon connectors as approvals arrive, and
   retire the interim vendor calls.
3. **Phase C, Costco and Target (weeks 6–8).** Apify actors, behind feature flags.
4. **Phase D, cost optimisation (ongoing).** For any retailer where vendor spend is over about $75/mo, prototype
   our own Playwright deal-page scraper with residential proxies. **Switch only if** it holds a ≥ 95 %
   success rate over 14 days at a lower total cost (including proxies and maintenance time).

## Architecture requirements
- Each connector declares `kind: api | vendor | scraper`, a `retailer`, a `priority`, and a monthly budget.
- A **per-retailer source chain** (primary → fallback). If the primary's success rate drops below 80 % or its budget
  runs out, the scheduler fails over automatically and flags it on the admin page.
- Per-connector metrics: success rate, items/run, new deals/run, cost/run, **cost per new deal**.
- Own scrapers: polite rate limits, robots.txt check, logged-out pages only, prefer embedded JSON
  (JSON-LD / `__NEXT_DATA__`) over HTML selectors, contract tests against saved HTML fixtures.
- Playwright runs natively on the VPS (no Docker). Allow about 400 MB per browser context and cap concurrency at 4 on an 8 GB plan.

## Budget (estimate, monthly)
| Item | Phase A | Phase B–C |
|---|---|---|
| IONOS VPS (4 vCPU / 8 GB) | ~$15 | ~$15 |
| Official APIs | $0 | $0 |
| SerpApi | $0 (free 250) | $25–75 |
| Unwrangle / Apify | $0 | $20–60 |
| Keepa | n/a | ~€49 |
| **Total** | **~$15** | **~$110–200** |

## Compliance checklist
- Show a "Price as of <timestamp>" label and an affiliate disclosure on every deal. Keep the cache TTL under 24 h for Amazon.
- Use only affiliate links issued by each program, and follow each program's display rules.
- No logged-in scraping, no CAPTCHA solving on our own scrapers, honour 403/429 with back-off.
- Legal review before a commercial launch.

## Success metrics
Deals/day per retailer, median price freshness, connector success rate, cost per new deal,
false-deal rate (deals that were not real discounts), click-through rate on affiliate links.
