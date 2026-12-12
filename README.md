# Amazon US Best Sellers, Sales Benchmarks & ChatGPT Shopping Demand Daily Dataset (2026)

Updated automatically every day from [ParseShelf](https://parseshelf.com/best-sellers/) (**Latest snapshot: `2026-12-12`**).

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
| [Health & Household](https://parseshelf.com/best-sellers/hpc/sales-estimator/) | 95,000+ | 68,637+ | 26,150+ | $14.70 | [FBA Calc](https://parseshelf.com/best-sellers/hpc/fba-calculator/) |
| [Beauty & Personal Care](https://parseshelf.com/best-sellers/beauty/sales-estimator/) | 56,750+ | 52,960+ | 15,650+ | $13.48 | [FBA Calc](https://parseshelf.com/best-sellers/beauty/fba-calculator/) |
| [Grocery & Gourmet Food](https://parseshelf.com/best-sellers/grocery/sales-estimator/) | 35,000+ | 37,511+ | 9,650+ | $8.39 | [FBA Calc](https://parseshelf.com/best-sellers/grocery/fba-calculator/) |
| [Home & Kitchen](https://parseshelf.com/best-sellers/home-garden/sales-estimator/) | 34,800+ | 34,408+ | 9,600+ | $20.98 | [FBA Calc](https://parseshelf.com/best-sellers/home-garden/fba-calculator/) |
| [Office Products](https://parseshelf.com/best-sellers/office-products/sales-estimator/) | 28,200+ | 31,667+ | 7,150+ | $17.04 | [FBA Calc](https://parseshelf.com/best-sellers/office-products/fba-calculator/) |
| [Toys & Games](https://parseshelf.com/best-sellers/toys-and-games/sales-estimator/) | 26,600+ | 25,385+ | 7,300+ | $21.99 | [FBA Calc](https://parseshelf.com/best-sellers/toys-and-games/fba-calculator/) |
| [Sports & Outdoors](https://parseshelf.com/best-sellers/sporting-goods/sales-estimator/) | 17,350+ | 24,676+ | 4,750+ | $19.49 | [FBA Calc](https://parseshelf.com/best-sellers/sporting-goods/fba-calculator/) |
| [Pet Supplies](https://parseshelf.com/best-sellers/pet-supplies/sales-estimator/) | 19,200+ | 23,000+ | 5,300+ | $14.98 | [FBA Calc](https://parseshelf.com/best-sellers/pet-supplies/fba-calculator/) |
| [Baby](https://parseshelf.com/best-sellers/baby-products/sales-estimator/) | 18,300+ | 20,357+ | 5,050+ | $19.99 | [FBA Calc](https://parseshelf.com/best-sellers/baby-products/fba-calculator/) |
| [Kitchen & Dining](https://parseshelf.com/best-sellers/kitchen/sales-estimator/) | 14,750+ | 17,435+ | 4,050+ | $19.98 | [FBA Calc](https://parseshelf.com/best-sellers/kitchen/fba-calculator/) |
| [Tools & Home Improvement](https://parseshelf.com/best-sellers/hi/sales-estimator/) | 20,600+ | 16,714+ | 5,650+ | $15.98 | [FBA Calc](https://parseshelf.com/best-sellers/hi/fba-calculator/) |
| [Patio, Lawn & Garden](https://parseshelf.com/best-sellers/lawn-garden/sales-estimator/) | 11,850+ | 16,379+ | 3,250+ | $25.99 | [FBA Calc](https://parseshelf.com/best-sellers/lawn-garden/fba-calculator/) |
| [Arts, Crafts & Sewing](https://parseshelf.com/best-sellers/arts-crafts/sales-estimator/) | 10,000+ | 15,002+ | 2,750+ | $11.97 | [FBA Calc](https://parseshelf.com/best-sellers/arts-crafts/fba-calculator/) |
| [Clothing, Shoes & Jewelry](https://parseshelf.com/best-sellers/fashion/sales-estimator/) | 10,350+ | 13,769+ | 2,850+ | $15.38 | [FBA Calc](https://parseshelf.com/best-sellers/fashion/fba-calculator/) |
| [Automotive](https://parseshelf.com/best-sellers/automotive/sales-estimator/) | 9,050+ | 11,872+ | 2,500+ | $16.24 | [FBA Calc](https://parseshelf.com/best-sellers/automotive/fba-calculator/) |

## Top 20 Amazon Products ChatGPT Looked Up Most (Last 7 Days)

Because Amazon's `robots.txt` blocks ChatGPT's live browsing agent, ChatGPT reads public Best Sellers trackers like ParseShelf for current prices, ranks, and specs.

| # | ASIN | ChatGPT Lookups (7d) | Category Rank | Price | Product |
|---:|---|---:|---|---:|---|
| 1 | `B0HKX1PZKB` | **155** | #48 Furniture | $48.99 | [YORWEN 14 In Queen Bed Frame, Metal Platform Bed 15-Minute Solo S](https://parseshelf.com/best-sellers/asin/B0HKX1PZKB/) |
| 2 | `B0GV621HD7` | **144** | #42 Computers & Accessories | $249.99 | [Amazon Kindle Paperwhite Signature Edition 32GB (newest model), T](https://parseshelf.com/best-sellers/asin/B0GV621HD7/) |
| 3 | `B077PZLX6M` | **142** | #16 Industrial & Scientific | $9.99 | [DIYMAG Magnetic Hooks 20pcs 30lbs+ Cruise Essentials 2026 Magnet ](https://parseshelf.com/best-sellers/asin/B077PZLX6M/) |
| 4 | `B0GPZQZZ28` | **141** | #6 Potty Training | $16.99 | [Frida Drop Down Potty Training Seat for Toddlers & Kids, Easy to ](https://parseshelf.com/best-sellers/asin/B0GPZQZZ28/) |
| 5 | `B0CN8QLS4K` | **104** | #71 Computers & Accessories | $396.49 | [Deco 7 Pro Tri-Band WiFi 7 BE10000 Whole Home Mesh System 6-Strea](https://parseshelf.com/best-sellers/asin/B0CN8QLS4K/) |
| 6 | `B0HFT5R8Z3` | **67** | #70 Grills & Outdoor Cooking | $39.99 | [The Ultimate Meat Resting Bag™ by Smoker Chef - 21" Black Heavy-D](https://parseshelf.com/best-sellers/asin/B0HFT5R8Z3/) |
| 7 | `B0DGPSZVW3` | **66** | #11 Skin Care | $10.08 | [medicube Collagen Jelly Cream, Moisturizing Cream for Plump Skin,](https://parseshelf.com/best-sellers/asin/B0DGPSZVW3/) |
| 8 | `B0DBF65JYY` | **61** | #18 Skin Care | $14.60 | [medicube PDRN Pink Peptide Serum with Salmon DNA, Firmer, Even-Lo](https://parseshelf.com/best-sellers/asin/B0DBF65JYY/) |
| 9 | `B08TCD1RTK` | **52** | #90 Toys & Games | $104.99 | [Flycatcher smART Sketcher 2.0 Projector, Step-by-Step Drawing, Ki](https://parseshelf.com/best-sellers/asin/B08TCD1RTK/) |
| 10 | `B0DTKCN3Z4` | **47** | #30 Skin Care | $16.10 | [medicube Capsule Cream with Salmon DNA PDRN, Glow & Firming Moist](https://parseshelf.com/best-sellers/asin/B0DTKCN3Z4/) |
| 11 | `B01MDTVZTZ` | **45** | #44 Skin Care | $6.00 | [The Ordinary Niacinamide 10% + Zinc 1%, Smoothing Serum for Blemi](https://parseshelf.com/best-sellers/asin/B01MDTVZTZ/) |
| 12 | `B0D49BN9GS` | **41** | #66 Exercise & Fitness | $32.00 | [CRZ YOGA Secretsculpt Leggings 25" | Butterlift, Buttery Soft, Mo](https://parseshelf.com/best-sellers/asin/B0D49BN9GS/) |
| 13 | `B09V7Z4TJG` | **40** | #2 Beauty & Personal Care | $14.60 | [medicube Toner Pads Zero Pore Pad 2.0 for Exfoliation and Pore Ca](https://parseshelf.com/best-sellers/asin/B09V7Z4TJG/) |
| 14 | `B0B2RM68G2` | **40** | #5 Skin Care | $19.00 | [BIODANCE Bio-Collagen Real Deep Mask for Hydrating & Plumping (4e](https://parseshelf.com/best-sellers/asin/B0B2RM68G2/) |
| 15 | `B0D6SX8VLQ` | **36** | #5 Home Audio & Theater | $49.99 | [Amazon Echo Dot Max (newest model), Alexa speaker with room-filli](https://parseshelf.com/best-sellers/asin/B0D6SX8VLQ/) |
| 16 | `B077RTL1HJ` | **34** | #47 Skin Care | $25.00 | [Illiyoon Ceramide Ato Concentrate Cream | Moisturizer for Dry & S](https://parseshelf.com/best-sellers/asin/B077RTL1HJ/) |
| 17 | `B0BFC7WQ6R` | **34** | #2 Home Audio & Theater | $44.99 | [Amazon Echo Spot, Great for nightstands, offices and kitchens, Sm](https://parseshelf.com/best-sellers/asin/B0BFC7WQ6R/) |
| 18 | `B0F5W7BQ2G` | **33** | #2 Electronics for Kids | $288.00 | [Nex Playground - The Active Play System for Kids & Families + 12-](https://parseshelf.com/best-sellers/asin/B0F5W7BQ2G/) |
| 19 | `B0FK124QCT` | **33** | #10 Kitchen & Dining | $34.99 | [Owala FreeSip Sway Stainless Steel Water Bottle 30 oz Black Cherr](https://parseshelf.com/best-sellers/asin/B0FK124QCT/) |
| 20 | `B0HJB69GJL` | **33** | #1 Headphones | — | [Apple AirPods 5 Wireless Earbuds with Active Noise Cancellation |](https://parseshelf.com/best-sellers/asin/B0HJB69GJL/) |

## Top 15 Brands by Live ChatGPT Lookups & Top-100 Presence

| Brand | Ranked Top-100 ASINs | Best Rank | ChatGPT Lookups (7d) |
|---|---:|---:|---:|
| [Medicube](https://parseshelf.com/best-sellers/brand/medicube/) | 12 | #2 | **268** |
| [YORWEN](https://parseshelf.com/best-sellers/brand/yorwen/) | 1 | #48 | **155** |
| [Frida](https://parseshelf.com/best-sellers/brand/frida/) | 10 | #6 | **148** |
| [DIYMAG](https://parseshelf.com/best-sellers/brand/diymag/) | 1 | #16 | **142** |
| [Apple](https://parseshelf.com/best-sellers/brand/apple/) | 108 | #1 | **105** |
| [Deco](https://parseshelf.com/best-sellers/brand/deco/) | 2 | #71 | **104** |
| [Owala](https://parseshelf.com/best-sellers/brand/owala/) | 15 | #1 | **56** |
| [Scotch](https://parseshelf.com/best-sellers/brand/scotch/) | 24 | #1 | **55** |
| [KODAK](https://parseshelf.com/best-sellers/brand/kodak/) | 26 | #2 | **54** |
| [Bedsure](https://parseshelf.com/best-sellers/brand/bedsure/) | 21 | #5 | **51** |
| [LEGO](https://parseshelf.com/best-sellers/brand/lego/) | 86 | #1 | **50** |
| [Biodance](https://parseshelf.com/best-sellers/brand/biodance/) | 2 | #5 | **49** |
| [CRZ](https://parseshelf.com/best-sellers/brand/crz/) | 3 | #9 | **46** |
| [Kitsch](https://parseshelf.com/best-sellers/brand/kitsch/) | 33 | #1 | **40** |
| [Personalized](https://parseshelf.com/best-sellers/brand/personalized/) | 13 | #10 | **39** |

*Notes: Best Sellers ranks are observed public list positions on Amazon.com. Sales estimates are calibrated on observed public Amazon past-month unit floor badges (`bs_bought`). ChatGPT lookup counts reflect verified `ChatGPT-User` page fetches to ParseShelf, not recommendations or sales. ParseShelf is not affiliated with Amazon or OpenAI.*
