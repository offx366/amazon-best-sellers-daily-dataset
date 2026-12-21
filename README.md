# Amazon US Best Sellers, Sales Benchmarks & ChatGPT Shopping Demand Daily Dataset (2026)

Updated automatically every day from [ParseShelf](https://parseshelf.com/best-sellers/) (**Latest snapshot: `2026-12-21`**).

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
| [Health & Household](https://parseshelf.com/best-sellers/hpc/sales-estimator/) | 95,000+ | 68,506+ | 26,150+ | $14.60 | [FBA Calc](https://parseshelf.com/best-sellers/hpc/fba-calculator/) |
| [Beauty & Personal Care](https://parseshelf.com/best-sellers/beauty/sales-estimator/) | 63,200+ | 52,208+ | 17,400+ | $14.60 | [FBA Calc](https://parseshelf.com/best-sellers/beauty/fba-calculator/) |
| [Home & Kitchen](https://parseshelf.com/best-sellers/home-garden/sales-estimator/) | 39,250+ | 40,169+ | 10,800+ | $22.99 | [FBA Calc](https://parseshelf.com/best-sellers/home-garden/fba-calculator/) |
| [Grocery & Gourmet Food](https://parseshelf.com/best-sellers/grocery/sales-estimator/) | 36,000+ | 36,829+ | 9,900+ | $7.99 | [FBA Calc](https://parseshelf.com/best-sellers/grocery/fba-calculator/) |
| [Office Products](https://parseshelf.com/best-sellers/office-products/sales-estimator/) | 28,750+ | 35,734+ | 7,900+ | $16.99 | [FBA Calc](https://parseshelf.com/best-sellers/office-products/fba-calculator/) |
| [Toys & Games](https://parseshelf.com/best-sellers/toys-and-games/sales-estimator/) | 30,600+ | 28,898+ | 8,400+ | $21.99 | [FBA Calc](https://parseshelf.com/best-sellers/toys-and-games/fba-calculator/) |
| [Sports & Outdoors](https://parseshelf.com/best-sellers/sporting-goods/sales-estimator/) | 20,750+ | 25,312+ | 5,700+ | $19.60 | [FBA Calc](https://parseshelf.com/best-sellers/sporting-goods/fba-calculator/) |
| [Pet Supplies](https://parseshelf.com/best-sellers/pet-supplies/sales-estimator/) | 18,650+ | 22,312+ | 5,150+ | $14.94 | [FBA Calc](https://parseshelf.com/best-sellers/pet-supplies/fba-calculator/) |
| [Baby](https://parseshelf.com/best-sellers/baby-products/sales-estimator/) | 18,850+ | 20,438+ | 5,200+ | $19.99 | [FBA Calc](https://parseshelf.com/best-sellers/baby-products/fba-calculator/) |
| [Kitchen & Dining](https://parseshelf.com/best-sellers/kitchen/sales-estimator/) | 16,200+ | 19,333+ | 4,450+ | $20.38 | [FBA Calc](https://parseshelf.com/best-sellers/kitchen/fba-calculator/) |
| [Tools & Home Improvement](https://parseshelf.com/best-sellers/hi/sales-estimator/) | 21,050+ | 17,860+ | 5,800+ | $16.98 | [FBA Calc](https://parseshelf.com/best-sellers/hi/fba-calculator/) |
| [Clothing, Shoes & Jewelry](https://parseshelf.com/best-sellers/fashion/sales-estimator/) | 12,900+ | 16,583+ | 3,550+ | $15.28 | [FBA Calc](https://parseshelf.com/best-sellers/fashion/fba-calculator/) |
| [Arts, Crafts & Sewing](https://parseshelf.com/best-sellers/arts-crafts/sales-estimator/) | 10,950+ | 14,951+ | 3,000+ | $12.89 | [FBA Calc](https://parseshelf.com/best-sellers/arts-crafts/fba-calculator/) |
| [Patio, Lawn & Garden](https://parseshelf.com/best-sellers/lawn-garden/sales-estimator/) | 12,500+ | 14,026+ | 3,450+ | $27.99 | [FBA Calc](https://parseshelf.com/best-sellers/lawn-garden/fba-calculator/) |
| [Automotive](https://parseshelf.com/best-sellers/automotive/sales-estimator/) | 9,300+ | 13,755+ | 2,550+ | $16.99 | [FBA Calc](https://parseshelf.com/best-sellers/automotive/fba-calculator/) |

## Top 20 Amazon Products ChatGPT Looked Up Most (Last 7 Days)

Because Amazon's `robots.txt` blocks ChatGPT's live browsing agent, ChatGPT reads public Best Sellers trackers like ParseShelf for current prices, ranks, and specs.

| # | ASIN | ChatGPT Lookups (7d) | Category Rank | Price | Product |
|---:|---|---:|---|---:|---|
| 1 | `B0HKX1PZKB` | **163** | #88 Furniture | — | [YORWEN 14 In Queen Bed Frame, Metal Platform Bed 15-Minute Solo S](https://parseshelf.com/best-sellers/asin/B0HKX1PZKB/) |
| 2 | `B0GPZQZZ28` | **155** | #6 Potty Training | $16.99 | [Frida Drop Down Potty Training Seat for Toddlers & Kids, Easy to ](https://parseshelf.com/best-sellers/asin/B0GPZQZZ28/) |
| 3 | `B077PZLX6M` | **150** | #38 Industrial & Scientific | $9.99 | [DIYMAG Magnetic Hooks 20pcs 30lbs+ Cruise Essentials 2027 Magnet ](https://parseshelf.com/best-sellers/asin/B077PZLX6M/) |
| 4 | `B08J8G3K3N` | **134** | #17 Bikes, Skates & Ride-Ons | $139.99 | [Step2 Up & Down Rapid Ride & Hide Roller Coaster Toy for Kids, 9 ](https://parseshelf.com/best-sellers/asin/B08J8G3K3N/) |
| 5 | `B0F5W7BQ2G` | **126** | #28 Electronics for Kids | $299.99 | [Nex Playground - The Active Play System for Kids & Families + 12-](https://parseshelf.com/best-sellers/asin/B0F5W7BQ2G/) |
| 6 | `B0HQ4L14HX` | **121** | #48 Irons & Steamers | $67.98 | [Lomexi Steamer for Clothes, 15s Fast Heat Up Travel Handheld Garm](https://parseshelf.com/best-sellers/asin/B0HQ4L14HX/) |
| 7 | `B0FH6YL3XC` | **112** | #1 Kitchen Utensils & Gadgets | $24.98 | [Astercook Bamboo Cutting Boards for Kitchen | Reversible boards w](https://parseshelf.com/best-sellers/asin/B0FH6YL3XC/) |
| 8 | `B07Z5LGZJM` | **82** | #9 Bedding | $29.99 | [Waitu Wearable Blanket Sweatshirt Gifts for Women and Men, Warm a](https://parseshelf.com/best-sellers/asin/B07Z5LGZJM/) |
| 9 | `B0FXJ8VZ39` | **82** | #3 Computers & Accessories | $119.99 | [Amazon Kindle 16GB (newest model), Now thinner, lighter, and fast](https://parseshelf.com/best-sellers/asin/B0FXJ8VZ39/) |
| 10 | `B0D22TGD88` | **71** | #27 Kitchen & Dining | $39.99 | [TRAVELISIMO Electric Lunch Box for Adults 100W Heated Lunch Box F](https://parseshelf.com/best-sellers/asin/B0D22TGD88/) |
| 11 | `B0GV621HD7` | **71** | #86 Computers & Accessories | — | [Amazon Kindle Paperwhite Signature Edition 32GB (newest model), T](https://parseshelf.com/best-sellers/asin/B0GV621HD7/) |
| 12 | `B01HRCU3SW` | **67** | #11 Tools & Home Improvement | $17.49 | [RAK Magnetic Wristband for Tools, 10 Powerful Magnets, Holds Scre](https://parseshelf.com/best-sellers/asin/B01HRCU3SW/) |
| 13 | `B0764HS4SL` | **64** | #3 Kitchen Utensils & Gadgets | $24.99 | [Fullstar Pro Original Vegetable Chopper & Spiralizer, All-in-1 Ki](https://parseshelf.com/best-sellers/asin/B0764HS4SL/) |
| 14 | `B01ECMRFTA` | **61** | #10 Interior Accessories | $33.99 | [Car Trunk Organizer for SUV & Truck Cargo Storage, Large, Black |](https://parseshelf.com/best-sellers/asin/B01ECMRFTA/) |
| 15 | `B07K6YKZBK` | **61** | #5 Exterior Accessories | $24.99 | [EcoNour Windshield Cover for Ice and Snow, Car Front Window Snow ](https://parseshelf.com/best-sellers/asin/B07K6YKZBK/) |
| 16 | `B0HTQDF4XP` | **61** | #78 Dogs | $17.09 | [PFOXAD Interactive Dog Toy Ball, Automatic Moving Dog Toys with R](https://parseshelf.com/best-sellers/asin/B0HTQDF4XP/) |
| 17 | `B0DZFGTCLR` | **59** | #6 Home Décor | $18.99 | [Candle Warmer Lamp with Timer Home Decor Birthday Gifts for Women](https://parseshelf.com/best-sellers/asin/B0DZFGTCLR/) |
| 18 | `B096S3QHWL` | **56** | #39 Cats | $19.54 | [Mora Pets Self Warming Cat Bed Self Heating Cat Dog Mat Pet Pad E](https://parseshelf.com/best-sellers/asin/B096S3QHWL/) |
| 19 | `B0BLXZ4YBJ` | **56** | #6 Hair Care | $9.99 | [YANIBEST Adjustable Soft Satin Bonnet Sleeping Reduce Frizz, Doub](https://parseshelf.com/best-sellers/asin/B0BLXZ4YBJ/) |
| 20 | `B0HTFJ4PBZ` | **53** | #24 Organization & Storage | $18.88 | [Sheep-Shaped Yarn Holder,Yarn Dispenser for Knitting and Crochet ](https://parseshelf.com/best-sellers/asin/B0HTFJ4PBZ/) |

## Top 15 Brands by Live ChatGPT Lookups & Top-100 Presence

| Brand | Ranked Top-100 ASINs | Best Rank | ChatGPT Lookups (7d) |
|---|---:|---:|---:|
| [Frida](https://parseshelf.com/best-sellers/brand/frida/) | 13 | #6 | **182** |
| [Apple](https://parseshelf.com/best-sellers/brand/apple/) | 98 | #1 | **177** |
| [Medicube](https://parseshelf.com/best-sellers/brand/medicube/) | 12 | #2 | **172** |
| [DIYMAG](https://parseshelf.com/best-sellers/brand/diymag/) | 2 | #38 | **150** |
| [Step2](https://parseshelf.com/best-sellers/brand/step2/) | 3 | #17 | **134** |
| [Astercook](https://parseshelf.com/best-sellers/brand/astercook/) | 10 | #1 | **129** |
| [Nex Playground](https://parseshelf.com/best-sellers/brand/nex-playground/) | 1 | #28 | **126** |
| [Lomexi](https://parseshelf.com/best-sellers/brand/lomexi/) | 1 | #48 | **121** |
| [Kitsch](https://parseshelf.com/best-sellers/brand/kitsch/) | 30 | #1 | **104** |
| [Bedsure](https://parseshelf.com/best-sellers/brand/bedsure/) | 18 | #3 | **104** |
| [Waitu](https://parseshelf.com/best-sellers/brand/waitu/) | 1 | #9 | **82** |
| [LEGO](https://parseshelf.com/best-sellers/brand/lego/) | 70 | #2 | **79** |
| [Scotch](https://parseshelf.com/best-sellers/brand/scotch/) | 25 | #1 | **79** |
| [Melissa & Doug](https://parseshelf.com/best-sellers/brand/melissa-doug/) | 30 | #2 | **79** |
| [AstroAI](https://parseshelf.com/best-sellers/brand/astroai/) | 9 | #1 | **72** |

*Notes: Best Sellers ranks are observed public list positions on Amazon.com. Sales estimates are calibrated on observed public Amazon past-month unit floor badges (`bs_bought`). ChatGPT lookup counts reflect verified `ChatGPT-User` page fetches to ParseShelf, not recommendations or sales. ParseShelf is not affiliated with Amazon or OpenAI.*
