# Amazon US Best Sellers, Sales Benchmarks & ChatGPT Shopping Demand Daily Dataset (2026)

Updated automatically every day from [ParseShelf](https://parseshelf.com/best-sellers/) (**Latest snapshot: `2026-12-02`**).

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
| [Health & Household](https://parseshelf.com/best-sellers/hpc/sales-estimator/) | 92,250+ | 59,575+ | 25,400+ | $17.20 | [FBA Calc](https://parseshelf.com/best-sellers/hpc/fba-calculator/) |
| [Beauty & Personal Care](https://parseshelf.com/best-sellers/beauty/sales-estimator/) | 42,200+ | 38,898+ | 11,650+ | $17.01 | [FBA Calc](https://parseshelf.com/best-sellers/beauty/fba-calculator/) |
| [Grocery & Gourmet Food](https://parseshelf.com/best-sellers/grocery/sales-estimator/) | 34,550+ | 31,559+ | 9,500+ | $9.97 | [FBA Calc](https://parseshelf.com/best-sellers/grocery/fba-calculator/) |
| [Office Products](https://parseshelf.com/best-sellers/office-products/sales-estimator/) | 28,600+ | 27,618+ | 7,900+ | $19.95 | [FBA Calc](https://parseshelf.com/best-sellers/office-products/fba-calculator/) |
| [Home & Kitchen](https://parseshelf.com/best-sellers/home-garden/sales-estimator/) | 28,150+ | 26,053+ | 7,750+ | $24.99 | [FBA Calc](https://parseshelf.com/best-sellers/home-garden/fba-calculator/) |
| [Pet Supplies](https://parseshelf.com/best-sellers/pet-supplies/sales-estimator/) | 19,200+ | 17,412+ | 5,300+ | $14.99 | [FBA Calc](https://parseshelf.com/best-sellers/pet-supplies/fba-calculator/) |
| [Baby](https://parseshelf.com/best-sellers/baby-products/sales-estimator/) | 17,700+ | 16,778+ | 4,900+ | $21.98 | [FBA Calc](https://parseshelf.com/best-sellers/baby-products/fba-calculator/) |
| [Tools & Home Improvement](https://parseshelf.com/best-sellers/hi/sales-estimator/) | 18,450+ | 14,750+ | 5,100+ | $19.79 | [FBA Calc](https://parseshelf.com/best-sellers/hi/fba-calculator/) |
| [Patio, Lawn & Garden](https://parseshelf.com/best-sellers/lawn-garden/sales-estimator/) | 11,000+ | 12,521+ | 3,050+ | $29.12 | [FBA Calc](https://parseshelf.com/best-sellers/lawn-garden/fba-calculator/) |
| [Sports & Outdoors](https://parseshelf.com/best-sellers/sporting-goods/sales-estimator/) | 13,350+ | 12,429+ | 3,650+ | $19.99 | [FBA Calc](https://parseshelf.com/best-sellers/sporting-goods/fba-calculator/) |
| [Toys & Games](https://parseshelf.com/best-sellers/toys-and-games/sales-estimator/) | 15,850+ | 11,680+ | 4,350+ | $23.74 | [FBA Calc](https://parseshelf.com/best-sellers/toys-and-games/fba-calculator/) |
| [Kitchen & Dining](https://parseshelf.com/best-sellers/kitchen/sales-estimator/) | 11,900+ | 9,708+ | 3,300+ | $21.99 | [FBA Calc](https://parseshelf.com/best-sellers/kitchen/fba-calculator/) |
| [Clothing, Shoes & Jewelry](https://parseshelf.com/best-sellers/fashion/sales-estimator/) | 9,000+ | 9,538+ | 2,450+ | $18.19 | [FBA Calc](https://parseshelf.com/best-sellers/fashion/fba-calculator/) |
| [Arts, Crafts & Sewing](https://parseshelf.com/best-sellers/arts-crafts/sales-estimator/) | 8,100+ | 9,457+ | 2,250+ | $12.99 | [FBA Calc](https://parseshelf.com/best-sellers/arts-crafts/fba-calculator/) |
| [Automotive](https://parseshelf.com/best-sellers/automotive/sales-estimator/) | 8,850+ | 8,573+ | 2,450+ | $18.99 | [FBA Calc](https://parseshelf.com/best-sellers/automotive/fba-calculator/) |

## Top 20 Amazon Products ChatGPT Looked Up Most (Last 7 Days)

Because Amazon's `robots.txt` blocks ChatGPT's live browsing agent, ChatGPT reads public Best Sellers trackers like ParseShelf for current prices, ranks, and specs.

| # | ASIN | ChatGPT Lookups (7d) | Category Rank | Price | Product |
|---:|---|---:|---|---:|---|
| 1 | `B0BFC7WQ6R` | **174** | #2 Home Décor | $109.99 | [Amazon Echo Spot, Great for nightstands, offices and kitchens, Sm](https://parseshelf.com/best-sellers/asin/B0BFC7WQ6R/) |
| 2 | `B0D6SX8VLQ` | **150** | #5 Home Audio & Theater | $119.99 | [Amazon Echo Dot Max (newest model), Alexa speaker with room-filli](https://parseshelf.com/best-sellers/asin/B0D6SX8VLQ/) |
| 3 | `B0GV621HD7` | **143** | #41 Computers & Accessories | $249.99 | [Amazon Kindle Paperwhite Signature Edition 32GB (newest model), T](https://parseshelf.com/best-sellers/asin/B0GV621HD7/) |
| 4 | `B08J8G3K3N` | **131** | #10 Bikes, Skates & Ride-Ons | $139.99 | [Step2 Up & Down Rapid Ride & Hide Roller Coaster Toy for Kids, 9 ](https://parseshelf.com/best-sellers/asin/B08J8G3K3N/) |
| 5 | `B0C9MCCCS4` | **131** | #76 Building Supplies | $22.99 | [120W Solar Rechargeable 144 LED Work Light, 10000LM Flood Light (](https://parseshelf.com/best-sellers/asin/B0C9MCCCS4/) |
| 6 | `B077PZLX6M` | **126** | #21 Industrial & Scientific | $9.99 | [DIYMAG Magnetic Hooks 20pcs 30lbs+ Cruise Essentials 2026 Magnet ](https://parseshelf.com/best-sellers/asin/B077PZLX6M/) |
| 7 | `B0C7CZFN37` | **125** | #97 Baby Foods | $41.61 | [Pedialyte Electrolyte Solution, Strawberry, Hydration Drink, 12 b](https://parseshelf.com/best-sellers/asin/B0C7CZFN37/) |
| 8 | `B07WSGBTQP` | **124** | #27 Novelty & More | $49.99 | [Funziez! Adult Onesie Halloween Costume One Piece Cosplay for Men](https://parseshelf.com/best-sellers/asin/B07WSGBTQP/) |
| 9 | `B08GCXJ5JQ` | **124** | #89 Costumes & Accessories | — | [CHETOSHO Unicorn Hooded Onesie Girls Halloween One Piece Kids Cos](https://parseshelf.com/best-sellers/asin/B08GCXJ5JQ/) |
| 10 | `B08L9JSC9F` | **124** | #29 Costumes & Accessories | $34.99 | [Funziez! Adult Slim One Piece Onesie Halloween Costume for Men an](https://parseshelf.com/best-sellers/asin/B08L9JSC9F/) |
| 11 | `B0CDL7WDYL` | **124** | #70 Novelty & More | $39.99 | [ATOZ Onesie for Kids, Animal Pajamas Halloween Cosplay Costume Gi](https://parseshelf.com/best-sellers/asin/B0CDL7WDYL/) |
| 12 | `B0D77M8GYY` | **124** | #41 Novelty & More | $32.99 | [COSUSKET Snug Fit Unisex Adult Onesie Pajamas, Flannel Cosplay An](https://parseshelf.com/best-sellers/asin/B0D77M8GYY/) |
| 13 | `B0DZCRJS4V` | **124** | #100 Novelty & More | $29.99 | [JUOLOET Unisex Adult Onesie Pajamas Animal One Piece Snug Fit Hal](https://parseshelf.com/best-sellers/asin/B0DZCRJS4V/) |
| 14 | `B0GWRYRKKD` | **124** | #17 Costumes & Accessories | $39.99 | [Funziez! Adult Slim One Piece Onesie Halloween Costume for Men an](https://parseshelf.com/best-sellers/asin/B0GWRYRKKD/) |
| 15 | `B0BCR7M9KX` | **116** | #34 Digital Picture Frames | $179.99 | [Amazon Echo Hub (newest model), 8", Redesigned with customizable ](https://parseshelf.com/best-sellers/asin/B0BCR7M9KX/) |
| 16 | `B0H9SYK5Q7` | **116** | #5 Fan Shop | — | [EA SPORTS FC 27 Standard Edition PlayStation5 |Physical Disc I Vi](https://parseshelf.com/best-sellers/asin/B0H9SYK5Q7/) |
| 17 | `B0CLVTLNKK` | **113** | #99 Bass Guitars | $529.99 | [Ibanez SR Standard 5-string Electric Bass - Black Ice Frozen Matt](https://parseshelf.com/best-sellers/asin/B0CLVTLNKK/) |
| 18 | `B08SBRRMQF` | **89** | #100 Accessories | $12.99 | [Owala 2-in-1 Water Bottle Brush Cleaner and Water Bottle Straw Cl](https://parseshelf.com/best-sellers/asin/B08SBRRMQF/) |
| 19 | `B00HFQQ0VU` | **85** | #4 Oral Care | $99.99 | [Waterpik Aquarius Countertop Water Flosser with 10 Settings, 7 Ti](https://parseshelf.com/best-sellers/asin/B00HFQQ0VU/) |
| 20 | `B0HMZR8V75` | **69** | #28 Camera & Photo Products | $25.99 | [12x50 High Power HD Monocular Telescope with Phone Adapter & Trip](https://parseshelf.com/best-sellers/asin/B0HMZR8V75/) |

## Top 15 Brands by Live ChatGPT Lookups & Top-100 Presence

| Brand | Ranked Top-100 ASINs | Best Rank | ChatGPT Lookups (7d) |
|---|---:|---:|---:|
| [Medicube](https://parseshelf.com/best-sellers/brand/medicube/) | 16 | #1 | **221** |
| [Apple](https://parseshelf.com/best-sellers/brand/apple/) | 80 | #1 | **152** |
| [Crayola](https://parseshelf.com/best-sellers/brand/crayola/) | 21 | #3 | **140** |
| [Step2](https://parseshelf.com/best-sellers/brand/step2/) | 4 | #10 | **132** |
| [DIYMAG](https://parseshelf.com/best-sellers/brand/diymag/) | 1 | #21 | **126** |
| [Funziez](https://parseshelf.com/best-sellers/brand/funziez/) | 1 | #29 | **124** |
| [ATOZ](https://parseshelf.com/best-sellers/brand/atoz/) | 1 | #70 | **124** |
| [Owala](https://parseshelf.com/best-sellers/brand/owala/) | 16 | #1 | **123** |
| [Anker](https://parseshelf.com/best-sellers/brand/anker/) | 48 | #1 | **106** |
| [Waterpik](https://parseshelf.com/best-sellers/brand/waterpik/) | 2 | #4 | **85** |
| [LEGO](https://parseshelf.com/best-sellers/brand/lego/) | 82 | #1 | **76** |
| [Premier Protein](https://parseshelf.com/best-sellers/brand/premier-protein/) | 8 | #1 | **75** |
| [Samsung](https://parseshelf.com/best-sellers/brand/samsung/) | 84 | #1 | **75** |
| [Fruit](https://parseshelf.com/best-sellers/brand/fruit/) | 13 | #7 | **70** |
| [CURAD](https://parseshelf.com/best-sellers/brand/curad/) | 4 | #27 | **66** |

*Notes: Best Sellers ranks are observed public list positions on Amazon.com. Sales estimates are calibrated on observed public Amazon past-month unit floor badges (`bs_bought`). ChatGPT lookup counts reflect verified `ChatGPT-User` page fetches to ParseShelf, not recommendations or sales. ParseShelf is not affiliated with Amazon or OpenAI.*
