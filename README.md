# Amazon US Best Sellers, Sales Benchmarks & ChatGPT Shopping Demand Daily Dataset (2026)

Updated automatically every day from [ParseShelf](https://parseshelf.com/best-sellers/) (**Latest snapshot: `2026-12-30`**).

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
| [Health & Household](https://parseshelf.com/best-sellers/hpc/sales-estimator/) | 97,750+ | 72,733+ | 26,900+ | $14.97 | [FBA Calc](https://parseshelf.com/best-sellers/hpc/fba-calculator/) |
| [Beauty & Personal Care](https://parseshelf.com/best-sellers/beauty/sales-estimator/) | 62,400+ | 52,969+ | 17,200+ | $13.48 | [FBA Calc](https://parseshelf.com/best-sellers/beauty/fba-calculator/) |
| [Home & Kitchen](https://parseshelf.com/best-sellers/home-garden/sales-estimator/) | 39,850+ | 39,681+ | 10,950+ | $19.99 | [FBA Calc](https://parseshelf.com/best-sellers/home-garden/fba-calculator/) |
| [Grocery & Gourmet Food](https://parseshelf.com/best-sellers/grocery/sales-estimator/) | 36,300+ | 39,174+ | 10,000+ | $7.49 | [FBA Calc](https://parseshelf.com/best-sellers/grocery/fba-calculator/) |
| [Office Products](https://parseshelf.com/best-sellers/office-products/sales-estimator/) | 28,150+ | 33,059+ | 7,750+ | $16.89 | [FBA Calc](https://parseshelf.com/best-sellers/office-products/fba-calculator/) |
| [Toys & Games](https://parseshelf.com/best-sellers/toys-and-games/sales-estimator/) | 30,750+ | 29,507+ | 8,450+ | $19.97 | [FBA Calc](https://parseshelf.com/best-sellers/toys-and-games/fba-calculator/) |
| [Pet Supplies](https://parseshelf.com/best-sellers/pet-supplies/sales-estimator/) | 18,950+ | 25,859+ | 4,950+ | $14.99 | [FBA Calc](https://parseshelf.com/best-sellers/pet-supplies/fba-calculator/) |
| [Sports & Outdoors](https://parseshelf.com/best-sellers/sporting-goods/sales-estimator/) | 19,850+ | 22,812+ | 5,450+ | $17.99 | [FBA Calc](https://parseshelf.com/best-sellers/sporting-goods/fba-calculator/) |
| [Kitchen & Dining](https://parseshelf.com/best-sellers/kitchen/sales-estimator/) | 17,800+ | 21,581+ | 4,500+ | $17.99 | [FBA Calc](https://parseshelf.com/best-sellers/kitchen/fba-calculator/) |
| [Baby](https://parseshelf.com/best-sellers/baby-products/sales-estimator/) | 18,150+ | 21,227+ | 5,000+ | $19.99 | [FBA Calc](https://parseshelf.com/best-sellers/baby-products/fba-calculator/) |
| [Tools & Home Improvement](https://parseshelf.com/best-sellers/hi/sales-estimator/) | 20,950+ | 16,740+ | 5,750+ | $14.99 | [FBA Calc](https://parseshelf.com/best-sellers/hi/fba-calculator/) |
| [Clothing, Shoes & Jewelry](https://parseshelf.com/best-sellers/fashion/sales-estimator/) | 13,300+ | 15,189+ | 3,650+ | $14.99 | [FBA Calc](https://parseshelf.com/best-sellers/fashion/fba-calculator/) |
| [Patio, Lawn & Garden](https://parseshelf.com/best-sellers/lawn-garden/sales-estimator/) | 12,500+ | 15,012+ | 3,450+ | $23.92 | [FBA Calc](https://parseshelf.com/best-sellers/lawn-garden/fba-calculator/) |
| [Automotive](https://parseshelf.com/best-sellers/automotive/sales-estimator/) | 9,500+ | 13,772+ | 2,600+ | $15.99 | [FBA Calc](https://parseshelf.com/best-sellers/automotive/fba-calculator/) |
| [Arts, Crafts & Sewing](https://parseshelf.com/best-sellers/arts-crafts/sales-estimator/) | 10,950+ | 13,650+ | 3,000+ | $9.99 | [FBA Calc](https://parseshelf.com/best-sellers/arts-crafts/fba-calculator/) |

## Top 20 Amazon Products ChatGPT Looked Up Most (Last 7 Days)

Because Amazon's `robots.txt` blocks ChatGPT's live browsing agent, ChatGPT reads public Best Sellers trackers like ParseShelf for current prices, ranks, and specs.

| # | ASIN | ChatGPT Lookups (7d) | Category Rank | Price | Product |
|---:|---|---:|---|---:|---|
| 1 | `B0BHTXDTJ1` | **171** | #1 Arts, Crafts & Sewing | $27.95 | [Lamare Vision Board Book -1000+ Images, Vision Board Supplies for](https://parseshelf.com/best-sellers/asin/B0BHTXDTJ1/) |
| 2 | `B00BAGTNAQ` | **150** | #75 Cats | $24.99 | [ChomChom Roller Pet Hair Remover – Original Size Reusable Lint Ro](https://parseshelf.com/best-sellers/asin/B00BAGTNAQ/) |
| 3 | `B01LYNW421` | **144** | #5 Bedding | $59.99 | [Beckham Hotel Collection Bed Pillows Queen Size Set of 2 | Down A](https://parseshelf.com/best-sellers/asin/B01LYNW421/) |
| 4 | `B08FVHS5R1` | **139** | #3 Dairy, Eggs & Plant-Based Alternatives | $17.99 | [Horizon Organic Shelf Stable Whole Milk Boxes, 18ct​ | 8g Protein](https://parseshelf.com/best-sellers/asin/B08FVHS5R1/) |
| 5 | `B0GCM26PJW` | **117** | #22 Salon & Spa Equipment | $65.54 | [Massage Headrest for Bed, Massage Face Cradle at Home Adjustable ](https://parseshelf.com/best-sellers/asin/B0GCM26PJW/) |
| 6 | `B0GJZDCH9J` | **113** | #15 Arts, Crafts & Sewing | $8.99 | [Callist Korean Sticker Book, Food and Daily Life Theme - 1300+ Cu](https://parseshelf.com/best-sellers/asin/B0GJZDCH9J/) |
| 7 | `B0D56CNCW1` | **112** | #34 Binoculars & Scopes | $499.00 | [TOPDON TS004 Thermal Imaging Monocular, 13mm 50Hz Night Vision | ](https://parseshelf.com/best-sellers/asin/B0D56CNCW1/) |
| 8 | `B0GPZQZZ28` | **105** | #6 Potty Training | $16.99 | [Frida Drop Down Potty Training Seat for Toddlers & Kids, Easy to ](https://parseshelf.com/best-sellers/asin/B0GPZQZZ28/) |
| 9 | `B0FT21HKZ6` | **104** | #2 Monitors | $69.97 | [Sceptre New 22-Inch Gaming Monitor, FHD 1080p, Up to 144Hz, HDMI,](https://parseshelf.com/best-sellers/asin/B0FT21HKZ6/) |
| 10 | `B0FXJ8VZ39` | **96** | #3 Computers & Accessories | $119.99 | [Amazon Kindle 16GB (newest model), Now thinner, lighter, and fast](https://parseshelf.com/best-sellers/asin/B0FXJ8VZ39/) |
| 11 | `B0764HS4SL` | **95** | #11 Kitchen Utensils & Gadgets | $29.99 | [Fullstar Pro Original Vegetable Chopper & Spiralizer, All-in-1 Ki](https://parseshelf.com/best-sellers/asin/B0764HS4SL/) |
| 12 | `B0113UZJE2` | **91** | #1 Kitchen Utensils & Gadgets | $9.99 | [Etekcity Food Kitchen Scale, Digital Grams and Ounces, 11lb | Tar](https://parseshelf.com/best-sellers/asin/B0113UZJE2/) |
| 13 | `B077Z1R28P` | **90** | #14 Toys & Games | $9.97 | [Taco Cat Goat Cheese Pizza Card Game, Age 7+, 2-8 Players | Great](https://parseshelf.com/best-sellers/asin/B077Z1R28P/) |
| 14 | `B0CFQFMC4F` | **88** | #26 Kitchen & Dining | $43.99 | [REALINN Under Sink Organizer, L-Shaped 2 Tier Pull Out Cabinet Or](https://parseshelf.com/best-sellers/asin/B0CFQFMC4F/) |
| 15 | `B0D49BN9GS` | **85** | #33 Exercise & Fitness | $32.00 | [CRZ YOGA Secretsculpt Leggings 25" | Butterlift, Buttery Soft, Mo](https://parseshelf.com/best-sellers/asin/B0D49BN9GS/) |
| 16 | `B0GLR8B1SP` | **85** | #5 Office Products | $14.99 | [Blue Sky 2027 Weekly & Monthly Planner Calendar, 8.5"x11", Enterp](https://parseshelf.com/best-sellers/asin/B0GLR8B1SP/) |
| 17 | `B0HDP3FRRJ` | **85** | #97 Lighting & Ceiling Fans | $139.99 | [One Fire 3D Galaxy Projector, 66 Scenes HD Star Projector Bluetoo](https://parseshelf.com/best-sellers/asin/B0HDP3FRRJ/) |
| 18 | `B0HKX1PZKB` | **82** | #88 Furniture | — | [YORWEN 14 In Queen Bed Frame, Metal Platform Bed 15-Minute Solo S](https://parseshelf.com/best-sellers/asin/B0HKX1PZKB/) |
| 19 | `B08KXKVT4K` | **80** | #36 Home & Kitchen | $18.99 | [Vtopmart 25 Pack Clear Plastic Drawer Organizers with Non-slip Ru](https://parseshelf.com/best-sellers/asin/B08KXKVT4K/) |
| 20 | `B0B2RM68G2` | **76** | #5 Skin Care | $19.00 | [BIODANCE Bio-Collagen Real Deep Mask for Hydrating & Plumping (4e](https://parseshelf.com/best-sellers/asin/B0B2RM68G2/) |

## Top 15 Brands by Live ChatGPT Lookups & Top-100 Presence

| Brand | Ranked Top-100 ASINs | Best Rank | ChatGPT Lookups (7d) |
|---|---:|---:|---:|
| [Apple](https://parseshelf.com/best-sellers/brand/apple/) | 101 | #1 | **475** |
| [Medicube](https://parseshelf.com/best-sellers/brand/medicube/) | 12 | #1 | **343** |
| [LEGO](https://parseshelf.com/best-sellers/brand/lego/) | 79 | #2 | **265** |
| [Anker](https://parseshelf.com/best-sellers/brand/anker/) | 34 | #1 | **262** |
| [Scotch](https://parseshelf.com/best-sellers/brand/scotch/) | 22 | #1 | **209** |
| [AstroAI](https://parseshelf.com/best-sellers/brand/astroai/) | 9 | #1 | **186** |
| [Lamare](https://parseshelf.com/best-sellers/brand/lamare/) | 2 | #1 | **174** |
| [Vtopmart](https://parseshelf.com/best-sellers/brand/vtopmart/) | 7 | #2 | **163** |
| [Horizon](https://parseshelf.com/best-sellers/brand/horizon/) | 6 | #3 | **159** |
| [KitchenAid](https://parseshelf.com/best-sellers/brand/kitchenaid/) | 14 | #3 | **157** |
| [Levoit](https://parseshelf.com/best-sellers/brand/levoit/) | 16 | #1 | **155** |
| [KODAK](https://parseshelf.com/best-sellers/brand/kodak/) | 31 | #2 | **152** |
| [Frida](https://parseshelf.com/best-sellers/brand/frida/) | 15 | #6 | **152** |
| [ChomChom Roller](https://parseshelf.com/best-sellers/brand/chomchom-roller/) | 1 | #75 | **150** |
| [Veken](https://parseshelf.com/best-sellers/brand/veken/) | 11 | #10 | **146** |

*Notes: Best Sellers ranks are observed public list positions on Amazon.com. Sales estimates are calibrated on observed public Amazon past-month unit floor badges (`bs_bought`). ChatGPT lookup counts reflect verified `ChatGPT-User` page fetches to ParseShelf, not recommendations or sales. ParseShelf is not affiliated with Amazon or OpenAI.*
