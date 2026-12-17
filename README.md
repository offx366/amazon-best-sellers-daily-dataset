# Amazon US Best Sellers, Sales Benchmarks & ChatGPT Shopping Demand Daily Dataset (2026)

Updated automatically every day from [ParseShelf](https://parseshelf.com/best-sellers/) (**Latest snapshot: `2026-12-17`**).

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
| [Health & Household](https://parseshelf.com/best-sellers/hpc/sales-estimator/) | 96,850+ | 69,297+ | 26,650+ | $15.79 | [FBA Calc](https://parseshelf.com/best-sellers/hpc/fba-calculator/) |
| [Beauty & Personal Care](https://parseshelf.com/best-sellers/beauty/sales-estimator/) | 62,650+ | 53,847+ | 17,250+ | $12.99 | [FBA Calc](https://parseshelf.com/best-sellers/beauty/fba-calculator/) |
| [Home & Kitchen](https://parseshelf.com/best-sellers/home-garden/sales-estimator/) | 39,200+ | 39,417+ | 10,800+ | $21.59 | [FBA Calc](https://parseshelf.com/best-sellers/home-garden/fba-calculator/) |
| [Grocery & Gourmet Food](https://parseshelf.com/best-sellers/grocery/sales-estimator/) | 35,250+ | 37,886+ | 9,700+ | $8.87 | [FBA Calc](https://parseshelf.com/best-sellers/grocery/fba-calculator/) |
| [Office Products](https://parseshelf.com/best-sellers/office-products/sales-estimator/) | 28,000+ | 36,288+ | 7,700+ | $16.99 | [FBA Calc](https://parseshelf.com/best-sellers/office-products/fba-calculator/) |
| [Toys & Games](https://parseshelf.com/best-sellers/toys-and-games/sales-estimator/) | 32,750+ | 33,433+ | 8,400+ | $22.05 | [FBA Calc](https://parseshelf.com/best-sellers/toys-and-games/fba-calculator/) |
| [Sports & Outdoors](https://parseshelf.com/best-sellers/sporting-goods/sales-estimator/) | 19,200+ | 28,246+ | 5,300+ | $19.99 | [FBA Calc](https://parseshelf.com/best-sellers/sporting-goods/fba-calculator/) |
| [Pet Supplies](https://parseshelf.com/best-sellers/pet-supplies/sales-estimator/) | 18,750+ | 23,481+ | 5,150+ | $14.99 | [FBA Calc](https://parseshelf.com/best-sellers/pet-supplies/fba-calculator/) |
| [Baby](https://parseshelf.com/best-sellers/baby-products/sales-estimator/) | 19,350+ | 21,414+ | 5,350+ | $19.50 | [FBA Calc](https://parseshelf.com/best-sellers/baby-products/fba-calculator/) |
| [Kitchen & Dining](https://parseshelf.com/best-sellers/kitchen/sales-estimator/) | 15,650+ | 20,020+ | 4,300+ | $20.99 | [FBA Calc](https://parseshelf.com/best-sellers/kitchen/fba-calculator/) |
| [Tools & Home Improvement](https://parseshelf.com/best-sellers/hi/sales-estimator/) | 21,050+ | 18,161+ | 5,800+ | $16.84 | [FBA Calc](https://parseshelf.com/best-sellers/hi/fba-calculator/) |
| [Arts, Crafts & Sewing](https://parseshelf.com/best-sellers/arts-crafts/sales-estimator/) | 11,000+ | 17,465+ | 3,000+ | $11.96 | [FBA Calc](https://parseshelf.com/best-sellers/arts-crafts/fba-calculator/) |
| [Clothing, Shoes & Jewelry](https://parseshelf.com/best-sellers/fashion/sales-estimator/) | 12,150+ | 17,274+ | 3,350+ | $15.28 | [FBA Calc](https://parseshelf.com/best-sellers/fashion/fba-calculator/) |
| [Patio, Lawn & Garden](https://parseshelf.com/best-sellers/lawn-garden/sales-estimator/) | 12,450+ | 14,785+ | 3,400+ | $29.99 | [FBA Calc](https://parseshelf.com/best-sellers/lawn-garden/fba-calculator/) |
| [Automotive](https://parseshelf.com/best-sellers/automotive/sales-estimator/) | 9,750+ | 14,222+ | 2,700+ | $17.99 | [FBA Calc](https://parseshelf.com/best-sellers/automotive/fba-calculator/) |

## Top 20 Amazon Products ChatGPT Looked Up Most (Last 7 Days)

Because Amazon's `robots.txt` blocks ChatGPT's live browsing agent, ChatGPT reads public Best Sellers trackers like ParseShelf for current prices, ranks, and specs.

| # | ASIN | ChatGPT Lookups (7d) | Category Rank | Price | Product |
|---:|---|---:|---|---:|---|
| 1 | `B0HKX1PZKB` | **158** | #64 Furniture | — | [YORWEN 14 In Queen Bed Frame, Metal Platform Bed 15-Minute Solo S](https://parseshelf.com/best-sellers/asin/B0HKX1PZKB/) |
| 2 | `B0GPZQZZ28` | **155** | #6 Potty Training | $16.99 | [Frida Drop Down Potty Training Seat for Toddlers & Kids, Easy to ](https://parseshelf.com/best-sellers/asin/B0GPZQZZ28/) |
| 3 | `B077PZLX6M` | **150** | #26 Industrial & Scientific | $9.99 | [DIYMAG Magnetic Hooks 20pcs 30lbs+ Cruise Essentials 2027 Magnet ](https://parseshelf.com/best-sellers/asin/B077PZLX6M/) |
| 4 | `B0GV621HD7` | **150** | #58 Computers & Accessories | $249.99 | [Amazon Kindle Paperwhite Signature Edition 32GB (newest model), T](https://parseshelf.com/best-sellers/asin/B0GV621HD7/) |
| 5 | `B08J8G3K3N` | **127** | #4 Bikes, Skates & Ride-Ons | $139.99 | [Step2 Up & Down Rapid Ride & Hide Roller Coaster Toy for Kids, 9 ](https://parseshelf.com/best-sellers/asin/B08J8G3K3N/) |
| 6 | `B07PBFNYXV` | **117** | #38 Dairy, Eggs & Plant-Based Alternatives | — | [Califia Farms - Oat Barista Blend Oat Milk, 32 Oz (Pack of 6), Sh](https://parseshelf.com/best-sellers/asin/B07PBFNYXV/) |
| 7 | `B0F5W7BQ2G` | **104** | #8 Electronics for Kids | $299.99 | [Nex Playground - The Active Play System for Kids & Families + 12-](https://parseshelf.com/best-sellers/asin/B0F5W7BQ2G/) |
| 8 | `B0DW8BK5RD` | **67** | #43 Freezers | — | [3.5 Cu.Ft Chest Freezer with 7 Temperature Settings, Black | F.W.](https://parseshelf.com/best-sellers/asin/B0DW8BK5RD/) |
| 9 | `B0HFT5R8Z3` | **55** | #70 Grills & Outdoor Cooking | $39.99 | [The Ultimate Meat Resting Bag™ by Smoker Chef - 21" Black Heavy-D](https://parseshelf.com/best-sellers/asin/B0HFT5R8Z3/) |
| 10 | `B0764HS4SL` | **40** | #11 Kitchen & Dining | $24.99 | [Fullstar Pro Original Vegetable Chopper & Spiralizer, All-in-1 Ki](https://parseshelf.com/best-sellers/asin/B0764HS4SL/) |
| 11 | `B0CTJGJL2T` | **40** | #3 Home & Kitchen | — | [GODONLIF Candle Warmer Lamp with Timer, Birthday Gifts for Women ](https://parseshelf.com/best-sellers/asin/B0CTJGJL2T/) |
| 12 | `B09BDGQYW5` | **38** | #6 Kitchen & Dining | $29.99 | [Crock-Pot Electric Lunch Box, Portable Food Warmer, Blush Pink, 2](https://parseshelf.com/best-sellers/asin/B09BDGQYW5/) |
| 13 | `B0B2RM68G2` | **38** | #4 Skin Care | $16.00 | [BIODANCE Bio-Collagen Real Deep Mask for Hydrating & Plumping (4e](https://parseshelf.com/best-sellers/asin/B0B2RM68G2/) |
| 14 | `B0H4TPXYYY` | **38** | #14 Memorabilia Display & Storage | $20.99 | [VLENAEG Portable 4 Pocket Trading Card Binder, Holds 440 Cards, 5](https://parseshelf.com/best-sellers/asin/B0H4TPXYYY/) |
| 15 | `B0C15QKM3X` | **37** | #65 Pet Supplies | $19.99 | [WOOF Pupsicle Interactive Dog Ball Toy for Dogs 25-75 lbs - Green](https://parseshelf.com/best-sellers/asin/B0C15QKM3X/) |
| 16 | `B0CFPJYX7P` | **37** | #20 Electronics | — | [Amazon Kindle Paperwhite 16GB (2024 model) – 7" glare-free displa](https://parseshelf.com/best-sellers/asin/B0CFPJYX7P/) |
| 17 | `B0CDLT9DZL` | **36** | #21 Digital Picture Frames | $109.99 | [Skyrhyme 15.6'' Digital Picture Frame with 1920x1080 IPS Touch Sc](https://parseshelf.com/best-sellers/asin/B0CDLT9DZL/) |
| 18 | `B0FQFB8FMG` | **35** | #1 Headphones | — | [Apple AirPods Pro 3 Wireless Earbuds with Active Noise Cancellati](https://parseshelf.com/best-sellers/asin/B0FQFB8FMG/) |
| 19 | `B00BAGTNAQ` | **34** | #86 Cats | — | [ChomChom Roller Pet Hair Remover – Original Size Reusable Lint Ro](https://parseshelf.com/best-sellers/asin/B00BAGTNAQ/) |
| 20 | `B077RTL1HJ` | **34** | #81 Skin Care | $25.00 | [Illiyoon Ceramide Ato Concentrate Cream | Moisturizer for Dry & S](https://parseshelf.com/best-sellers/asin/B077RTL1HJ/) |

## Top 15 Brands by Live ChatGPT Lookups & Top-100 Presence

| Brand | Ranked Top-100 ASINs | Best Rank | ChatGPT Lookups (7d) |
|---|---:|---:|---:|
| [Apple](https://parseshelf.com/best-sellers/brand/apple/) | 100 | #1 | **179** |
| [Medicube](https://parseshelf.com/best-sellers/brand/medicube/) | 12 | #2 | **173** |
| [YORWEN](https://parseshelf.com/best-sellers/brand/yorwen/) | 1 | #64 | **158** |
| [Frida](https://parseshelf.com/best-sellers/brand/frida/) | 11 | #6 | **157** |
| [Kitsch](https://parseshelf.com/best-sellers/brand/kitsch/) | 34 | #1 | **153** |
| [DIYMAG](https://parseshelf.com/best-sellers/brand/diymag/) | 1 | #26 | **150** |
| [Step2](https://parseshelf.com/best-sellers/brand/step2/) | 4 | #4 | **127** |
| [Califia](https://parseshelf.com/best-sellers/brand/califia/) | 1 | #38 | **117** |
| [Bedsure](https://parseshelf.com/best-sellers/brand/bedsure/) | 21 | #5 | **109** |
| [Nex Playground](https://parseshelf.com/best-sellers/brand/nex-playground/) | 1 | #8 | **104** |
| [Owala](https://parseshelf.com/best-sellers/brand/owala/) | 17 | #1 | **72** |
| [Scotch](https://parseshelf.com/best-sellers/brand/scotch/) | 29 | #1 | **64** |
| [Candle](https://parseshelf.com/best-sellers/brand/candle/) | 5 | #3 | **59** |
| [Melissa & Doug](https://parseshelf.com/best-sellers/brand/melissa-doug/) | 25 | #5 | **57** |
| [KODAK](https://parseshelf.com/best-sellers/brand/kodak/) | 27 | #2 | **57** |

*Notes: Best Sellers ranks are observed public list positions on Amazon.com. Sales estimates are calibrated on observed public Amazon past-month unit floor badges (`bs_bought`). ChatGPT lookup counts reflect verified `ChatGPT-User` page fetches to ParseShelf, not recommendations or sales. ParseShelf is not affiliated with Amazon or OpenAI.*
