# Amazon US Best Sellers, Sales Benchmarks & ChatGPT Shopping Demand Daily Dataset (2026)

Updated automatically every day from [ParseShelf](https://parseshelf.com/best-sellers/) (**Latest snapshot: `2026-12-31`**).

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
| [Health & Household](https://parseshelf.com/best-sellers/hpc/sales-estimator/) | 97,950+ | 72,081+ | 27,000+ | $14.95 | [FBA Calc](https://parseshelf.com/best-sellers/hpc/fba-calculator/) |
| [Beauty & Personal Care](https://parseshelf.com/best-sellers/beauty/sales-estimator/) | 63,900+ | 52,320+ | 17,600+ | $13.50 | [FBA Calc](https://parseshelf.com/best-sellers/beauty/fba-calculator/) |
| [Home & Kitchen](https://parseshelf.com/best-sellers/home-garden/sales-estimator/) | 39,000+ | 39,726+ | 10,750+ | $19.99 | [FBA Calc](https://parseshelf.com/best-sellers/home-garden/fba-calculator/) |
| [Grocery & Gourmet Food](https://parseshelf.com/best-sellers/grocery/sales-estimator/) | 36,600+ | 37,198+ | 10,100+ | $7.48 | [FBA Calc](https://parseshelf.com/best-sellers/grocery/fba-calculator/) |
| [Office Products](https://parseshelf.com/best-sellers/office-products/sales-estimator/) | 27,900+ | 33,996+ | 7,700+ | $16.38 | [FBA Calc](https://parseshelf.com/best-sellers/office-products/fba-calculator/) |
| [Toys & Games](https://parseshelf.com/best-sellers/toys-and-games/sales-estimator/) | 31,350+ | 28,844+ | 8,650+ | $19.98 | [FBA Calc](https://parseshelf.com/best-sellers/toys-and-games/fba-calculator/) |
| [Pet Supplies](https://parseshelf.com/best-sellers/pet-supplies/sales-estimator/) | 18,900+ | 25,117+ | 5,000+ | $14.99 | [FBA Calc](https://parseshelf.com/best-sellers/pet-supplies/fba-calculator/) |
| [Sports & Outdoors](https://parseshelf.com/best-sellers/sporting-goods/sales-estimator/) | 20,250+ | 22,766+ | 5,550+ | $17.37 | [FBA Calc](https://parseshelf.com/best-sellers/sporting-goods/fba-calculator/) |
| [Kitchen & Dining](https://parseshelf.com/best-sellers/kitchen/sales-estimator/) | 17,450+ | 20,723+ | 4,800+ | $17.09 | [FBA Calc](https://parseshelf.com/best-sellers/kitchen/fba-calculator/) |
| [Baby](https://parseshelf.com/best-sellers/baby-products/sales-estimator/) | 17,750+ | 20,320+ | 4,900+ | $19.99 | [FBA Calc](https://parseshelf.com/best-sellers/baby-products/fba-calculator/) |
| [Tools & Home Improvement](https://parseshelf.com/best-sellers/hi/sales-estimator/) | 20,700+ | 17,277+ | 5,700+ | $14.99 | [FBA Calc](https://parseshelf.com/best-sellers/hi/fba-calculator/) |
| [Patio, Lawn & Garden](https://parseshelf.com/best-sellers/lawn-garden/sales-estimator/) | 12,600+ | 15,165+ | 3,450+ | $23.22 | [FBA Calc](https://parseshelf.com/best-sellers/lawn-garden/fba-calculator/) |
| [Clothing, Shoes & Jewelry](https://parseshelf.com/best-sellers/fashion/sales-estimator/) | 12,700+ | 15,060+ | 3,500+ | $14.99 | [FBA Calc](https://parseshelf.com/best-sellers/fashion/fba-calculator/) |
| [Arts, Crafts & Sewing](https://parseshelf.com/best-sellers/arts-crafts/sales-estimator/) | 10,800+ | 13,913+ | 2,950+ | $9.99 | [FBA Calc](https://parseshelf.com/best-sellers/arts-crafts/fba-calculator/) |
| [Automotive](https://parseshelf.com/best-sellers/automotive/sales-estimator/) | 9,400+ | 13,666+ | 2,600+ | $15.99 | [FBA Calc](https://parseshelf.com/best-sellers/automotive/fba-calculator/) |

## Top 20 Amazon Products ChatGPT Looked Up Most (Last 7 Days)

Because Amazon's `robots.txt` blocks ChatGPT's live browsing agent, ChatGPT reads public Best Sellers trackers like ParseShelf for current prices, ranks, and specs.

| # | ASIN | ChatGPT Lookups (7d) | Category Rank | Price | Product |
|---:|---|---:|---|---:|---|
| 1 | `B0BHTXDTJ1` | **175** | #1 Arts, Crafts & Sewing | $27.95 | [Lamare Vision Board Book -1000+ Images, Vision Board Supplies for](https://parseshelf.com/best-sellers/asin/B0BHTXDTJ1/) |
| 2 | `B01LYNW421` | **159** | #14 Bedding | $59.99 | [Beckham Hotel Collection Bed Pillows Queen Size Set of 2 | Down A](https://parseshelf.com/best-sellers/asin/B01LYNW421/) |
| 3 | `B00BAGTNAQ` | **138** | #76 Cats | $24.69 | [ChomChom Roller Pet Hair Remover – Original Size Reusable Lint Ro](https://parseshelf.com/best-sellers/asin/B00BAGTNAQ/) |
| 4 | `B0D56CNCW1` | **137** | #33 Binoculars & Scopes | $499.00 | [TOPDON TS004 Thermal Imaging Monocular, 13mm 50Hz Night Vision | ](https://parseshelf.com/best-sellers/asin/B0D56CNCW1/) |
| 5 | `B0GPZQZZ28` | **129** | #6 Potty Training | $16.99 | [Frida Drop Down Potty Training Seat for Toddlers & Kids, Easy to ](https://parseshelf.com/best-sellers/asin/B0GPZQZZ28/) |
| 6 | `B0FT21HKZ6` | **127** | #2 Monitors | $69.97 | [Sceptre New 22-Inch Gaming Monitor, FHD 1080p, Up to 144Hz, HDMI,](https://parseshelf.com/best-sellers/asin/B0FT21HKZ6/) |
| 7 | `B08FVHS5R1` | **125** | #6 Dairy, Eggs & Plant-Based Alternatives | $17.99 | [Horizon Organic Shelf Stable Whole Milk Boxes, 18ct​ | 8g Protein](https://parseshelf.com/best-sellers/asin/B08FVHS5R1/) |
| 8 | `B0GCM26PJW` | **121** | #22 Salon & Spa Equipment | $65.54 | [Massage Headrest for Bed, Massage Face Cradle at Home Adjustable ](https://parseshelf.com/best-sellers/asin/B0GCM26PJW/) |
| 9 | `B0GJZDCH9J` | **101** | #15 Arts, Crafts & Sewing | $8.99 | [Callist Korean Sticker Book, Food and Daily Life Theme - 1300+ Cu](https://parseshelf.com/best-sellers/asin/B0GJZDCH9J/) |
| 10 | `B0FQJH54TR` | **99** | #8 DJ, Electronic Music & Karaoke | $59.00 | [DJI Mic Mini (2 TX + 1 Mobile RX), Ultralight, Active Noise Cance](https://parseshelf.com/best-sellers/asin/B0FQJH54TR/) |
| 11 | `B0CFQFMC4F` | **96** | #33 Kitchen & Dining | $43.99 | [REALINN Under Sink Organizer, L-Shaped 2 Tier Pull Out Cabinet Or](https://parseshelf.com/best-sellers/asin/B0CFQFMC4F/) |
| 12 | `B0764HS4SL` | **94** | #13 Kitchen Utensils & Gadgets | $29.99 | [Fullstar Pro Original Vegetable Chopper & Spiralizer, All-in-1 Ki](https://parseshelf.com/best-sellers/asin/B0764HS4SL/) |
| 13 | `B00EINBSEW` | **93** | #45 Bedding | $89.00 | [Coop Home Goods Original Adjustable Pillow, Queen Size Bed Pillow](https://parseshelf.com/best-sellers/asin/B00EINBSEW/) |
| 14 | `B08KXKVT4K` | **93** | #41 Home & Kitchen | $18.99 | [Vtopmart 25 Pack Clear Plastic Drawer Organizers with Non-slip Si](https://parseshelf.com/best-sellers/asin/B08KXKVT4K/) |
| 15 | `B0GLR8B1SP` | **92** | #6 Office Supplies | $14.99 | [Blue Sky 2027 Weekly & Monthly Planner Calendar, 8.5"x11", Enterp](https://parseshelf.com/best-sellers/asin/B0GLR8B1SP/) |
| 16 | `B015TKUPIC` | **90** | #8 Automotive | $98.00 | [NOCO Boost GB40 12V 1000A UltraSafe Portable Lithium Jump Starter](https://parseshelf.com/best-sellers/asin/B015TKUPIC/) |
| 17 | `B0113UZJE2` | **89** | #2 Kitchen Utensils & Gadgets | $9.99 | [Etekcity Food Kitchen Scale, Digital Grams and Ounces, 11lb | Tar](https://parseshelf.com/best-sellers/asin/B0113UZJE2/) |
| 18 | `B0D49BN9GS` | **86** | #34 Exercise & Fitness | $32.00 | [CRZ YOGA Secretsculpt Leggings 25" | Butterlift, Buttery Soft, Mo](https://parseshelf.com/best-sellers/asin/B0D49BN9GS/) |
| 19 | `B0B2RM68G2` | **84** | #5 Skin Care | $19.00 | [BIODANCE Bio-Collagen Real Deep Mask for Hydrating & Plumping (4e](https://parseshelf.com/best-sellers/asin/B0B2RM68G2/) |
| 20 | `B077Z1R28P` | **78** | #16 Toys & Games | $9.97 | [Taco Cat Goat Cheese Pizza Card Game, Age 7+, 2-8 Players | Great](https://parseshelf.com/best-sellers/asin/B077Z1R28P/) |

## Top 15 Brands by Live ChatGPT Lookups & Top-100 Presence

| Brand | Ranked Top-100 ASINs | Best Rank | ChatGPT Lookups (7d) |
|---|---:|---:|---:|
| [Apple](https://parseshelf.com/best-sellers/brand/apple/) | 100 | #1 | **453** |
| [Medicube](https://parseshelf.com/best-sellers/brand/medicube/) | 12 | #1 | **375** |
| [Anker](https://parseshelf.com/best-sellers/brand/anker/) | 33 | #1 | **283** |
| [LEGO](https://parseshelf.com/best-sellers/brand/lego/) | 80 | #2 | **242** |
| [AstroAI](https://parseshelf.com/best-sellers/brand/astroai/) | 9 | #1 | **214** |
| [Scotch](https://parseshelf.com/best-sellers/brand/scotch/) | 22 | #1 | **212** |
| [Frida](https://parseshelf.com/best-sellers/brand/frida/) | 16 | #6 | **202** |
| [Vtopmart](https://parseshelf.com/best-sellers/brand/vtopmart/) | 7 | #3 | **196** |
| [KitchenAid](https://parseshelf.com/best-sellers/brand/kitchenaid/) | 12 | #5 | **195** |
| [Lamare](https://parseshelf.com/best-sellers/brand/lamare/) | 2 | #1 | **188** |
| [Owala](https://parseshelf.com/best-sellers/brand/owala/) | 15 | #1 | **166** |
| [Levoit](https://parseshelf.com/best-sellers/brand/levoit/) | 15 | #1 | **162** |
| [Horizon](https://parseshelf.com/best-sellers/brand/horizon/) | 6 | #5 | **160** |
| [Beckham](https://parseshelf.com/best-sellers/brand/beckham/) | 1 | #14 | **159** |
| [Veken](https://parseshelf.com/best-sellers/brand/veken/) | 10 | #14 | **156** |

*Notes: Best Sellers ranks are observed public list positions on Amazon.com. Sales estimates are calibrated on observed public Amazon past-month unit floor badges (`bs_bought`). ChatGPT lookup counts reflect verified `ChatGPT-User` page fetches to ParseShelf, not recommendations or sales. ParseShelf is not affiliated with Amazon or OpenAI.*
