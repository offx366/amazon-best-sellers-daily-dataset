# Amazon US Best Sellers, Sales Benchmarks & ChatGPT Shopping Demand Daily Dataset (2026)

Updated automatically every day from [ParseShelf](https://parseshelf.com/best-sellers/) (**Latest snapshot: `2026-12-06`**).

## Quick Start: Google Sheets (`=IMPORTDATA`) & Python (`pandas`)

Paste this formula into cell A1, or [find formulas for all 200 lists](https://parseshelf.com/best-sellers/google-sheets/).

```text
=IMPORTDATA("https://parseshelf.com/best-sellers/kitchen/top-100.csv")
```

```python
import pandas as pd
df = pd.read_csv("https://parseshelf.com/best-sellers/kitchen/top-100.csv")
print(df.head())
```

In our November 2026 backtest, flat or falling ASINs at ranks #11–#50 with `ChatGPT-User` lookup bursts entered the Top 10 within two days at **2.13× the matched control rate before BFCM** and **1.75× across all study days**. [Read the study](https://parseshelf.com/research/chatgpt-amazon-top10-lead-indicator/).

[![ParseShelf Live BSR & AI Demand](https://parseshelf.com/best-sellers/badge/asin/B015TKUPIC.svg)](https://parseshelf.com/best-sellers/asin/B015TKUPIC/)

This repository publishes free daily CSV datasets of:
1. **`data/chatgpt-top-amazon-products-7d.csv`** — Top 50 Amazon US products most frequently fetched by OpenAI's live `ChatGPT-User` browsing agent over the last 7 days (verified against OpenAI's published IP ranges).
2. **`data/amazon-best-sellers-top5-sample.csv`** — Today's Top 5 Best Sellers across **200 Amazon.com categories** (1,000 rows), with observed USD prices, ratings, review counts, and 7-day ChatGPT lookup counts.
3. **`data/amazon-us-categories-200.csv`** — Complete directory of all **200 tracked Amazon US Best Sellers categories & numeric Browse Node IDs**, median prices, and calibrated Top-10 monthly sales floors ([live CSV endpoint](https://parseshelf.com/amazon-categories-list-csv/)).
4. **`data/amazon-department-sales-benchmarks.csv`** — Empirical 2026 Amazon BSR-to-Sales benchmarks across all **22 US departments** calibrated on real observed `"K+ bought in past month"` badges ([interactive Sales Estimator](https://parseshelf.com/best-sellers/sales-estimator/)).
5. **`data/chatgpt-pre-breakout-ai-radar.csv`** — Up to 25 flat or falling products at ranks #11–#50 with at least three verified ChatGPT-User fetches across the latest two calendar days in the lookup window. See the [live AI Radar](https://parseshelf.com/best-sellers/ai-radar/) and the [historical Top 10 study](https://parseshelf.com/research/chatgpt-amazon-top10-lead-indicator/).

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
| [Health & Household](https://parseshelf.com/best-sellers/hpc/sales-estimator/) | 93,400+ | 67,472+ | 25,750+ | $14.97 | [FBA Calc](https://parseshelf.com/best-sellers/hpc/fba-calculator/) |
| [Beauty & Personal Care](https://parseshelf.com/best-sellers/beauty/sales-estimator/) | 46,100+ | 47,596+ | 12,700+ | $14.64 | [FBA Calc](https://parseshelf.com/best-sellers/beauty/fba-calculator/) |
| [Grocery & Gourmet Food](https://parseshelf.com/best-sellers/grocery/sales-estimator/) | 34,450+ | 36,847+ | 9,500+ | $8.42 | [FBA Calc](https://parseshelf.com/best-sellers/grocery/fba-calculator/) |
| [Home & Kitchen](https://parseshelf.com/best-sellers/home-garden/sales-estimator/) | 31,700+ | 31,865+ | 8,750+ | $20.98 | [FBA Calc](https://parseshelf.com/best-sellers/home-garden/fba-calculator/) |
| [Office Products](https://parseshelf.com/best-sellers/office-products/sales-estimator/) | 25,900+ | 30,228+ | 7,150+ | $16.99 | [FBA Calc](https://parseshelf.com/best-sellers/office-products/fba-calculator/) |
| [Pet Supplies](https://parseshelf.com/best-sellers/pet-supplies/sales-estimator/) | 19,350+ | 23,308+ | 5,350+ | $14.99 | [FBA Calc](https://parseshelf.com/best-sellers/pet-supplies/fba-calculator/) |
| [Baby](https://parseshelf.com/best-sellers/baby-products/sales-estimator/) | 16,800+ | 18,577+ | 4,650+ | $19.99 | [FBA Calc](https://parseshelf.com/best-sellers/baby-products/fba-calculator/) |
| [Patio, Lawn & Garden](https://parseshelf.com/best-sellers/lawn-garden/sales-estimator/) | 11,200+ | 15,331+ | 3,100+ | $26.98 | [FBA Calc](https://parseshelf.com/best-sellers/lawn-garden/fba-calculator/) |
| [Tools & Home Improvement](https://parseshelf.com/best-sellers/hi/sales-estimator/) | 18,700+ | 15,307+ | 5,150+ | $15.99 | [FBA Calc](https://parseshelf.com/best-sellers/hi/fba-calculator/) |
| [Toys & Games](https://parseshelf.com/best-sellers/toys-and-games/sales-estimator/) | 17,150+ | 12,894+ | 4,700+ | $21.09 | [FBA Calc](https://parseshelf.com/best-sellers/toys-and-games/fba-calculator/) |
| [Sports & Outdoors](https://parseshelf.com/best-sellers/sporting-goods/sales-estimator/) | 13,950+ | 12,633+ | 3,850+ | $17.99 | [FBA Calc](https://parseshelf.com/best-sellers/sporting-goods/fba-calculator/) |
| [Clothing, Shoes & Jewelry](https://parseshelf.com/best-sellers/fashion/sales-estimator/) | 9,100+ | 11,986+ | 2,500+ | $16.00 | [FBA Calc](https://parseshelf.com/best-sellers/fashion/fba-calculator/) |
| [Kitchen & Dining](https://parseshelf.com/best-sellers/kitchen/sales-estimator/) | 12,150+ | 10,339+ | 3,350+ | $19.84 | [FBA Calc](https://parseshelf.com/best-sellers/kitchen/fba-calculator/) |
| [Automotive](https://parseshelf.com/best-sellers/automotive/sales-estimator/) | 9,000+ | 9,716+ | 2,500+ | $16.88 | [FBA Calc](https://parseshelf.com/best-sellers/automotive/fba-calculator/) |
| [Arts, Crafts & Sewing](https://parseshelf.com/best-sellers/arts-crafts/sales-estimator/) | 8,450+ | 9,413+ | 2,300+ | $11.59 | [FBA Calc](https://parseshelf.com/best-sellers/arts-crafts/fba-calculator/) |

## Top 20 Amazon Products ChatGPT Looked Up Most (Last 7 Days)

Because Amazon's `robots.txt` blocks ChatGPT's live browsing agent, ChatGPT reads public Best Sellers trackers like ParseShelf for current prices, ranks, and specs.

| # | ASIN | ChatGPT Lookups (7d) | Category Rank | Price | Product |
|---:|---|---:|---|---:|---|
| 1 | `B0GV621HD7` | **149** | #38 Computers & Accessories | $249.99 | [Amazon Kindle Paperwhite Signature Edition 32GB (newest model), T](https://parseshelf.com/best-sellers/asin/B0GV621HD7/) |
| 2 | `B077PZLX6M` | **133** | #7 Industrial & Scientific | $9.99 | [DIYMAG Magnetic Hooks 20pcs 30lbs+ Cruise Essentials 2026 Magnet ](https://parseshelf.com/best-sellers/asin/B077PZLX6M/) |
| 3 | `B08J8G3K3N` | **129** | #4 Bikes, Skates & Ride-Ons | $139.99 | [Step2 Up & Down Rapid Ride & Hide Roller Coaster Toy for Kids, 9 ](https://parseshelf.com/best-sellers/asin/B08J8G3K3N/) |
| 4 | `B0C9MCCCS4` | **129** | #76 Building Supplies | $22.99 | [120W Solar Rechargeable 144 LED Work Light, 10000LM Flood Light (](https://parseshelf.com/best-sellers/asin/B0C9MCCCS4/) |
| 5 | `B0D77M8GYY` | **115** | #41 Novelty & More | $32.99 | [COSUSKET Snug Fit Unisex Adult Onesie Pajamas, Flannel Cosplay An](https://parseshelf.com/best-sellers/asin/B0D77M8GYY/) |
| 6 | `B0DZCRJS4V` | **112** | #100 Novelty & More | $29.99 | [JUOLOET Unisex Adult Onesie Pajamas Animal One Piece Snug Fit Hal](https://parseshelf.com/best-sellers/asin/B0DZCRJS4V/) |
| 7 | `B0HKX1PZKB` | **101** | #33 Furniture | $45.59 | [YORWEN 14 In Queen Bed Frame, Metal Platform Bed 15-Minute Solo S](https://parseshelf.com/best-sellers/asin/B0HKX1PZKB/) |
| 8 | `B0CSXGZXM8` | **92** | #95 Electrical | $4.49 | [Black Zip Ties Assorted 12+8+6+4 inch, 200 Pack, Cable Ties, UV R](https://parseshelf.com/best-sellers/asin/B0CSXGZXM8/) |
| 9 | `B07WSGBTQP` | **81** | #27 Novelty & More | $49.99 | [Funziez! Adult Onesie Halloween Costume One Piece Cosplay for Men](https://parseshelf.com/best-sellers/asin/B07WSGBTQP/) |
| 10 | `B08GCXJ5JQ` | **81** | #89 Costumes & Accessories | — | [CHETOSHO Unicorn Hooded Onesie Girls Halloween One Piece Kids Cos](https://parseshelf.com/best-sellers/asin/B08GCXJ5JQ/) |
| 11 | `B08L9JSC9F` | **81** | #26 Costumes & Accessories | $32.99 | [Funziez! Adult Slim One Piece Onesie Halloween Costume for Men an](https://parseshelf.com/best-sellers/asin/B08L9JSC9F/) |
| 12 | `B0CDL7WDYL` | **81** | #89 Novelty & More | $39.99 | [ATOZ Onesie for Kids, Animal Pajamas Halloween Cosplay Costume Gi](https://parseshelf.com/best-sellers/asin/B0CDL7WDYL/) |
| 13 | `B0GWRYRKKD` | **81** | #17 Costumes & Accessories | $39.99 | [Funziez! Adult Slim One Piece Onesie Halloween Costume for Men an](https://parseshelf.com/best-sellers/asin/B0GWRYRKKD/) |
| 14 | `B0C7CZFN37` | **75** | #75 Baby Foods | $41.61 | [Pedialyte Electrolyte Solution, Strawberry, Hydration Drink, 12 b](https://parseshelf.com/best-sellers/asin/B0C7CZFN37/) |
| 15 | `B0CN8QLS4K` | **75** | #88 Computers & Accessories | $489.99 | [Deco 7 Pro Tri-Band WiFi 7 BE10000 Whole Home Mesh System 6-Strea](https://parseshelf.com/best-sellers/asin/B0CN8QLS4K/) |
| 16 | `B00KOSP454` | **74** | #18 Health Care | $4.49 | [CURAD Alcohol Prep Pads, 400 Count, Medium 70% Isopropyl Alcohol ](https://parseshelf.com/best-sellers/asin/B00KOSP454/) |
| 17 | `B0DBF65JYY` | **61** | #20 Skin Care | $18.90 | [medicube PDRN Pink Peptide Serum with Salmon DNA, Firmer, Even-Lo](https://parseshelf.com/best-sellers/asin/B0DBF65JYY/) |
| 18 | `B0D6SX8VLQ` | **60** | #8 Home Audio & Theater | $49.99 | [Amazon Echo Dot Max (newest model), Alexa speaker with room-filli](https://parseshelf.com/best-sellers/asin/B0D6SX8VLQ/) |
| 19 | `B0DT2344N3` | **59** | #18 Headphones | $179.95 | [Beats Powerbeats Pro 2 Earbuds, HR Monitor, 45H Battery - Jet Bla](https://parseshelf.com/best-sellers/asin/B0DT2344N3/) |
| 20 | `B0DGPSZVW3` | **57** | #12 Skin Care | $14.90 | [medicube Collagen Jelly Cream, Moisturizing Cream for Plump Skin,](https://parseshelf.com/best-sellers/asin/B0DGPSZVW3/) |

## Top 15 Brands by Live ChatGPT Lookups & Top-100 Presence

| Brand | Ranked Top-100 ASINs | Best Rank | ChatGPT Lookups (7d) |
|---|---:|---:|---:|
| [Medicube](https://parseshelf.com/best-sellers/brand/medicube/) | 12 | #2 | **263** |
| [DIYMAG](https://parseshelf.com/best-sellers/brand/diymag/) | 1 | #7 | **133** |
| [Step2](https://parseshelf.com/best-sellers/brand/step2/) | 4 | #4 | **129** |
| [Apple](https://parseshelf.com/best-sellers/brand/apple/) | 104 | #1 | **122** |
| [YORWEN](https://parseshelf.com/best-sellers/brand/yorwen/) | 1 | #33 | **101** |
| [Vtopmart](https://parseshelf.com/best-sellers/brand/vtopmart/) | 3 | #2 | **98** |
| [Anker](https://parseshelf.com/best-sellers/brand/anker/) | 32 | #1 | **92** |
| [LEGO](https://parseshelf.com/best-sellers/brand/lego/) | 85 | #1 | **90** |
| [KitchenAid](https://parseshelf.com/best-sellers/brand/kitchenaid/) | 14 | #1 | **86** |
| [Beats](https://parseshelf.com/best-sellers/brand/beats/) | 8 | #3 | **85** |
| [Funziez](https://parseshelf.com/best-sellers/brand/funziez/) | 1 | #26 | **81** |
| [CURAD](https://parseshelf.com/best-sellers/brand/curad/) | 4 | #18 | **76** |
| [Pedialyte](https://parseshelf.com/best-sellers/brand/pedialyte/) | 4 | #55 | **75** |
| [Bedsure](https://parseshelf.com/best-sellers/brand/bedsure/) | 20 | #3 | **64** |
| [Bambu Lab](https://parseshelf.com/best-sellers/brand/bambu-lab/) | 7 | #6 | **59** |

*Notes: Best Sellers ranks are observed public list positions on Amazon.com. Sales estimates are calibrated on observed public Amazon past-month unit floor badges (`bs_bought`). ChatGPT lookup counts reflect verified `ChatGPT-User` page fetches to ParseShelf, not recommendations or sales. ParseShelf is not affiliated with Amazon or OpenAI.*
