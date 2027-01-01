# Amazon US Best Sellers, Sales Benchmarks & ChatGPT Shopping Demand Daily Dataset (2026)

Updated automatically every day from [ParseShelf](https://parseshelf.com/best-sellers/) (**Latest snapshot: `2027-01-01`**).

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
| [Health & Household](https://parseshelf.com/best-sellers/hpc/sales-estimator/) | 97,050+ | 72,198+ | 26,750+ | $14.90 | [FBA Calc](https://parseshelf.com/best-sellers/hpc/fba-calculator/) |
| [Beauty & Personal Care](https://parseshelf.com/best-sellers/beauty/sales-estimator/) | 63,950+ | 52,691+ | 17,600+ | $13.37 | [FBA Calc](https://parseshelf.com/best-sellers/beauty/fba-calculator/) |
| [Home & Kitchen](https://parseshelf.com/best-sellers/home-garden/sales-estimator/) | 39,050+ | 40,579+ | 10,750+ | $19.99 | [FBA Calc](https://parseshelf.com/best-sellers/home-garden/fba-calculator/) |
| [Grocery & Gourmet Food](https://parseshelf.com/best-sellers/grocery/sales-estimator/) | 36,650+ | 38,047+ | 10,100+ | $7.49 | [FBA Calc](https://parseshelf.com/best-sellers/grocery/fba-calculator/) |
| [Office Products](https://parseshelf.com/best-sellers/office-products/sales-estimator/) | 28,400+ | 33,959+ | 7,800+ | $16.58 | [FBA Calc](https://parseshelf.com/best-sellers/office-products/fba-calculator/) |
| [Toys & Games](https://parseshelf.com/best-sellers/toys-and-games/sales-estimator/) | 31,500+ | 29,446+ | 8,700+ | $19.99 | [FBA Calc](https://parseshelf.com/best-sellers/toys-and-games/fba-calculator/) |
| [Pet Supplies](https://parseshelf.com/best-sellers/pet-supplies/sales-estimator/) | 18,950+ | 25,169+ | 5,150+ | $14.99 | [FBA Calc](https://parseshelf.com/best-sellers/pet-supplies/fba-calculator/) |
| [Sports & Outdoors](https://parseshelf.com/best-sellers/sporting-goods/sales-estimator/) | 19,900+ | 22,838+ | 5,500+ | $17.97 | [FBA Calc](https://parseshelf.com/best-sellers/sporting-goods/fba-calculator/) |
| [Kitchen & Dining](https://parseshelf.com/best-sellers/kitchen/sales-estimator/) | 17,400+ | 20,266+ | 4,800+ | $17.00 | [FBA Calc](https://parseshelf.com/best-sellers/kitchen/fba-calculator/) |
| [Baby](https://parseshelf.com/best-sellers/baby-products/sales-estimator/) | 17,550+ | 19,980+ | 4,850+ | $19.99 | [FBA Calc](https://parseshelf.com/best-sellers/baby-products/fba-calculator/) |
| [Tools & Home Improvement](https://parseshelf.com/best-sellers/hi/sales-estimator/) | 21,150+ | 16,639+ | 5,800+ | $14.99 | [FBA Calc](https://parseshelf.com/best-sellers/hi/fba-calculator/) |
| [Patio, Lawn & Garden](https://parseshelf.com/best-sellers/lawn-garden/sales-estimator/) | 12,550+ | 15,122+ | 3,450+ | $23.44 | [FBA Calc](https://parseshelf.com/best-sellers/lawn-garden/fba-calculator/) |
| [Clothing, Shoes & Jewelry](https://parseshelf.com/best-sellers/fashion/sales-estimator/) | 12,900+ | 14,929+ | 3,550+ | $14.99 | [FBA Calc](https://parseshelf.com/best-sellers/fashion/fba-calculator/) |
| [Arts, Crafts & Sewing](https://parseshelf.com/best-sellers/arts-crafts/sales-estimator/) | 10,600+ | 14,060+ | 2,900+ | $9.99 | [FBA Calc](https://parseshelf.com/best-sellers/arts-crafts/fba-calculator/) |
| [Automotive](https://parseshelf.com/best-sellers/automotive/sales-estimator/) | 9,350+ | 12,988+ | 2,550+ | $16.14 | [FBA Calc](https://parseshelf.com/best-sellers/automotive/fba-calculator/) |

## Top 20 Amazon Products ChatGPT Looked Up Most (Last 7 Days)

Because Amazon's `robots.txt` blocks ChatGPT's live browsing agent, ChatGPT reads public Best Sellers trackers like ParseShelf for current prices, ranks, and specs.

| # | ASIN | ChatGPT Lookups (7d) | Category Rank | Price | Product |
|---:|---|---:|---|---:|---|
| 1 | `B0BHTXDTJ1` | **177** | #1 Arts, Crafts & Sewing | $23.95 | [Lamare Vision Board Book -1000+ Images, Vision Board Supplies for](https://parseshelf.com/best-sellers/asin/B0BHTXDTJ1/) |
| 2 | `B01LYNW421` | **167** | #11 Bedding | $59.99 | [Beckham Hotel Collection Bed Pillows Queen Size Set of 2 | Down A](https://parseshelf.com/best-sellers/asin/B01LYNW421/) |
| 3 | `B0D56CNCW1` | **156** | #31 Binoculars & Scopes | $499.00 | [TOPDON TS004 Thermal Imaging Monocular, 13mm 50Hz Night Vision | ](https://parseshelf.com/best-sellers/asin/B0D56CNCW1/) |
| 4 | `B0GPZQZZ28` | **154** | #6 Potty Training | $16.99 | [Frida Drop Down Potty Training Seat for Toddlers & Kids, Easy to ](https://parseshelf.com/best-sellers/asin/B0GPZQZZ28/) |
| 5 | `B0FT21HKZ6` | **150** | #2 Monitors | $67.97 | [Sceptre New 22-Inch Gaming Monitor, FHD 1080p, Up to 144Hz, HDMI,](https://parseshelf.com/best-sellers/asin/B0FT21HKZ6/) |
| 6 | `B00BAGTNAQ` | **132** | #82 Cats | $24.99 | [ChomChom Roller Pet Hair Remover – Original Size Reusable Lint Ro](https://parseshelf.com/best-sellers/asin/B00BAGTNAQ/) |
| 7 | `B0GCM26PJW` | **122** | #23 Salon & Spa Equipment | $65.54 | [Massage Headrest for Bed, Massage Face Cradle at Home Adjustable ](https://parseshelf.com/best-sellers/asin/B0GCM26PJW/) |
| 8 | `B0FQJH54TR` | **121** | #5 DJ, Electronic Music & Karaoke | $59.00 | [DJI Mic Mini (2 TX + 1 Mobile RX), Ultralight, Active Noise Cance](https://parseshelf.com/best-sellers/asin/B0FQJH54TR/) |
| 9 | `B00EINBSEW` | **118** | #60 Bedding | $89.00 | [Coop Home Goods Original Adjustable Pillow, Queen Size Bed Pillow](https://parseshelf.com/best-sellers/asin/B00EINBSEW/) |
| 10 | `B015TKUPIC` | **111** | #10 Automotive | $99.95 | [NOCO Boost GB40 12V 1000A UltraSafe Portable Lithium Jump Starter](https://parseshelf.com/best-sellers/asin/B015TKUPIC/) |
| 11 | `B08FVHS5R1` | **103** | #7 Dairy, Eggs & Plant-Based Alternatives | $17.99 | [Horizon Organic Shelf Stable Whole Milk Boxes, 18ct​ | 8g Protein](https://parseshelf.com/best-sellers/asin/B08FVHS5R1/) |
| 12 | `B0CFQFMC4F` | **101** | #31 Kitchen & Dining | $43.99 | [REALINN Under Sink Organizer, L-Shaped 2 Tier Pull Out Cabinet Or](https://parseshelf.com/best-sellers/asin/B0CFQFMC4F/) |
| 13 | `B07QR4Q42L` | **99** | #28 Automotive | $27.19 | [AstroAI AIRUN H Tire Inflator Portable Air Compressor, 12V DC Tir](https://parseshelf.com/best-sellers/asin/B07QR4Q42L/) |
| 14 | `B08KXKVT4K` | **98** | #45 Home & Kitchen | $18.99 | [Vtopmart 25 Pack Clear Plastic Drawer Organizers with Non-slip Si](https://parseshelf.com/best-sellers/asin/B08KXKVT4K/) |
| 15 | `B0GLR8B1SP` | **95** | #8 Office Supplies | $14.99 | [Blue Sky 2027 Weekly & Monthly Planner Calendar, 8.5"x11", Enterp](https://parseshelf.com/best-sellers/asin/B0GLR8B1SP/) |
| 16 | `B0113UZJE2` | **92** | #1 Kitchen Utensils & Gadgets | $9.99 | [Etekcity Food Kitchen Scale, Digital Grams and Ounces, 11lb | Tar](https://parseshelf.com/best-sellers/asin/B0113UZJE2/) |
| 17 | `B0B2RM68G2` | **92** | #5 Skin Care | $19.00 | [BIODANCE Bio-Collagen Real Deep Mask for Hydrating & Plumping (4e](https://parseshelf.com/best-sellers/asin/B0B2RM68G2/) |
| 18 | `B0GJZDCH9J` | **90** | #15 Arts, Crafts & Sewing | $8.99 | [Callist Korean Sticker Book, Food and Daily Life Theme - 1300+ Cu](https://parseshelf.com/best-sellers/asin/B0GJZDCH9J/) |
| 19 | `B0C3QZ7SNF` | **88** | #26 Kitchen & Dining | $13.99 | [Cisily Sponge Holder for Kitchen Sink, Sink Organizer with Brush ](https://parseshelf.com/best-sellers/asin/B0C3QZ7SNF/) |
| 20 | `B0D49BN9GS` | **85** | #32 Exercise & Fitness | $32.00 | [CRZ YOGA Secretsculpt Leggings 25" | Butterlift, Buttery Soft, Mo](https://parseshelf.com/best-sellers/asin/B0D49BN9GS/) |

## Top 15 Brands by Live ChatGPT Lookups & Top-100 Presence

| Brand | Ranked Top-100 ASINs | Best Rank | ChatGPT Lookups (7d) |
|---|---:|---:|---:|
| [Apple](https://parseshelf.com/best-sellers/brand/apple/) | 100 | #1 | **429** |
| [Medicube](https://parseshelf.com/best-sellers/brand/medicube/) | 11 | #1 | **398** |
| [Anker](https://parseshelf.com/best-sellers/brand/anker/) | 35 | #1 | **306** |
| [LEGO](https://parseshelf.com/best-sellers/brand/lego/) | 78 | #2 | **254** |
| [Frida](https://parseshelf.com/best-sellers/brand/frida/) | 16 | #6 | **236** |
| [AstroAI](https://parseshelf.com/best-sellers/brand/astroai/) | 9 | #1 | **229** |
| [Scotch](https://parseshelf.com/best-sellers/brand/scotch/) | 22 | #1 | **228** |
| [Vtopmart](https://parseshelf.com/best-sellers/brand/vtopmart/) | 7 | #4 | **221** |
| [KitchenAid](https://parseshelf.com/best-sellers/brand/kitchenaid/) | 13 | #5 | **200** |
| [Lamare](https://parseshelf.com/best-sellers/brand/lamare/) | 2 | #1 | **177** |
| [Owala](https://parseshelf.com/best-sellers/brand/owala/) | 15 | #1 | **172** |
| [Levoit](https://parseshelf.com/best-sellers/brand/levoit/) | 15 | #1 | **169** |
| [Beckham](https://parseshelf.com/best-sellers/brand/beckham/) | 1 | #11 | **167** |
| [Veken](https://parseshelf.com/best-sellers/brand/veken/) | 10 | #15 | **167** |
| [TOPDON](https://parseshelf.com/best-sellers/brand/topdon/) | 2 | #31 | **164** |

*Notes: Best Sellers ranks are observed public list positions on Amazon.com. Sales estimates are calibrated on observed public Amazon past-month unit floor badges (`bs_bought`). ChatGPT lookup counts reflect verified `ChatGPT-User` page fetches to ParseShelf, not recommendations or sales. ParseShelf is not affiliated with Amazon or OpenAI.*
