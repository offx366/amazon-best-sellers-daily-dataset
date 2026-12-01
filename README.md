# Amazon US Best Sellers, Sales Benchmarks & ChatGPT Shopping Demand Daily Dataset (2026)

Updated automatically every day from [ParseShelf](https://parseshelf.com/best-sellers/) (**Latest snapshot: `2026-12-01`**).

This repository publishes free daily CSV datasets of:
1. **`data/chatgpt-top-amazon-products-7d.csv`** — Top 50 Amazon US products most frequently fetched by OpenAI's live `ChatGPT-User` browsing agent over the last 7 days (verified against OpenAI's published IP ranges).
2. **`data/amazon-best-sellers-top5-sample.csv`** — Today's Top 5 Best Sellers across **200 Amazon.com categories** (1,000 rows), with observed USD prices, ratings, review counts, and 7-day ChatGPT lookup counts.
3. **`data/amazon-us-categories-200.csv`** — Complete directory of all **200 tracked Amazon US Best Sellers categories & numeric Browse Node IDs**, median prices, and calibrated Top-10 monthly sales floors ([live CSV endpoint](https://parseshelf.com/amazon-categories-list-csv/)).
4. **`data/amazon-department-sales-benchmarks.csv`** — Empirical 2026 Amazon BSR-to-Sales benchmarks across all **22 US departments** calibrated on real observed `"K+ bought in past month"` badges ([interactive Sales Estimator](https://parseshelf.com/best-sellers/sales-estimator/)).

> **Need all 100 ranks × 200 categories (20,000 rows/day), full daily history since Sep 28, 2026, or Google Sheets `IMPORTDATA` sync?**
> - Browse live interactive tables: [parseshelf.com/best-sellers/](https://parseshelf.com/best-sellers/)
> - Free Empirical Amazon Sales Estimator (222 calculators): [parseshelf.com/best-sellers/sales-estimator/](https://parseshelf.com/best-sellers/sales-estimator/)
> - Low-Review Opportunity Finder (16,000+ SKUs): [parseshelf.com/best-sellers/finder/](https://parseshelf.com/best-sellers/finder/)
> - Top 1,000 Amazon Brands & Head-to-Head Comparisons: [parseshelf.com/best-sellers/brands/](https://parseshelf.com/best-sellers/brands/)
> - Bulk 500-Row Wholesale FBA ROI Analyzer: [parseshelf.com/best-sellers/roi-analyzer/](https://parseshelf.com/best-sellers/roi-analyzer/)
> - Free read-only Amazon MCP server for Claude & Cursor: [parseshelf.com/amazon-mcp-server/](https://parseshelf.com/amazon-mcp-server/) (`https://parseshelf.com/mcp`)
> - Full daily 200-list CSV feed & Sheets formula: [parseshelf.com/feed/](https://parseshelf.com/feed/) (Tracker Pro · $19/mo, 7-day free trial)
> - Own an Amazon brand? Claim your verified Brand ChatGPT Page: [parseshelf.com/pricing/#chatgpt-page](https://parseshelf.com/pricing/#chatgpt-page)

## 2026 Amazon US BSR-to-Sales Benchmarks (Top 15 Departments)

| Department | Rank #1 / mo | Top-10 Avg / mo | Rank #100 / mo | Median Price | FBA Fees |
|---|---:|---:|---:|---:|---|
| [Health & Household](https://parseshelf.com/best-sellers/hpc/sales-estimator/) | 93,850+ | 59,616+ | 25,850+ | $13.99 | [FBA Calc](https://parseshelf.com/best-sellers/hpc/fba-calculator/) |
| [Beauty & Personal Care](https://parseshelf.com/best-sellers/beauty/sales-estimator/) | 43,850+ | 35,259+ | 12,050+ | $13.58 | [FBA Calc](https://parseshelf.com/best-sellers/beauty/fba-calculator/) |
| [Grocery & Gourmet Food](https://parseshelf.com/best-sellers/grocery/sales-estimator/) | 34,650+ | 31,926+ | 9,550+ | $8.49 | [FBA Calc](https://parseshelf.com/best-sellers/grocery/fba-calculator/) |
| [Home & Kitchen](https://parseshelf.com/best-sellers/home-garden/sales-estimator/) | 29,650+ | 28,602+ | 8,150+ | $20.78 | [FBA Calc](https://parseshelf.com/best-sellers/home-garden/fba-calculator/) |
| [Office Products](https://parseshelf.com/best-sellers/office-products/sales-estimator/) | 30,550+ | 27,789+ | 8,400+ | $16.68 | [FBA Calc](https://parseshelf.com/best-sellers/office-products/fba-calculator/) |
| [Pet Supplies](https://parseshelf.com/best-sellers/pet-supplies/sales-estimator/) | 21,050+ | 19,462+ | 5,800+ | $14.39 | [FBA Calc](https://parseshelf.com/best-sellers/pet-supplies/fba-calculator/) |
| [Baby](https://parseshelf.com/best-sellers/baby-products/sales-estimator/) | 17,550+ | 16,485+ | 4,850+ | $19.54 | [FBA Calc](https://parseshelf.com/best-sellers/baby-products/fba-calculator/) |
| [Tools & Home Improvement](https://parseshelf.com/best-sellers/hi/sales-estimator/) | 18,850+ | 14,634+ | 5,200+ | $16.14 | [FBA Calc](https://parseshelf.com/best-sellers/hi/fba-calculator/) |
| [Patio, Lawn & Garden](https://parseshelf.com/best-sellers/lawn-garden/sales-estimator/) | 10,750+ | 13,036+ | 2,950+ | $24.22 | [FBA Calc](https://parseshelf.com/best-sellers/lawn-garden/fba-calculator/) |
| [Sports & Outdoors](https://parseshelf.com/best-sellers/sporting-goods/sales-estimator/) | 13,400+ | 12,270+ | 3,700+ | $17.09 | [FBA Calc](https://parseshelf.com/best-sellers/sporting-goods/fba-calculator/) |
| [Toys & Games](https://parseshelf.com/best-sellers/toys-and-games/sales-estimator/) | 14,700+ | 11,610+ | 4,050+ | $19.99 | [FBA Calc](https://parseshelf.com/best-sellers/toys-and-games/fba-calculator/) |
| [Kitchen & Dining](https://parseshelf.com/best-sellers/kitchen/sales-estimator/) | 11,550+ | 9,628+ | 3,200+ | $18.99 | [FBA Calc](https://parseshelf.com/best-sellers/kitchen/fba-calculator/) |
| [Automotive](https://parseshelf.com/best-sellers/automotive/sales-estimator/) | 9,200+ | 9,128+ | 2,550+ | $16.52 | [FBA Calc](https://parseshelf.com/best-sellers/automotive/fba-calculator/) |
| [Clothing, Shoes & Jewelry](https://parseshelf.com/best-sellers/fashion/sales-estimator/) | 7,950+ | 9,108+ | 2,200+ | $15.99 | [FBA Calc](https://parseshelf.com/best-sellers/fashion/fba-calculator/) |
| [Arts, Crafts & Sewing](https://parseshelf.com/best-sellers/arts-crafts/sales-estimator/) | 7,950+ | 8,869+ | 2,200+ | $11.45 | [FBA Calc](https://parseshelf.com/best-sellers/arts-crafts/fba-calculator/) |

## Top 20 Amazon Products ChatGPT Looked Up Most (Last 7 Days)

Because Amazon's `robots.txt` blocks ChatGPT's live browsing agent, ChatGPT reads public Best Sellers trackers like ParseShelf for current prices, ranks, and specs.

| # | ASIN | ChatGPT Lookups (7d) | Category Rank | Price | Product |
|---:|---|---:|---|---:|---|
| 1 | `B0BFC7WQ6R` | **173** | #1 Home Décor | $44.99 | [Amazon Echo Spot, Great for nightstands, offices and kitchens, Sm](https://parseshelf.com/best-sellers/asin/B0BFC7WQ6R/) |
| 2 | `B0D6SX8VLQ` | **149** | #5 Home Audio & Theater | $49.99 | [Amazon Echo Dot Max (newest model), Alexa speaker with room-filli](https://parseshelf.com/best-sellers/asin/B0D6SX8VLQ/) |
| 3 | `B08J8G3K3N` | **132** | #3 Bikes, Skates & Ride-Ons | $139.99 | [Step2 Up & Down Rapid Ride & Hide Roller Coaster Toy for Kids, 9 ](https://parseshelf.com/best-sellers/asin/B08J8G3K3N/) |
| 4 | `B0C9MCCCS4` | **132** | #76 Building Supplies | $22.99 | [120W Solar Rechargeable 144 LED Work Light, 10000LM Flood Light (](https://parseshelf.com/best-sellers/asin/B0C9MCCCS4/) |
| 5 | `B07WSGBTQP` | **130** | #27 Novelty & More | $49.99 | [Funziez! Adult Onesie Halloween Costume One Piece Cosplay for Men](https://parseshelf.com/best-sellers/asin/B07WSGBTQP/) |
| 6 | `B0CDL7WDYL` | **130** | #75 Novelty & More | $28.07 | [ATOZ Onesie for Kids, Animal Pajamas Halloween Cosplay Costume Gi](https://parseshelf.com/best-sellers/asin/B0CDL7WDYL/) |
| 7 | `B0CLVTLNKK` | **130** | #99 Bass Guitars | $529.99 | [Ibanez SR Standard 5-string Electric Bass - Black Ice Frozen Matt](https://parseshelf.com/best-sellers/asin/B0CLVTLNKK/) |
| 8 | `B0D77M8GYY` | **130** | #41 Novelty & More | $32.99 | [COSUSKET Snug Fit Unisex Adult Onesie Pajamas, Flannel Cosplay An](https://parseshelf.com/best-sellers/asin/B0D77M8GYY/) |
| 9 | `B0DZCRJS4V` | **130** | #100 Novelty & More | $29.99 | [JUOLOET Unisex Adult Onesie Pajamas Animal One Piece Snug Fit Hal](https://parseshelf.com/best-sellers/asin/B0DZCRJS4V/) |
| 10 | `B0GWRYRKKD` | **130** | #17 Costumes & Accessories | $39.99 | [Funziez! Adult Slim One Piece Onesie Halloween Costume for Men an](https://parseshelf.com/best-sellers/asin/B0GWRYRKKD/) |
| 11 | `B08GCXJ5JQ` | **128** | #89 Costumes & Accessories | — | [CHETOSHO Unicorn Hooded Onesie Girls Halloween One Piece Kids Cos](https://parseshelf.com/best-sellers/asin/B08GCXJ5JQ/) |
| 12 | `B0GV621HD7` | **128** | #46 Computers & Accessories | $249.99 | [Amazon Kindle Paperwhite Signature Edition 32GB (newest model), T](https://parseshelf.com/best-sellers/asin/B0GV621HD7/) |
| 13 | `B08L9JSC9F` | **127** | #24 Costumes & Accessories | $34.99 | [Funziez! Adult Slim One Piece Onesie Halloween Costume for Men an](https://parseshelf.com/best-sellers/asin/B08L9JSC9F/) |
| 14 | `B0H9SYK5Q7` | **127** | #2 Fan Shop | — | [EA SPORTS FC 27 Standard Edition PlayStation5 |Physical Disc I Vi](https://parseshelf.com/best-sellers/asin/B0H9SYK5Q7/) |
| 15 | `B0C7CZFN37` | **124** | #97 Baby Foods | $41.61 | [Pedialyte Electrolyte Solution, Strawberry, Hydration Drink, 12 b](https://parseshelf.com/best-sellers/asin/B0C7CZFN37/) |
| 16 | `B077PZLX6M` | **121** | #18 Industrial & Scientific | $8.49 | [DIYMAG Magnetic Hooks 20pcs 30lbs+ Cruise Essentials 2026 Magnet ](https://parseshelf.com/best-sellers/asin/B077PZLX6M/) |
| 17 | `B0BCR7M9KX` | **111** | #32 Digital Picture Frames | $74.99 | [Amazon Echo Hub (newest model), 8", Redesigned with customizable ](https://parseshelf.com/best-sellers/asin/B0BCR7M9KX/) |
| 18 | `B08SBRRMQF` | **90** | #83 Accessories | $10.39 | [Owala 2-in-1 Water Bottle Brush Cleaner and Water Bottle Straw Cl](https://parseshelf.com/best-sellers/asin/B08SBRRMQF/) |
| 19 | `B00HFQQ0VU` | **83** | #6 Oral Care | $49.99 | [Waterpik Aquarius Countertop Water Flosser with 10 Settings, 7 Ti](https://parseshelf.com/best-sellers/asin/B00HFQQ0VU/) |
| 20 | `B08YHLVJN3` | **77** | #6 Sports | $13.49 | [Fruit of the Loom Eversoft Fleece Elastic Bottom Sweatpants with ](https://parseshelf.com/best-sellers/asin/B08YHLVJN3/) |

## Top 15 Brands by Live ChatGPT Lookups & Top-100 Presence

| Brand | Ranked Top-100 ASINs | Best Rank | ChatGPT Lookups (7d) |
|---|---:|---:|---:|
| [Medicube](https://parseshelf.com/best-sellers/brand/medicube/) | 18 | #1 | **225** |
| [Apple](https://parseshelf.com/best-sellers/brand/apple/) | 85 | #1 | **167** |
| [Crayola](https://parseshelf.com/best-sellers/brand/crayola/) | 20 | #3 | **167** |
| [Step2](https://parseshelf.com/best-sellers/brand/step2/) | 4 | #3 | **133** |
| [Owala](https://parseshelf.com/best-sellers/brand/owala/) | 15 | #1 | **132** |
| [Ibanez](https://parseshelf.com/best-sellers/brand/ibanez/) | 15 | #7 | **131** |
| [ATOZ](https://parseshelf.com/best-sellers/brand/atoz/) | 1 | #75 | **130** |
| [Funziez](https://parseshelf.com/best-sellers/brand/funziez/) | 1 | #24 | **127** |
| [DIYMAG](https://parseshelf.com/best-sellers/brand/diymag/) | 1 | #18 | **121** |
| [LEGO](https://parseshelf.com/best-sellers/brand/lego/) | 83 | #1 | **92** |
| [Samsung](https://parseshelf.com/best-sellers/brand/samsung/) | 79 | #1 | **85** |
| [Waterpik](https://parseshelf.com/best-sellers/brand/waterpik/) | 2 | #6 | **83** |
| [Ring](https://parseshelf.com/best-sellers/brand/ring/) | 22 | #1 | **81** |
| [Fruit](https://parseshelf.com/best-sellers/brand/fruit/) | 13 | #6 | **81** |
| [Anker](https://parseshelf.com/best-sellers/brand/anker/) | 48 | #1 | **77** |

*Notes: Best Sellers ranks are observed public list positions on Amazon.com. Sales estimates are calibrated on observed public Amazon past-month unit floor badges (`bs_bought`). ChatGPT lookup counts reflect verified `ChatGPT-User` page fetches to ParseShelf, not recommendations or sales. ParseShelf is not affiliated with Amazon or OpenAI.*

## Free Live Tools, Public JSON API & Official MCP Server

Explore the full daily dataset (24,900+ tracked ASINs, 1,000 Brand Hubs, 2,500 Brand-vs-Brand matchups, and 200 Amazon US Best Sellers categories) interactively on [ParseShelf](https://parseshelf.com/best-sellers/):

- **Official MCP Server v2.0 (6 free read-only tools, no auth):** [`io.github.offx366/parseshelf-mcp`](https://github.com/offx366/parseshelf-mcp) · Remote endpoint `https://parseshelf.com/mcp` · [Setup Guide](https://parseshelf.com/amazon-mcp-server/)
- **Free Public ASIN JSON API (CORS `*`, zero auth):** [`GET /api/v1/public/asin-badge/B015TKUPIC.json`](https://parseshelf.com/api/v1/public/asin-badge/B015TKUPIC.json) — 30-day price & BSR points, empirical monthly units, 2026 FBA net payout, and 14-day ChatGPT/Claude/Perplexity lookups
- **Amazon AI Shopping Visibility Index (ChatGPT, Claude & Perplexity):** [parseshelf.com/best-sellers/ai-visibility/](https://parseshelf.com/best-sellers/ai-visibility/)
- **Free Amazon Price History & BSR Tracker (Keepa Alternative):** [parseshelf.com/best-sellers/price-history/](https://parseshelf.com/best-sellers/price-history/)
- **Amazon Wholesale Brand Finder & HHI Monopoly Index (SmartScout Alternative):** [parseshelf.com/best-sellers/wholesale-brands/](https://parseshelf.com/best-sellers/wholesale-brands/)
- **Amazon Keyword SERP & Sponsored PPC Ad Spy:** [parseshelf.com/best-sellers/ad-spy/](https://parseshelf.com/best-sellers/ad-spy/)
- **Chrome Extension v2.0 (Free Keepa + AI Demand Overlay + CSV Export):** [offx366/parseshelf-amazon-search-to-csv](https://github.com/offx366/parseshelf-amazon-search-to-csv)
