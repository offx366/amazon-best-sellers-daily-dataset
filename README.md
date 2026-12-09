# Amazon US Best Sellers, Sales Benchmarks & ChatGPT Shopping Demand Daily Dataset (2026)

Updated automatically every day from [ParseShelf](https://parseshelf.com/best-sellers/) (**Latest snapshot: `2026-12-09`**).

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
| [Health & Household](https://parseshelf.com/best-sellers/hpc/sales-estimator/) | 93,600+ | 68,511+ | 25,800+ | $14.97 | [FBA Calc](https://parseshelf.com/best-sellers/hpc/fba-calculator/) |
| [Beauty & Personal Care](https://parseshelf.com/best-sellers/beauty/sales-estimator/) | 49,000+ | 48,666+ | 13,500+ | $13.76 | [FBA Calc](https://parseshelf.com/best-sellers/beauty/fba-calculator/) |
| [Grocery & Gourmet Food](https://parseshelf.com/best-sellers/grocery/sales-estimator/) | 34,500+ | 38,279+ | 9,500+ | $8.82 | [FBA Calc](https://parseshelf.com/best-sellers/grocery/fba-calculator/) |
| [Home & Kitchen](https://parseshelf.com/best-sellers/home-garden/sales-estimator/) | 34,700+ | 32,755+ | 9,550+ | $20.69 | [FBA Calc](https://parseshelf.com/best-sellers/home-garden/fba-calculator/) |
| [Office Products](https://parseshelf.com/best-sellers/office-products/sales-estimator/) | 26,300+ | 30,808+ | 7,250+ | $16.99 | [FBA Calc](https://parseshelf.com/best-sellers/office-products/fba-calculator/) |
| [Pet Supplies](https://parseshelf.com/best-sellers/pet-supplies/sales-estimator/) | 18,700+ | 23,456+ | 5,150+ | $14.97 | [FBA Calc](https://parseshelf.com/best-sellers/pet-supplies/fba-calculator/) |
| [Baby](https://parseshelf.com/best-sellers/baby-products/sales-estimator/) | 17,950+ | 20,670+ | 4,950+ | $19.96 | [FBA Calc](https://parseshelf.com/best-sellers/baby-products/fba-calculator/) |
| [Toys & Games](https://parseshelf.com/best-sellers/toys-and-games/sales-estimator/) | 21,750+ | 19,419+ | 6,000+ | $21.98 | [FBA Calc](https://parseshelf.com/best-sellers/toys-and-games/fba-calculator/) |
| [Patio, Lawn & Garden](https://parseshelf.com/best-sellers/lawn-garden/sales-estimator/) | 11,100+ | 16,341+ | 3,050+ | $25.99 | [FBA Calc](https://parseshelf.com/best-sellers/lawn-garden/fba-calculator/) |
| [Sports & Outdoors](https://parseshelf.com/best-sellers/sporting-goods/sales-estimator/) | 16,100+ | 16,240+ | 4,450+ | $18.75 | [FBA Calc](https://parseshelf.com/best-sellers/sporting-goods/fba-calculator/) |
| [Kitchen & Dining](https://parseshelf.com/best-sellers/kitchen/sales-estimator/) | 13,250+ | 16,221+ | 3,650+ | $19.96 | [FBA Calc](https://parseshelf.com/best-sellers/kitchen/fba-calculator/) |
| [Tools & Home Improvement](https://parseshelf.com/best-sellers/hi/sales-estimator/) | 19,200+ | 15,656+ | 5,300+ | $14.99 | [FBA Calc](https://parseshelf.com/best-sellers/hi/fba-calculator/) |
| [Clothing, Shoes & Jewelry](https://parseshelf.com/best-sellers/fashion/sales-estimator/) | 9,450+ | 13,976+ | 2,600+ | $15.27 | [FBA Calc](https://parseshelf.com/best-sellers/fashion/fba-calculator/) |
| [Industrial & Scientific](https://parseshelf.com/best-sellers/industrial/sales-estimator/) | 8,300+ | 11,147+ | 1,600+ | $14.22 | [FBA Calc](https://parseshelf.com/best-sellers/industrial/fba-calculator/) |
| [Arts, Crafts & Sewing](https://parseshelf.com/best-sellers/arts-crafts/sales-estimator/) | 9,050+ | 10,335+ | 2,500+ | $11.69 | [FBA Calc](https://parseshelf.com/best-sellers/arts-crafts/fba-calculator/) |

## Top 20 Amazon Products ChatGPT Looked Up Most (Last 7 Days)

Because Amazon's `robots.txt` blocks ChatGPT's live browsing agent, ChatGPT reads public Best Sellers trackers like ParseShelf for current prices, ranks, and specs.

| # | ASIN | ChatGPT Lookups (7d) | Category Rank | Price | Product |
|---:|---|---:|---|---:|---|
| 1 | `B0HKX1PZKB` | **153** | #29 Furniture | $46.59 | [YORWEN 14 In Queen Bed Frame, Metal Platform Bed 15-Minute Solo S](https://parseshelf.com/best-sellers/asin/B0HKX1PZKB/) |
| 2 | `B0GV621HD7` | **138** | #29 Computers & Accessories | $249.99 | [Amazon Kindle Paperwhite Signature Edition 32GB (newest model), T](https://parseshelf.com/best-sellers/asin/B0GV621HD7/) |
| 3 | `B077PZLX6M` | **133** | #13 Industrial & Scientific | $9.99 | [DIYMAG Magnetic Hooks 20pcs 30lbs+ Cruise Essentials 2026 Magnet ](https://parseshelf.com/best-sellers/asin/B077PZLX6M/) |
| 4 | `B0CN8QLS4K` | **126** | #93 Computers & Accessories | $449.99 | [Deco 7 Pro Tri-Band WiFi 7 BE10000 Whole Home Mesh System 6-Strea](https://parseshelf.com/best-sellers/asin/B0CN8QLS4K/) |
| 5 | `B0GPZQZZ28` | **103** | #6 Potty Training | $16.99 | [Frida Drop Down Potty Training Seat for Toddlers & Kids, Easy to ](https://parseshelf.com/best-sellers/asin/B0GPZQZZ28/) |
| 6 | `B0DBF65JYY` | **89** | #33 Personal Care | $18.90 | [medicube PDRN Pink Peptide Serum with Salmon DNA, Firmer, Even-Lo](https://parseshelf.com/best-sellers/asin/B0DBF65JYY/) |
| 7 | `B0DGPSZVW3` | **83** | #20 Personal Care | $14.90 | [medicube Collagen Jelly Cream, Moisturizing Cream for Plump Skin,](https://parseshelf.com/best-sellers/asin/B0DGPSZVW3/) |
| 8 | `B0C9MCCCS4` | **80** | #76 Building Supplies | $22.99 | [120W Solar Rechargeable 144 LED Work Light, 10000LM Flood Light (](https://parseshelf.com/best-sellers/asin/B0C9MCCCS4/) |
| 9 | `B08J8G3K3N` | **79** | #3 Bikes, Skates & Ride-Ons | $139.99 | [Step2 Up & Down Rapid Ride & Hide Roller Coaster Toy for Kids, 9 ](https://parseshelf.com/best-sellers/asin/B08J8G3K3N/) |
| 10 | `B0DTKCN3Z4` | **66** | #70 Personal Care | $19.90 | [medicube Capsule Cream with Salmon DNA PDRN, Glow & Firming Moist](https://parseshelf.com/best-sellers/asin/B0DTKCN3Z4/) |
| 11 | `B01MDTVZTZ` | **65** | #57 Personal Care | $6.00 | [The Ordinary Niacinamide 10% + Zinc 1%, Smoothing Serum for Blemi](https://parseshelf.com/best-sellers/asin/B01MDTVZTZ/) |
| 12 | `B0D77M8GYY` | **64** | #41 Novelty & More | $32.99 | [COSUSKET Snug Fit Unisex Adult Onesie Pajamas, Flannel Cosplay An](https://parseshelf.com/best-sellers/asin/B0D77M8GYY/) |
| 13 | `B0DZCRJS4V` | **61** | #100 Novelty & More | $29.99 | [JUOLOET Unisex Adult Onesie Pajamas Animal One Piece Snug Fit Hal](https://parseshelf.com/best-sellers/asin/B0DZCRJS4V/) |
| 14 | `B0CSXGZXM8` | **59** | #95 Electrical | $4.49 | [Black Zip Ties Assorted 12+8+6+4 inch, 200 Pack, Cable Ties, UV R](https://parseshelf.com/best-sellers/asin/B0CSXGZXM8/) |
| 15 | `B0D6SX8VLQ` | **55** | #6 Home Audio & Theater | $49.99 | [Amazon Echo Dot Max (newest model), Alexa speaker with room-filli](https://parseshelf.com/best-sellers/asin/B0D6SX8VLQ/) |
| 16 | `B09V7Z4TJG` | **53** | #4 Beauty & Personal Care | — | [medicube Toner Pads Zero Pore Pad 2.0 for Exfoliation and Pore Ca](https://parseshelf.com/best-sellers/asin/B09V7Z4TJG/) |
| 17 | `B07QSY7XK6` | **52** | #20 Shave & Hair Removal | $9.99 | [Pefei Tweezers Set - Professional Stainless Steel Tweezers for Ey](https://parseshelf.com/best-sellers/asin/B07QSY7XK6/) |
| 18 | `B0000532A2` | **51** | #11 Shave & Hair Removal | $6.79 | [Revlon Expert Slant Tip Tweezer, Black, 1 Count | High precision ](https://parseshelf.com/best-sellers/asin/B0000532A2/) |
| 19 | `B000EMUDVK` | **50** | #46 Shave & Hair Removal | $22.48 | [Tweezerman Slant Tweezer – Tweezerman Tweezers for Eyebrows Grani](https://parseshelf.com/best-sellers/asin/B000EMUDVK/) |
| 20 | `B006IB5T4W` | **45** | #47 Health Care | $15.69 | [Aquaphor Advanced Therapy Healing Ointment Skin Protectant, 14 OZ](https://parseshelf.com/best-sellers/asin/B006IB5T4W/) |

## Top 15 Brands by Live ChatGPT Lookups & Top-100 Presence

| Brand | Ranked Top-100 ASINs | Best Rank | ChatGPT Lookups (7d) |
|---|---:|---:|---:|
| [Medicube](https://parseshelf.com/best-sellers/brand/medicube/) | 12 | #3 | **331** |
| [YORWEN](https://parseshelf.com/best-sellers/brand/yorwen/) | 1 | #29 | **153** |
| [DIYMAG](https://parseshelf.com/best-sellers/brand/diymag/) | 1 | #13 | **133** |
| [Frida](https://parseshelf.com/best-sellers/brand/frida/) | 15 | #6 | **117** |
| [Apple](https://parseshelf.com/best-sellers/brand/apple/) | 107 | #1 | **101** |
| [LEGO](https://parseshelf.com/best-sellers/brand/lego/) | 87 | #1 | **82** |
| [Step2](https://parseshelf.com/best-sellers/brand/step2/) | 4 | #3 | **79** |
| [KitchenAid](https://parseshelf.com/best-sellers/brand/kitchenaid/) | 17 | #1 | **75** |
| [Anker](https://parseshelf.com/best-sellers/brand/anker/) | 30 | #1 | **75** |
| [Vtopmart](https://parseshelf.com/best-sellers/brand/vtopmart/) | 3 | #1 | **72** |
| [Beats](https://parseshelf.com/best-sellers/brand/beats/) | 8 | #3 | **70** |
| [Christmas](https://parseshelf.com/best-sellers/brand/christmas/) | 30 | #2 | **63** |
| [Bedsure](https://parseshelf.com/best-sellers/brand/bedsure/) | 20 | #4 | **56** |
| [Biodance](https://parseshelf.com/best-sellers/brand/biodance/) | 2 | #2 | **55** |
| [Revlon](https://parseshelf.com/best-sellers/brand/revlon/) | 6 | #11 | **55** |

*Notes: Best Sellers ranks are observed public list positions on Amazon.com. Sales estimates are calibrated on observed public Amazon past-month unit floor badges (`bs_bought`). ChatGPT lookup counts reflect verified `ChatGPT-User` page fetches to ParseShelf, not recommendations or sales. ParseShelf is not affiliated with Amazon or OpenAI.*
