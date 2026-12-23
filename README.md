# Amazon US Best Sellers, Sales Benchmarks & ChatGPT Shopping Demand Daily Dataset (2026)

Updated automatically every day from [ParseShelf](https://parseshelf.com/best-sellers/) (**Latest snapshot: `2026-12-23`**).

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
| [Health & Household](https://parseshelf.com/best-sellers/hpc/sales-estimator/) | 95,250+ | 70,915+ | 26,250+ | $12.97 | [FBA Calc](https://parseshelf.com/best-sellers/hpc/fba-calculator/) |
| [Beauty & Personal Care](https://parseshelf.com/best-sellers/beauty/sales-estimator/) | 59,350+ | 50,949+ | 16,350+ | $12.97 | [FBA Calc](https://parseshelf.com/best-sellers/beauty/fba-calculator/) |
| [Home & Kitchen](https://parseshelf.com/best-sellers/home-garden/sales-estimator/) | 41,050+ | 40,714+ | 11,300+ | $23.38 | [FBA Calc](https://parseshelf.com/best-sellers/home-garden/fba-calculator/) |
| [Grocery & Gourmet Food](https://parseshelf.com/best-sellers/grocery/sales-estimator/) | 35,800+ | 38,383+ | 9,850+ | — | [FBA Calc](https://parseshelf.com/best-sellers/grocery/fba-calculator/) |
| [Office Products](https://parseshelf.com/best-sellers/office-products/sales-estimator/) | 29,350+ | 34,244+ | 8,100+ | $19.99 | [FBA Calc](https://parseshelf.com/best-sellers/office-products/fba-calculator/) |
| [Toys & Games](https://parseshelf.com/best-sellers/toys-and-games/sales-estimator/) | 30,750+ | 28,943+ | 8,450+ | $20.99 | [FBA Calc](https://parseshelf.com/best-sellers/toys-and-games/fba-calculator/) |
| [Sports & Outdoors](https://parseshelf.com/best-sellers/sporting-goods/sales-estimator/) | 20,700+ | 24,842+ | 5,700+ | $18.99 | [FBA Calc](https://parseshelf.com/best-sellers/sporting-goods/fba-calculator/) |
| [Pet Supplies](https://parseshelf.com/best-sellers/pet-supplies/sales-estimator/) | 18,850+ | 22,579+ | 5,200+ | $12.98 | [FBA Calc](https://parseshelf.com/best-sellers/pet-supplies/fba-calculator/) |
| [Kitchen & Dining](https://parseshelf.com/best-sellers/kitchen/sales-estimator/) | 17,250+ | 20,212+ | 4,750+ | $19.99 | [FBA Calc](https://parseshelf.com/best-sellers/kitchen/fba-calculator/) |
| [Baby](https://parseshelf.com/best-sellers/baby-products/sales-estimator/) | 18,500+ | 19,906+ | 5,100+ | $20.55 | [FBA Calc](https://parseshelf.com/best-sellers/baby-products/fba-calculator/) |
| [Tools & Home Improvement](https://parseshelf.com/best-sellers/hi/sales-estimator/) | 21,250+ | 17,986+ | 5,850+ | $16.98 | [FBA Calc](https://parseshelf.com/best-sellers/hi/fba-calculator/) |
| [Arts, Crafts & Sewing](https://parseshelf.com/best-sellers/arts-crafts/sales-estimator/) | 11,500+ | 15,374+ | 3,150+ | $11.99 | [FBA Calc](https://parseshelf.com/best-sellers/arts-crafts/fba-calculator/) |
| [Clothing, Shoes & Jewelry](https://parseshelf.com/best-sellers/fashion/sales-estimator/) | 13,200+ | 14,827+ | 3,650+ | $15.53 | [FBA Calc](https://parseshelf.com/best-sellers/fashion/fba-calculator/) |
| [Patio, Lawn & Garden](https://parseshelf.com/best-sellers/lawn-garden/sales-estimator/) | 12,500+ | 14,457+ | 3,450+ | $26.99 | [FBA Calc](https://parseshelf.com/best-sellers/lawn-garden/fba-calculator/) |
| [Automotive](https://parseshelf.com/best-sellers/automotive/sales-estimator/) | 9,400+ | 14,130+ | 2,600+ | $17.99 | [FBA Calc](https://parseshelf.com/best-sellers/automotive/fba-calculator/) |

## Top 20 Amazon Products ChatGPT Looked Up Most (Last 7 Days)

Because Amazon's `robots.txt` blocks ChatGPT's live browsing agent, ChatGPT reads public Best Sellers trackers like ParseShelf for current prices, ranks, and specs.

| # | ASIN | ChatGPT Lookups (7d) | Category Rank | Price | Product |
|---:|---|---:|---|---:|---|
| 1 | `B0HKX1PZKB` | **160** | #88 Furniture | — | [YORWEN 14 In Queen Bed Frame, Metal Platform Bed 15-Minute Solo S](https://parseshelf.com/best-sellers/asin/B0HKX1PZKB/) |
| 2 | `B0F5W7BQ2G` | **156** | #22 Electronics for Kids | $299.99 | [Nex Playground - The Active Play System for Kids & Families + 12-](https://parseshelf.com/best-sellers/asin/B0F5W7BQ2G/) |
| 3 | `B0FH6YL3XC` | **153** | #3 Kitchen Utensils & Gadgets | $24.99 | [Astercook Bamboo Cutting Boards for Kitchen | Reversible boards w](https://parseshelf.com/best-sellers/asin/B0FH6YL3XC/) |
| 4 | `B0HQ4L14HX` | **152** | #53 Irons & Steamers | $67.98 | [Lomexi Steamer for Clothes, 15s Fast Heat Up Travel Handheld Garm](https://parseshelf.com/best-sellers/asin/B0HQ4L14HX/) |
| 5 | `B0GPZQZZ28` | **145** | #6 Potty Training | $16.99 | [Frida Drop Down Potty Training Seat for Toddlers & Kids, Easy to ](https://parseshelf.com/best-sellers/asin/B0GPZQZZ28/) |
| 6 | `B077PZLX6M` | **128** | #39 Industrial & Scientific | $9.99 | [DIYMAG Magnetic Hooks 20pcs 30lbs+ Cruise Essentials 2027 Magnet ](https://parseshelf.com/best-sellers/asin/B077PZLX6M/) |
| 7 | `B0FXJ8VZ39` | **117** | #3 Computers & Accessories | $119.99 | [Amazon Kindle 16GB (newest model), Now thinner, lighter, and fast](https://parseshelf.com/best-sellers/asin/B0FXJ8VZ39/) |
| 8 | `B07Z5LGZJM` | **116** | #36 Bedding | $29.99 | [Waitu Wearable Blanket Sweatshirt Gifts for Women and Men, Warm a](https://parseshelf.com/best-sellers/asin/B07Z5LGZJM/) |
| 9 | `B01HRCU3SW` | **112** | #9 Tools & Home Improvement | $17.49 | [RAK Magnetic Wristband for Tools, 10 Powerful Magnets, Holds Scre](https://parseshelf.com/best-sellers/asin/B01HRCU3SW/) |
| 10 | `B0D22TGD88` | **110** | #85 Kitchen & Dining | $35.99 | [TRAVELISIMO Electric Lunch Box for Adults 100W Heated Lunch Box F](https://parseshelf.com/best-sellers/asin/B0D22TGD88/) |
| 11 | `B0DZFGTCLR` | **104** | #4 Home Décor | $16.99 | [Candle Warmer Lamp with Timer Home Decor Birthday Gifts for Women](https://parseshelf.com/best-sellers/asin/B0DZFGTCLR/) |
| 12 | `B01ECMRFTA` | **101** | #16 Interior Accessories | $45.99 | [Car Trunk Organizer for SUV & Truck Cargo Storage, Large, Black |](https://parseshelf.com/best-sellers/asin/B01ECMRFTA/) |
| 13 | `B07K6YKZBK` | **95** | #5 Exterior Accessories | $24.99 | [EcoNour Windshield Cover for Ice and Snow, Car Front Window Snow ](https://parseshelf.com/best-sellers/asin/B07K6YKZBK/) |
| 14 | `B0HTQDF4XP` | **95** | #78 Dogs | $17.09 | [PFOXAD Interactive Dog Toy Ball, Automatic Moving Dog Toys with R](https://parseshelf.com/best-sellers/asin/B0HTQDF4XP/) |
| 15 | `B096S3QHWL` | **93** | #92 Pet Supplies | $19.54 | [Mora Pets Self Warming Cat Bed Self Heating Cat Dog Mat Pet Pad E](https://parseshelf.com/best-sellers/asin/B096S3QHWL/) |
| 16 | `B0BLXZ4YBJ` | **92** | #6 Hair Care | — | [YANIBEST Adjustable Soft Satin Bonnet Sleeping Reduce Frizz, Doub](https://parseshelf.com/best-sellers/asin/B0BLXZ4YBJ/) |
| 17 | `B0764HS4SL` | **89** | #2 Kitchen Utensils & Gadgets | $29.99 | [Fullstar Pro Original Vegetable Chopper & Spiralizer, All-in-1 Ki](https://parseshelf.com/best-sellers/asin/B0764HS4SL/) |
| 18 | `B08J8G3K3N` | **87** | #29 Bikes, Skates & Ride-Ons | $139.99 | [Step2 Up & Down Rapid Ride & Hide Roller Coaster Toy for Kids, 9 ](https://parseshelf.com/best-sellers/asin/B08J8G3K3N/) |
| 19 | `B0D2W5VW9V` | **84** | #51 Baby & Toddler Toys | $6.99 | [3 Pack Ring Teether Silicone Baby Teether Toys, Teething Toys Rin](https://parseshelf.com/best-sellers/asin/B0D2W5VW9V/) |
| 20 | `B0FKLYKC9N` | **84** | #39 Outdoor Recreation | — | [DeeKom Rechargeable Hand Warmers 2 Pack,15H*2 Long Safe Heat | 60](https://parseshelf.com/best-sellers/asin/B0FKLYKC9N/) |

## Top 15 Brands by Live ChatGPT Lookups & Top-100 Presence

| Brand | Ranked Top-100 ASINs | Best Rank | ChatGPT Lookups (7d) |
|---|---:|---:|---:|
| [Frida](https://parseshelf.com/best-sellers/brand/frida/) | 13 | #6 | **210** |
| [Medicube](https://parseshelf.com/best-sellers/brand/medicube/) | 13 | #1 | **196** |
| [Apple](https://parseshelf.com/best-sellers/brand/apple/) | 101 | #1 | **187** |
| [Astercook](https://parseshelf.com/best-sellers/brand/astercook/) | 10 | #2 | **182** |
| [Nex Playground](https://parseshelf.com/best-sellers/brand/nex-playground/) | 1 | #22 | **156** |
| [Lomexi](https://parseshelf.com/best-sellers/brand/lomexi/) | 1 | #53 | **152** |
| [DIYMAG](https://parseshelf.com/best-sellers/brand/diymag/) | 2 | #39 | **128** |
| [LEGO](https://parseshelf.com/best-sellers/brand/lego/) | 66 | #3 | **123** |
| [Scotch](https://parseshelf.com/best-sellers/brand/scotch/) | 26 | #1 | **122** |
| [RAK](https://parseshelf.com/best-sellers/brand/rak/) | 2 | #9 | **116** |
| [Waitu](https://parseshelf.com/best-sellers/brand/waitu/) | 1 | #36 | **116** |
| [TRAVELISIMO](https://parseshelf.com/best-sellers/brand/travelisimo/) | 2 | #84 | **110** |
| [Veken](https://parseshelf.com/best-sellers/brand/veken/) | 10 | #17 | **109** |
| [Candle](https://parseshelf.com/best-sellers/brand/candle/) | 8 | #4 | **107** |
| [Melissa & Doug](https://parseshelf.com/best-sellers/brand/melissa-doug/) | 28 | #3 | **102** |

*Notes: Best Sellers ranks are observed public list positions on Amazon.com. Sales estimates are calibrated on observed public Amazon past-month unit floor badges (`bs_bought`). ChatGPT lookup counts reflect verified `ChatGPT-User` page fetches to ParseShelf, not recommendations or sales. ParseShelf is not affiliated with Amazon or OpenAI.*
