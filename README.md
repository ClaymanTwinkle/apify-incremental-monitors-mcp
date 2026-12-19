# Kesar Incremental Monitors — Hosted REST APIs, Remote MCP & n8n Templates

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-claymantwinkle-apify-incremental-monitors-mcp-f56406c7/badge.svg)](https://www.tensorblock.co/mcp/servers/github-claymantwinkle-apify-incremental-monitors-mcp-f56406c7)

A unified collection of **Hosted REST APIs (RapidAPI & Zyla API Hub)**, **Remote Streamable HTTP MCP servers**, **n8n 1.x workflow templates**, and **production scraping notes** covering **19 lightweight, pure-HTTP data monitors**:

> **Prefer plain HTTP REST without an Apify account?** Four flagship APIs are live on **RapidAPI** and **Zyla API Hub** with instant free tiers / trials and standard JSON responses.
>
> **Prefer scheduled `onlyNew` / `onlyChanged` monitoring or MCP?** All 19 Actors run on Apify Store with zero start fee and **`$0` event charge on quiet runs when nothing changed**.

No local install, no headless browser bloat (most run at `256–512 MB` RAM in 2–6 seconds), no upstream logins required.

---

## Hosted REST APIs (RapidAPI & Zyla API Hub — No Apify Account Required)

Call directly via standard HTTPS `GET` requests using your existing **RapidAPI** or **Zyla API Hub** key (also callable via Zyla's official MCP marketplace at `https://mcp.zylalabs.com/mcp`):

| API | Endpoints & Highlights | RapidAPI Hub | Zyla API Hub |
|---|---|---|---|
| **App Store and Google Play Intelligence API** | App Store reviews **beyond the 500 RSS cap** (184 stores), 1–5 star histograms, developer replies, Google Play cursor-paginated reviews & live ASO keyword rankings + autocomplete | [RapidAPI](https://rapidapi.com/QitianChen/api/app-store-and-google-play-intelligence-api) (`$0` / 50 req, `$19` / 2.5k) | [Zyla](https://zylalabs.com/api-marketplace/data+%26+analytics/app+store+and+google+play+intelligence+api/17015) (8d free trial) |
| **Apple Podcasts and Host Emails API** | Search Apple Podcasts, Top Charts & RSS feeds to extract direct host emails with automatic **Acast / Anchor / Transistor proxy-alias filtering**, `activeWithinDays` filter & Podcasting 2.0 transcripts | [RapidAPI](https://rapidapi.com/QitianChen/api/apple-podcasts-and-host-emails-api) (`$0` / 30 req, `$19` / 1k) | [Zyla](https://zylalabs.com/api-marketplace/search+%26+discovery/apple+podcasts+and+host+emails+api/17016) (8d free trial) |
| **Chrome Web Store Extensions and Leads API** | Search extensions & extract exact active user counts, 1–5 star rating histograms, **Manifest V2 / V3** version filter, public developer emails & paginated negative/all reviews | [RapidAPI](https://rapidapi.com/QitianChen/api/chrome-web-store-extensions-and-leads-api) (`$0` / 30 req, `$19` / 1.5k, `$49` / 6k) | [Zyla](https://zylalabs.com/api-marketplace/search+%26+discovery/chrome+web+store+extensions+and+leads+api/17017) (8d free trial) |
| **Shopify Store Catalog and Tech Stack API** | Extract Shopify store / collection / product catalogs with native currency, true `compare_at_price` discounts & stock; plus HTTP + DoH DNS tech stack detection across 115+ frameworks, analytics, CDNs & email hosts | [RapidAPI](https://rapidapi.com/QitianChen/api/shopify-store-catalog-and-tech-stack-api) (`$0` / 50 req, `$19` / 2.5k) | [Zyla](https://zylalabs.com/api-marketplace/commerce+%26+ecommerce/shopify+store+catalog+and+tech+stack+api/17018) (8d free trial) |

**Example (App Store reviews beyond 500 cap via RapidAPI):**
```bash
curl "https://app-store-and-google-play-intelligence-api.p.rapidapi.com/v1/app-intelligence/app-store/reviews?app=310633997&country=us&limit=20&offset=600" \
  -H "x-rapidapi-key: YOUR_RAPIDAPI_KEY" \
  -H "x-rapidapi-host: app-store-and-google-play-intelligence-api.p.rapidapi.com"
```

---

## Quick Connect (Remote MCP Server)

Connect directly via Apify's hosted Streamable HTTP MCP endpoint (`Authorization: Bearer <APIFY_TOKEN>` or Apify OAuth 2.1).

### 1. Core Blue-Ocean 5-Tool Pack (Patents, SEC EDGAR, Podcasts, GitHub, Polymarket & Kalshi)

**Claude Code:**
```bash
claude mcp add --transport http kesar-monitors \
  "https://mcp.apify.com/?tools=actors,docs,kesar_chen/google-patents-monitor,kesar_chen/sec-edgar-filings-monitor,kesar_chen/apple-podcasts-monitor,kesar_chen/github-trending-releases-monitor,kesar_chen/prediction-markets-tracker" \
  --header "Authorization: Bearer YOUR_APIFY_TOKEN"
```

**Cursor / Claude Desktop / Cline / Windsurf (`mcp.json`):**
```json
{
  "mcpServers": {
    "kesar-incremental-monitors": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=actors,docs,kesar_chen/google-patents-monitor,kesar_chen/sec-edgar-filings-monitor,kesar_chen/apple-podcasts-monitor,kesar_chen/github-trending-releases-monitor,kesar_chen/prediction-markets-tracker",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

### 2. Focused Remote MCP Connectors (Official MCP Registry & Glama)

Each vertical is published individually to the **Official MCP Registry** (`io.github.ClaymanTwinkle/*`) and indexed on **Glama** so clients can load only the tools they need (landing page: [claymantwinkle.github.io/apify-incremental-monitors-mcp](https://claymantwinkle.github.io/apify-incremental-monitors-mcp/)):

| Connector | Registry Name | Glama Listing | Remote Endpoint |
|---|---|---|---|
| **Google Patents Monitor** | `io.github.ClaymanTwinkle/google-patents-monitor` | [Glama](https://glama.ai/mcp/connectors/io.github.ClaymanTwinkle/google-patents-monitor) | `https://mcp.apify.com/?tools=kesar_chen/google-patents-monitor` |
| **SEC EDGAR & Form 4 Monitor** | `io.github.ClaymanTwinkle/sec-edgar-filings-monitor` | [Glama](https://glama.ai/mcp/connectors/io.github.ClaymanTwinkle/sec-edgar-filings-monitor) | `https://mcp.apify.com/?tools=kesar_chen/sec-edgar-filings-monitor` |
| **Polymarket & Kalshi Tracker** | `io.github.ClaymanTwinkle/prediction-markets-tracker` | [Glama](https://glama.ai/mcp/connectors/io.github.ClaymanTwinkle/prediction-markets-tracker) | `https://mcp.apify.com/?tools=kesar_chen/prediction-markets-tracker` |
| **Apple Podcasts & RSS Monitor** | `io.github.ClaymanTwinkle/apple-podcasts-monitor` | [Glama](https://glama.ai/mcp/connectors/io.github.ClaymanTwinkle/apple-podcasts-monitor) | `https://mcp.apify.com/?tools=kesar_chen/apple-podcasts-monitor` |
| **GitHub Trending & Releases** | `io.github.ClaymanTwinkle/github-trending-releases-monitor` | [Glama](https://glama.ai/mcp/connectors/io.github.ClaymanTwinkle/github-trending-releases-monitor) | `https://mcp.apify.com/?tools=kesar_chen/github-trending-releases-monitor` |
| **App Store, Play & Steam + ASO** | `io.github.ClaymanTwinkle/app-store-intelligence` | [Glama](https://glama.ai/mcp/connectors/io.github.ClaymanTwinkle/app-store-intelligence) | `https://mcp.apify.com/?tools=kesar_chen/app-store-reviews-scraper,kesar_chen/google-play-reviews-scraper,kesar_chen/steam-reviews-scraper,kesar_chen/aso-keyword-rank-tracker,kesar_chen/app-top-charts-tracker` |
| **B2B Growth Signals** | `io.github.ClaymanTwinkle/b2b-growth-signals` | [Glama](https://glama.ai/mcp/connectors/io.github.ClaymanTwinkle/b2b-growth-signals) | `https://mcp.apify.com/?tools=kesar_chen/hiring-signals-monitor,kesar_chen/remote-jobs-monitor,kesar_chen/yc-companies-monitor,kesar_chen/website-tech-stack-detector,kesar_chen/chrome-web-store-monitor,kesar_chen/shopify-products-monitor` |
| **Substack, HN & Google News** | `io.github.ClaymanTwinkle/tech-news-newsletters-monitor` | [Glama](https://glama.ai/mcp/connectors/io.github.ClaymanTwinkle/tech-news-newsletters-monitor) | `https://mcp.apify.com/?tools=kesar_chen/substack-newsletter-scraper,kesar_chen/hacker-news-monitor,kesar_chen/google-news-monitor` |

### 3. Full 19-Actor Pinned MCP URL

```text
https://mcp.apify.com/?tools=actors,docs,kesar_chen/google-patents-monitor,kesar_chen/sec-edgar-filings-monitor,kesar_chen/apple-podcasts-monitor,kesar_chen/github-trending-releases-monitor,kesar_chen/prediction-markets-tracker,kesar_chen/app-store-reviews-scraper,kesar_chen/google-play-reviews-scraper,kesar_chen/steam-reviews-scraper,kesar_chen/aso-keyword-rank-tracker,kesar_chen/app-top-charts-tracker,kesar_chen/hiring-signals-monitor,kesar_chen/remote-jobs-monitor,kesar_chen/yc-companies-monitor,kesar_chen/shopify-products-monitor,kesar_chen/chrome-web-store-monitor,kesar_chen/website-tech-stack-detector,kesar_chen/hacker-news-monitor,kesar_chen/substack-newsletter-scraper,kesar_chen/google-news-monitor
```

---

## Ready-to-Import n8n 1.x Workflow Templates

Every workflow in [`n8n-templates/`](./n8n-templates/) follows a clean 4-node architecture (**Schedule Trigger → Apify Sync Run in `onlyNew` / `onlyChanged` mode → Filter data rows → Slack / Webhook**) with canvas sticky-note setup docs included:

| Template | Schedule | What it monitors |
|---|---|---|
| [`n8n-google-patents-alerts.json`](./n8n-templates/n8n-google-patents-alerts.json) | Daily | New competitor US/EP/WO patent filings with full Independent Claim 1 & citation counts |
| [`n8n-apple-podcasts-leads.json`](./n8n-templates/n8n-apple-podcasts-leads.json) | Weekly | Active niche podcasts with direct host emails (Acast/Anchor proxy aliases filtered out before billing) |
| [`n8n-sec-form4-insider-alerts.json`](./n8n-templates/n8n-sec-form4-insider-alerts.json) | Every 4h | New SEC Form 4 open-market insider purchases (Transaction Code `P`, ≥ `$50k`, skips option grants) |
| [`n8n-github-releases-alerts.json`](./n8n-templates/n8n-github-releases-alerts.json) | Every 6h | New stable GitHub releases via Atom feeds (zero REST API token needed, prereleases skipped) |
| [`n8n-prediction-markets-alerts.json`](./n8n-templates/n8n-prediction-markets-alerts.json) | Hourly | Polymarket & Kalshi markets whose YES probability moved ≥ 5 percentage points |
| [`n8n-review-alerts.json`](./n8n-templates/n8n-review-alerts.json) | Every 6h | New 1–2 star App Store / Google Play / Steam reviews (no 500-review RSS cap, `$0` when unchanged) |

---

## All 19 Live Actors (`kesar_chen/*`)

All 19 Actors are public & listed on Apify Store ([apify.com/kesar_chen](https://apify.com/kesar_chen)), have **no start fee**, work on **Apify's $5/month free tier**, and offer up to **40% lower tiered pricing** on paid Apify plans.

### Finance, Patents & Prediction Markets
| Actor | Key Capabilities | Free-Tier Price |
|---|---|---|
| [Google Patents Search & Filing Monitor](https://apify.com/kesar_chen/google-patents-monitor) | US/EP/WO search + full nested Independent Claim 1, exact backward/forward citation counts (>100), CPC, legal status, PDF & `onlyNew` alerts | `$0.0012` / patent (`$0.0025` deep enrich) |
| [SEC EDGAR Filings & Form 4 Insider Monitor](https://apify.com/kesar_chen/sec-edgar-filings-monitor) | Form 4 XML open-market `P`/`S` insider filter + EFTS search + clean AI-ready 8-K/10-K/10-Q text & `onlyNew` alerts | `$0.001` / filing (`$0.0015` full text) |
| [Polymarket & Kalshi Odds Tracker](https://apify.com/kesar_chen/prediction-markets-tracker) | Unified Polymarket + Kalshi odds, spread, liquidity, 24h volume & `onlyChanged` probability-delta alerts | `$0.001` / market |

### Leads, Media & Jobs
| Actor | Key Capabilities | Free-Tier Price |
|---|---|---|
| [Apple Podcasts & RSS Monitor](https://apify.com/kesar_chen/apple-podcasts-monitor) | Streaming prefix RSS parser (<50 MB RAM), direct host emails with Acast/Anchor proxy-alias filter, Podcasting 2.0 transcripts & `onlyNew` episodes | `$0.0012` / show (`$0.0004` / episode) |
| [Hiring Signals Monitor](https://apify.com/kesar_chen/hiring-signals-monitor) | Job opened / updated / closed events across 8 public ATS boards (Greenhouse, Lever, Ashby, Recruitee, Workable, Teamtailor, Gem, Personio) | `$0.004` / company + `$0.001` / event |
| [Remote Jobs Aggregator & Monitor](https://apify.com/kesar_chen/remote-jobs-monitor) | 7 remote job boards normalized into one schema with salary/tag filters & `onlyNew` alerts | `$0.001` / job |
| [YC Companies Monitor](https://apify.com/kesar_chen/yc-companies-monitor) | YC directory by batch/industry/hiring status + optional founder & open-job enrichment & `onlyNew` alerts | `$0.001` / company |
| [Substack Scraper & Monitor](https://apify.com/kesar_chen/substack-newsletter-scraper) | Posts, leaderboards, full clean text & `onlyNew` post alerts | `$0.001` / item |
| [Google News Monitor](https://apify.com/kesar_chen/google-news-monitor) | Resolves real publisher URLs (decodes `news.google.com` redirects), optional article text & `onlyNew` alerts | `$0.001` / article |

### Developer & SaaS Intelligence
| Actor | Key Capabilities | Free-Tier Price |
|---|---|---|
| [GitHub Trending, Repos & Releases Monitor](https://apify.com/kesar_chen/github-trending-releases-monitor) | Daily/weekly/monthly Trending + Topics + Releases Atom feeds (zero REST token quota), prerelease filtering & clean changelogs | `$0.0008` / repo (`$0.0004` / release) |
| [Chrome Web Store Monitor](https://apify.com/kesar_chen/chrome-web-store-monitor) | Extension stats, developer emails, manifest permissions, reviews & `onlyChanged` alerts | `$0.0015` / extension |
| [Shopify Products Monitor](https://apify.com/kesar_chen/shopify-products-monitor) | Price drops, restocks, new SKU alerts (`onlyChanged`, `onlyInStock`, `onlyOnSale`) | `$0.0008` / product |
| [Website Tech Stack Detector](https://apify.com/kesar_chen/website-tech-stack-detector) | 115+ frameworks/analytics/CDNs + DNS/headers detection & stack-change alerts | `$0.002` / site |
| [Hacker News Monitor](https://apify.com/kesar_chen/hacker-news-monitor) | Algolia search, Front Page / Show HN / Who Is Hiring threads, top comments & `onlyNew` alerts | `$0.0008` / item |

### App Store, Google Play & Steam Intelligence
| Actor | Key Capabilities | Free-Tier Price |
|---|---|---|
| [App Store Reviews Scraper](https://apify.com/kesar_chen/app-store-reviews-scraper) | Full iOS review history across 184 stores (no 500 cap), 1–5 star histogram, versions, optional developer replies & `incremental` mode | `$0.15` / 1,000 reviews (down to `$0.09` on paid plans) |
| [Google Play Reviews Scraper](https://apify.com/kesar_chen/google-play-reviews-scraper) | Full Android history by language, free developer replies, histogram & `incremental` mode | `$0.15` / 1,000 reviews (down to `$0.09` on paid plans) |
| [Steam Reviews Scraper](https://apify.com/kesar_chen/steam-reviews-scraper) | Built on Valve's `IUserReviewsService/GetAppReviews`, playtime/refund/Early Access filters & `incremental` mode | `$0.25` / 1,000 reviews (down to `$0.15` on paid plans) |
| [ASO Keyword Rank Tracker](https://apify.com/kesar_chen/aso-keyword-rank-tracker) | Live App Store & Google Play keyword positions + autocomplete suggestions + daily rank-change alerts | `$0.002` / keyword check |
| [App Store & Google Play Top Charts Tracker](https://apify.com/kesar_chen/app-top-charts-tracker) | Top 100 iOS / Top 200 Android free/paid/grossing charts across 47 categories with daily movers | `$0.002` / chart (`$0.0005` / entry) |

---

## Open-Source Engineering Notes

Building your own scrapers or monitors? See [`docs/upstream-quirks.md`](./docs/upstream-quirks.md) for reusable TypeScript snippets and documented edge cases we solved in production:
- SEC EFTS `dateRange=custom` silently ignoring `startdt` when `enddt` is omitted
- Slicing US / EP / WO Independent Claim 1 cleanly from Google Patents HTML without truncating nested sub-paragraphs
- Filtering out Acast / Anchor / Transistor hosting-platform proxy email aliases & streaming 5 MB podcast RSS feeds in `<50 MB` RAM
- Monitoring GitHub Releases via Atom feeds with zero REST quota and tag-only prerelease filtering
- Handling Apple App Store silent empty RSS feeds

## License

MIT — templates and engineering notes are free to reuse and modify.
