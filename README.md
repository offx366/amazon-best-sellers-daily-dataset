# Amazon US Best Sellers, Sales Benchmarks & ChatGPT Shopping Demand Daily Dataset (2026)

Updated automatically every day from [ParseShelf](https://parseshelf.com/best-sellers/) (**Latest snapshot: `2026-12-16`**).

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
| [Health & Household](https://parseshelf.com/best-sellers/hpc/sales-estimator/) | 96,600+ | 68,761+ | 26,600+ | $14.60 | [FBA Calc](https://parseshelf.com/best-sellers/hpc/fba-calculator/) |
| [Beauty & Personal Care](https://parseshelf.com/best-sellers/beauty/sales-estimator/) | 62,350+ | 53,939+ | 17,200+ | $13.99 | [FBA Calc](https://parseshelf.com/best-sellers/beauty/fba-calculator/) |
| [Home & Kitchen](https://parseshelf.com/best-sellers/home-garden/sales-estimator/) | 40,100+ | 40,162+ | 11,050+ | $21.98 | [FBA Calc](https://parseshelf.com/best-sellers/home-garden/fba-calculator/) |
| [Grocery & Gourmet Food](https://parseshelf.com/best-sellers/grocery/sales-estimator/) | 35,350+ | 37,517+ | 9,750+ | $8.39 | [FBA Calc](https://parseshelf.com/best-sellers/grocery/fba-calculator/) |
| [Office Products](https://parseshelf.com/best-sellers/office-products/sales-estimator/) | 27,550+ | 35,750+ | 7,600+ | $16.97 | [FBA Calc](https://parseshelf.com/best-sellers/office-products/fba-calculator/) |
| [Toys & Games](https://parseshelf.com/best-sellers/toys-and-games/sales-estimator/) | 33,350+ | 33,309+ | 8,200+ | $21.99 | [FBA Calc](https://parseshelf.com/best-sellers/toys-and-games/fba-calculator/) |
| [Sports & Outdoors](https://parseshelf.com/best-sellers/sporting-goods/sales-estimator/) | 19,150+ | 27,187+ | 5,300+ | $19.95 | [FBA Calc](https://parseshelf.com/best-sellers/sporting-goods/fba-calculator/) |
| [Pet Supplies](https://parseshelf.com/best-sellers/pet-supplies/sales-estimator/) | 18,600+ | 23,275+ | 5,150+ | $14.98 | [FBA Calc](https://parseshelf.com/best-sellers/pet-supplies/fba-calculator/) |
| [Baby](https://parseshelf.com/best-sellers/baby-products/sales-estimator/) | 19,300+ | 22,273+ | 5,300+ | $19.95 | [FBA Calc](https://parseshelf.com/best-sellers/baby-products/fba-calculator/) |
| [Kitchen & Dining](https://parseshelf.com/best-sellers/kitchen/sales-estimator/) | 15,650+ | 20,121+ | 4,300+ | $19.99 | [FBA Calc](https://parseshelf.com/best-sellers/kitchen/fba-calculator/) |
| [Tools & Home Improvement](https://parseshelf.com/best-sellers/hi/sales-estimator/) | 21,100+ | 17,996+ | 5,800+ | $16.91 | [FBA Calc](https://parseshelf.com/best-sellers/hi/fba-calculator/) |
| [Clothing, Shoes & Jewelry](https://parseshelf.com/best-sellers/fashion/sales-estimator/) | 12,050+ | 17,267+ | 3,300+ | $15.99 | [FBA Calc](https://parseshelf.com/best-sellers/fashion/fba-calculator/) |
| [Arts, Crafts & Sewing](https://parseshelf.com/best-sellers/arts-crafts/sales-estimator/) | 10,950+ | 17,068+ | 3,000+ | $12.18 | [FBA Calc](https://parseshelf.com/best-sellers/arts-crafts/fba-calculator/) |
| [Patio, Lawn & Garden](https://parseshelf.com/best-sellers/lawn-garden/sales-estimator/) | 12,300+ | 15,043+ | 3,400+ | $27.02 | [FBA Calc](https://parseshelf.com/best-sellers/lawn-garden/fba-calculator/) |
| [Automotive](https://parseshelf.com/best-sellers/automotive/sales-estimator/) | 9,650+ | 13,936+ | 2,650+ | $15.99 | [FBA Calc](https://parseshelf.com/best-sellers/automotive/fba-calculator/) |

## Top 20 Amazon Products ChatGPT Looked Up Most (Last 7 Days)

Because Amazon's `robots.txt` blocks ChatGPT's live browsing agent, ChatGPT reads public Best Sellers trackers like ParseShelf for current prices, ranks, and specs.

| # | ASIN | ChatGPT Lookups (7d) | Category Rank | Price | Product |
|---:|---|---:|---|---:|---|
| 1 | `B0HKX1PZKB` | **157** | #59 Furniture | $49.99 | [YORWEN 14 In Queen Bed Frame, Metal Platform Bed 15-Minute Solo S](https://parseshelf.com/best-sellers/asin/B0HKX1PZKB/) |
| 2 | `B0GPZQZZ28` | **154** | #6 Potty Training | $16.99 | [Frida Drop Down Potty Training Seat for Toddlers & Kids, Easy to ](https://parseshelf.com/best-sellers/asin/B0GPZQZZ28/) |
| 3 | `B0GV621HD7` | **152** | #58 Computers & Accessories | $249.99 | [Amazon Kindle Paperwhite Signature Edition 32GB (newest model), T](https://parseshelf.com/best-sellers/asin/B0GV621HD7/) |
| 4 | `B077PZLX6M` | **150** | #23 Industrial & Scientific | $9.99 | [DIYMAG Magnetic Hooks 20pcs 30lbs+ Cruise Essentials 2027 Magnet ](https://parseshelf.com/best-sellers/asin/B077PZLX6M/) |
| 5 | `B07PBFNYXV` | **115** | #35 Dairy, Eggs & Plant-Based Alternatives | $27.54 | [Califia Farms - Oat Barista Blend Oat Milk, 32 Oz (Pack of 6), Sh](https://parseshelf.com/best-sellers/asin/B07PBFNYXV/) |
| 6 | `B08J8G3K3N` | **103** | #4 Bikes, Skates & Ride-Ons | $139.99 | [Step2 Up & Down Rapid Ride & Hide Roller Coaster Toy for Kids, 9 ](https://parseshelf.com/best-sellers/asin/B08J8G3K3N/) |
| 7 | `B0F5W7BQ2G` | **93** | #8 Electronics for Kids | $299.99 | [Nex Playground - The Active Play System for Kids & Families + 12-](https://parseshelf.com/best-sellers/asin/B0F5W7BQ2G/) |
| 8 | `B0HFT5R8Z3` | **79** | #70 Grills & Outdoor Cooking | $39.99 | [The Ultimate Meat Resting Bag™ by Smoker Chef - 21" Black Heavy-D](https://parseshelf.com/best-sellers/asin/B0HFT5R8Z3/) |
| 9 | `B0DW8BK5RD` | **57** | #50 Freezers | $79.99 | [3.5 Cu.Ft Chest Freezer with 7 Temperature Settings, Black | F.W.](https://parseshelf.com/best-sellers/asin/B0DW8BK5RD/) |
| 10 | `B09BDGQYW5` | **39** | #6 Kitchen & Dining | $29.99 | [Crock-Pot Electric Lunch Box, Portable Food Warmer, Blush Pink, 2](https://parseshelf.com/best-sellers/asin/B09BDGQYW5/) |
| 11 | `B0B2RM68G2` | **38** | #5 Skin Care | $16.00 | [BIODANCE Bio-Collagen Real Deep Mask for Hydrating & Plumping (4e](https://parseshelf.com/best-sellers/asin/B0B2RM68G2/) |
| 12 | `B0CTJGJL2T` | **38** | #1 Home Décor | $16.99 | [GODONLIF Candle Warmer Lamp with Timer, Birthday Gifts for Women ](https://parseshelf.com/best-sellers/asin/B0CTJGJL2T/) |
| 13 | `B0CFPJYX7P` | **37** | #6 Computers & Accessories | $129.99 | [Amazon Kindle Paperwhite 16GB (2024 model) – 7" glare-free displa](https://parseshelf.com/best-sellers/asin/B0CFPJYX7P/) |
| 14 | `B0CDLT9DZL` | **36** | #23 Digital Picture Frames | $109.99 | [Skyrhyme 15.6'' Digital Picture Frame with 1920x1080 IPS Touch Sc](https://parseshelf.com/best-sellers/asin/B0CDLT9DZL/) |
| 15 | `B077RTL1HJ` | **35** | #71 Skin Care | $25.00 | [Illiyoon Ceramide Ato Concentrate Cream | Moisturizer for Dry & S](https://parseshelf.com/best-sellers/asin/B077RTL1HJ/) |
| 16 | `B0FK124QCT` | **35** | #9 Kitchen & Dining | $34.99 | [Owala FreeSip Sway Stainless Steel Water Bottle 30 oz Black Cherr](https://parseshelf.com/best-sellers/asin/B0FK124QCT/) |
| 17 | `B0C15QKM3X` | **34** | #41 Dogs | $19.99 | [WOOF Pupsicle Interactive Dog Ball Toy for Dogs 25-75 lbs - Green](https://parseshelf.com/best-sellers/asin/B0C15QKM3X/) |
| 18 | `B0764HS4SL` | **33** | #3 Kitchen Utensils & Gadgets | $24.99 | [Fullstar Pro Original Vegetable Chopper & Spiralizer, All-in-1 Ki](https://parseshelf.com/best-sellers/asin/B0764HS4SL/) |
| 19 | `B0H4TPXYYY` | **33** | #12 Memorabilia Display & Storage | $20.99 | [VLENAEG Portable 4 Pocket Trading Card Binder, Holds 440 Cards, 5](https://parseshelf.com/best-sellers/asin/B0H4TPXYYY/) |
| 20 | `B0HJ9ZXCSD` | **33** | #17 Electronics | $299.00 | [Apple Watch Series 12 GPS 42mm Smartwatch | Light Gold Aluminum C](https://parseshelf.com/best-sellers/asin/B0HJ9ZXCSD/) |

## Top 15 Brands by Live ChatGPT Lookups & Top-100 Presence

| Brand | Ranked Top-100 ASINs | Best Rank | ChatGPT Lookups (7d) |
|---|---:|---:|---:|
| [Medicube](https://parseshelf.com/best-sellers/brand/medicube/) | 12 | #2 | **167** |
| [YORWEN](https://parseshelf.com/best-sellers/brand/yorwen/) | 1 | #59 | **157** |
| [Frida](https://parseshelf.com/best-sellers/brand/frida/) | 11 | #6 | **156** |
| [DIYMAG](https://parseshelf.com/best-sellers/brand/diymag/) | 1 | #23 | **150** |
| [Apple](https://parseshelf.com/best-sellers/brand/apple/) | 99 | #1 | **142** |
| [Kitsch](https://parseshelf.com/best-sellers/brand/kitsch/) | 33 | #1 | **133** |
| [Califia](https://parseshelf.com/best-sellers/brand/califia/) | 1 | #35 | **115** |
| [Step2](https://parseshelf.com/best-sellers/brand/step2/) | 4 | #4 | **103** |
| [Bedsure](https://parseshelf.com/best-sellers/brand/bedsure/) | 20 | #5 | **102** |
| [Nex Playground](https://parseshelf.com/best-sellers/brand/nex-playground/) | 1 | #8 | **93** |
| [Owala](https://parseshelf.com/best-sellers/brand/owala/) | 17 | #1 | **84** |
| [Scotch](https://parseshelf.com/best-sellers/brand/scotch/) | 30 | #1 | **63** |
| [KitchenAid](https://parseshelf.com/best-sellers/brand/kitchenaid/) | 17 | #2 | **59** |
| [Melissa & Doug](https://parseshelf.com/best-sellers/brand/melissa-doug/) | 25 | #5 | **54** |
| [KODAK](https://parseshelf.com/best-sellers/brand/kodak/) | 26 | #2 | **54** |

*Notes: Best Sellers ranks are observed public list positions on Amazon.com. Sales estimates are calibrated on observed public Amazon past-month unit floor badges (`bs_bought`). ChatGPT lookup counts reflect verified `ChatGPT-User` page fetches to ParseShelf, not recommendations or sales. ParseShelf is not affiliated with Amazon or OpenAI.*
