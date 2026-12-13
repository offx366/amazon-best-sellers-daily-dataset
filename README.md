# Amazon US Best Sellers, Sales Benchmarks & ChatGPT Shopping Demand Daily Dataset (2026)

Updated automatically every day from [ParseShelf](https://parseshelf.com/best-sellers/) (**Latest snapshot: `2026-12-13`**).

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
| [Health & Household](https://parseshelf.com/best-sellers/hpc/sales-estimator/) | 95,850+ | 68,435+ | 26,400+ | $14.95 | [FBA Calc](https://parseshelf.com/best-sellers/hpc/fba-calculator/) |
| [Beauty & Personal Care](https://parseshelf.com/best-sellers/beauty/sales-estimator/) | 57,950+ | 52,333+ | 15,950+ | $13.62 | [FBA Calc](https://parseshelf.com/best-sellers/beauty/fba-calculator/) |
| [Grocery & Gourmet Food](https://parseshelf.com/best-sellers/grocery/sales-estimator/) | 35,250+ | 37,432+ | 9,700+ | $8.76 | [FBA Calc](https://parseshelf.com/best-sellers/grocery/fba-calculator/) |
| [Home & Kitchen](https://parseshelf.com/best-sellers/home-garden/sales-estimator/) | 37,500+ | 36,235+ | 10,350+ | $20.99 | [FBA Calc](https://parseshelf.com/best-sellers/home-garden/fba-calculator/) |
| [Office Products](https://parseshelf.com/best-sellers/office-products/sales-estimator/) | 29,900+ | 35,321+ | 7,150+ | $16.99 | [FBA Calc](https://parseshelf.com/best-sellers/office-products/fba-calculator/) |
| [Toys & Games](https://parseshelf.com/best-sellers/toys-and-games/sales-estimator/) | 29,200+ | 27,773+ | 8,050+ | $21.99 | [FBA Calc](https://parseshelf.com/best-sellers/toys-and-games/fba-calculator/) |
| [Sports & Outdoors](https://parseshelf.com/best-sellers/sporting-goods/sales-estimator/) | 19,100+ | 27,230+ | 4,600+ | $19.95 | [FBA Calc](https://parseshelf.com/best-sellers/sporting-goods/fba-calculator/) |
| [Pet Supplies](https://parseshelf.com/best-sellers/pet-supplies/sales-estimator/) | 19,700+ | 23,600+ | 5,400+ | $14.98 | [FBA Calc](https://parseshelf.com/best-sellers/pet-supplies/fba-calculator/) |
| [Baby](https://parseshelf.com/best-sellers/baby-products/sales-estimator/) | 18,550+ | 21,536+ | 5,100+ | $19.98 | [FBA Calc](https://parseshelf.com/best-sellers/baby-products/fba-calculator/) |
| [Kitchen & Dining](https://parseshelf.com/best-sellers/kitchen/sales-estimator/) | 15,550+ | 19,498+ | 4,300+ | $19.99 | [FBA Calc](https://parseshelf.com/best-sellers/kitchen/fba-calculator/) |
| [Tools & Home Improvement](https://parseshelf.com/best-sellers/hi/sales-estimator/) | 21,150+ | 17,123+ | 5,800+ | $15.99 | [FBA Calc](https://parseshelf.com/best-sellers/hi/fba-calculator/) |
| [Patio, Lawn & Garden](https://parseshelf.com/best-sellers/lawn-garden/sales-estimator/) | 12,100+ | 15,435+ | 3,350+ | $25.99 | [FBA Calc](https://parseshelf.com/best-sellers/lawn-garden/fba-calculator/) |
| [Clothing, Shoes & Jewelry](https://parseshelf.com/best-sellers/fashion/sales-estimator/) | 10,500+ | 15,208+ | 2,900+ | $15.29 | [FBA Calc](https://parseshelf.com/best-sellers/fashion/fba-calculator/) |
| [Arts, Crafts & Sewing](https://parseshelf.com/best-sellers/arts-crafts/sales-estimator/) | 10,250+ | 14,944+ | 2,800+ | $11.97 | [FBA Calc](https://parseshelf.com/best-sellers/arts-crafts/fba-calculator/) |
| [Automotive](https://parseshelf.com/best-sellers/automotive/sales-estimator/) | 8,800+ | 12,130+ | 2,450+ | $16.38 | [FBA Calc](https://parseshelf.com/best-sellers/automotive/fba-calculator/) |

## Top 20 Amazon Products ChatGPT Looked Up Most (Last 7 Days)

Because Amazon's `robots.txt` blocks ChatGPT's live browsing agent, ChatGPT reads public Best Sellers trackers like ParseShelf for current prices, ranks, and specs.

| # | ASIN | ChatGPT Lookups (7d) | Category Rank | Price | Product |
|---:|---|---:|---|---:|---|
| 1 | `B0HKX1PZKB` | **156** | #48 Furniture | $48.99 | [YORWEN 14 In Queen Bed Frame, Metal Platform Bed 15-Minute Solo S](https://parseshelf.com/best-sellers/asin/B0HKX1PZKB/) |
| 2 | `B0GV621HD7` | **148** | #47 Computers & Accessories | $249.99 | [Amazon Kindle Paperwhite Signature Edition 32GB (newest model), T](https://parseshelf.com/best-sellers/asin/B0GV621HD7/) |
| 3 | `B077PZLX6M` | **143** | #18 Industrial & Scientific | $9.99 | [DIYMAG Magnetic Hooks 20pcs 30lbs+ Cruise Essentials 2026 Magnet ](https://parseshelf.com/best-sellers/asin/B077PZLX6M/) |
| 4 | `B0GPZQZZ28` | **142** | #6 Potty Training | $16.99 | [Frida Drop Down Potty Training Seat for Toddlers & Kids, Easy to ](https://parseshelf.com/best-sellers/asin/B0GPZQZZ28/) |
| 5 | `B0CN8QLS4K` | **90** | #69 Computers & Accessories | $396.49 | [Deco 7 Pro Tri-Band WiFi 7 BE10000 Whole Home Mesh System 6-Strea](https://parseshelf.com/best-sellers/asin/B0CN8QLS4K/) |
| 6 | `B0HFT5R8Z3` | **87** | #70 Grills & Outdoor Cooking | $39.99 | [The Ultimate Meat Resting Bag™ by Smoker Chef - 21" Black Heavy-D](https://parseshelf.com/best-sellers/asin/B0HFT5R8Z3/) |
| 7 | `B0F5W7BQ2G` | **54** | #1 Electronics for Kids | $349.99 | [Nex Playground - The Active Play System for Kids & Families + 12-](https://parseshelf.com/best-sellers/asin/B0F5W7BQ2G/) |
| 8 | `B0DGPSZVW3` | **52** | #9 Skin Care | $10.08 | [medicube Collagen Jelly Cream, Moisturizing Cream for Plump Skin,](https://parseshelf.com/best-sellers/asin/B0DGPSZVW3/) |
| 9 | `B08TCD1RTK` | **51** | #90 Toys & Games | $104.99 | [Flycatcher smART Sketcher 2.0 Projector, Step-by-Step Drawing, Ki](https://parseshelf.com/best-sellers/asin/B08TCD1RTK/) |
| 10 | `B07PBFNYXV` | **50** | #41 Dairy, Eggs & Plant-Based Alternatives | $26.94 | [Califia Farms - Oat Barista Blend Oat Milk, 32 Oz (Pack of 6), Sh](https://parseshelf.com/best-sellers/asin/B07PBFNYXV/) |
| 11 | `B0DBF65JYY` | **48** | #17 Skin Care | $14.60 | [medicube PDRN Pink Peptide Serum with Salmon DNA, Firmer, Even-Lo](https://parseshelf.com/best-sellers/asin/B0DBF65JYY/) |
| 12 | `B0B2RM68G2` | **39** | #5 Skin Care | $19.00 | [BIODANCE Bio-Collagen Real Deep Mask for Hydrating & Plumping (4e](https://parseshelf.com/best-sellers/asin/B0B2RM68G2/) |
| 13 | `B09V7Z4TJG` | **37** | #2 Beauty & Personal Care | $14.60 | [medicube Toner Pads Zero Pore Pad 2.0 for Exfoliation and Pore Ca](https://parseshelf.com/best-sellers/asin/B09V7Z4TJG/) |
| 14 | `B0DTKCN3Z4` | **37** | #30 Skin Care | $16.10 | [medicube Capsule Cream with Salmon DNA PDRN, Glow & Firming Moist](https://parseshelf.com/best-sellers/asin/B0DTKCN3Z4/) |
| 15 | `B077RTL1HJ` | **35** | #51 Skin Care | $25.00 | [Illiyoon Ceramide Ato Concentrate Cream | Moisturizer for Dry & S](https://parseshelf.com/best-sellers/asin/B077RTL1HJ/) |
| 16 | `B0CPLVLFK2` | **35** | #50 Kitchen & Dining | $35.95 | [Turelar Immersion Blender Handheld Corded, 1100W 5 in 1 Hand Blen](https://parseshelf.com/best-sellers/asin/B0CPLVLFK2/) |
| 17 | `B01MDTVZTZ` | **33** | #45 Skin Care | $6.00 | [The Ordinary Niacinamide 10% + Zinc 1%, Smoothing Serum for Blemi](https://parseshelf.com/best-sellers/asin/B01MDTVZTZ/) |
| 18 | `B0BRKPVZB4` | **33** | #16 Electronics | $19.99 | [BolaButty Portable Bluetooth Speaker, Up to 24 Hour Playtime, Gif](https://parseshelf.com/best-sellers/asin/B0BRKPVZB4/) |
| 19 | `B0FK124QCT` | **33** | #10 Kitchen & Dining | $34.99 | [Owala FreeSip Sway Stainless Steel Water Bottle 30 oz Black Cherr](https://parseshelf.com/best-sellers/asin/B0FK124QCT/) |
| 20 | `B0HJB69GJL` | **33** | #1 Headphones | — | [Apple AirPods 5 Wireless Earbuds with Active Noise Cancellation |](https://parseshelf.com/best-sellers/asin/B0HJB69GJL/) |

## Top 15 Brands by Live ChatGPT Lookups & Top-100 Presence

| Brand | Ranked Top-100 ASINs | Best Rank | ChatGPT Lookups (7d) |
|---|---:|---:|---:|
| [Medicube](https://parseshelf.com/best-sellers/brand/medicube/) | 12 | #2 | **229** |
| [YORWEN](https://parseshelf.com/best-sellers/brand/yorwen/) | 1 | #48 | **156** |
| [Frida](https://parseshelf.com/best-sellers/brand/frida/) | 9 | #6 | **147** |
| [DIYMAG](https://parseshelf.com/best-sellers/brand/diymag/) | 1 | #18 | **143** |
| [Apple](https://parseshelf.com/best-sellers/brand/apple/) | 104 | #1 | **117** |
| [Deco](https://parseshelf.com/best-sellers/brand/deco/) | 2 | #69 | **90** |
| [Kitsch](https://parseshelf.com/best-sellers/brand/kitsch/) | 33 | #1 | **74** |
| [Bedsure](https://parseshelf.com/best-sellers/brand/bedsure/) | 21 | #5 | **71** |
| [Owala](https://parseshelf.com/best-sellers/brand/owala/) | 16 | #1 | **63** |
| [Nex Playground](https://parseshelf.com/best-sellers/brand/nex-playground/) | 1 | #1 | **54** |
| [KODAK](https://parseshelf.com/best-sellers/brand/kodak/) | 25 | #2 | **53** |
| [Scotch](https://parseshelf.com/best-sellers/brand/scotch/) | 25 | #1 | **52** |
| [Califia](https://parseshelf.com/best-sellers/brand/califia/) | 1 | #41 | **50** |
| [Biodance](https://parseshelf.com/best-sellers/brand/biodance/) | 2 | #5 | **48** |
| [Christmas](https://parseshelf.com/best-sellers/brand/christmas/) | 33 | #1 | **45** |

*Notes: Best Sellers ranks are observed public list positions on Amazon.com. Sales estimates are calibrated on observed public Amazon past-month unit floor badges (`bs_bought`). ChatGPT lookup counts reflect verified `ChatGPT-User` page fetches to ParseShelf, not recommendations or sales. ParseShelf is not affiliated with Amazon or OpenAI.*
