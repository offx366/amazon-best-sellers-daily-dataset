# Amazon US Best Sellers, Sales Benchmarks & ChatGPT Shopping Demand Daily Dataset (2026)

Updated automatically every day from [ParseShelf](https://parseshelf.com/best-sellers/) (**Latest snapshot: `2026-12-27`**).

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
| [Health & Household](https://parseshelf.com/best-sellers/hpc/sales-estimator/) | 96,350+ | 71,000+ | 26,550+ | $14.99 | [FBA Calc](https://parseshelf.com/best-sellers/hpc/fba-calculator/) |
| [Beauty & Personal Care](https://parseshelf.com/best-sellers/beauty/sales-estimator/) | 61,450+ | 53,847+ | 16,900+ | $14.11 | [FBA Calc](https://parseshelf.com/best-sellers/beauty/fba-calculator/) |
| [Grocery & Gourmet Food](https://parseshelf.com/best-sellers/grocery/sales-estimator/) | 35,750+ | 38,576+ | 9,850+ | $8.35 | [FBA Calc](https://parseshelf.com/best-sellers/grocery/fba-calculator/) |
| [Home & Kitchen](https://parseshelf.com/best-sellers/home-garden/sales-estimator/) | 42,000+ | 37,691+ | 11,550+ | $22.91 | [FBA Calc](https://parseshelf.com/best-sellers/home-garden/fba-calculator/) |
| [Office Products](https://parseshelf.com/best-sellers/office-products/sales-estimator/) | 28,050+ | 36,051+ | 7,700+ | $16.98 | [FBA Calc](https://parseshelf.com/best-sellers/office-products/fba-calculator/) |
| [Toys & Games](https://parseshelf.com/best-sellers/toys-and-games/sales-estimator/) | 31,200+ | 32,138+ | 8,600+ | $19.99 | [FBA Calc](https://parseshelf.com/best-sellers/toys-and-games/fba-calculator/) |
| [Pet Supplies](https://parseshelf.com/best-sellers/pet-supplies/sales-estimator/) | 18,600+ | 23,810+ | 5,100+ | $15.99 | [FBA Calc](https://parseshelf.com/best-sellers/pet-supplies/fba-calculator/) |
| [Baby](https://parseshelf.com/best-sellers/baby-products/sales-estimator/) | 18,300+ | 21,758+ | 5,050+ | $19.99 | [FBA Calc](https://parseshelf.com/best-sellers/baby-products/fba-calculator/) |
| [Sports & Outdoors](https://parseshelf.com/best-sellers/sporting-goods/sales-estimator/) | 18,950+ | 21,168+ | 5,200+ | $19.69 | [FBA Calc](https://parseshelf.com/best-sellers/sporting-goods/fba-calculator/) |
| [Kitchen & Dining](https://parseshelf.com/best-sellers/kitchen/sales-estimator/) | 16,800+ | 20,954+ | 4,600+ | $19.99 | [FBA Calc](https://parseshelf.com/best-sellers/kitchen/fba-calculator/) |
| [Tools & Home Improvement](https://parseshelf.com/best-sellers/hi/sales-estimator/) | 21,700+ | 17,634+ | 6,000+ | $15.99 | [FBA Calc](https://parseshelf.com/best-sellers/hi/fba-calculator/) |
| [Patio, Lawn & Garden](https://parseshelf.com/best-sellers/lawn-garden/sales-estimator/) | 12,550+ | 15,799+ | 3,450+ | $24.99 | [FBA Calc](https://parseshelf.com/best-sellers/lawn-garden/fba-calculator/) |
| [Clothing, Shoes & Jewelry](https://parseshelf.com/best-sellers/fashion/sales-estimator/) | 12,500+ | 15,262+ | 3,450+ | $15.99 | [FBA Calc](https://parseshelf.com/best-sellers/fashion/fba-calculator/) |
| [Arts, Crafts & Sewing](https://parseshelf.com/best-sellers/arts-crafts/sales-estimator/) | 11,700+ | 15,233+ | 3,200+ | $9.99 | [FBA Calc](https://parseshelf.com/best-sellers/arts-crafts/fba-calculator/) |
| [Automotive](https://parseshelf.com/best-sellers/automotive/sales-estimator/) | 9,800+ | 13,542+ | 2,700+ | $16.99 | [FBA Calc](https://parseshelf.com/best-sellers/automotive/fba-calculator/) |

## Top 20 Amazon Products ChatGPT Looked Up Most (Last 7 Days)

Because Amazon's `robots.txt` blocks ChatGPT's live browsing agent, ChatGPT reads public Best Sellers trackers like ParseShelf for current prices, ranks, and specs.

| # | ASIN | ChatGPT Lookups (7d) | Category Rank | Price | Product |
|---:|---|---:|---|---:|---|
| 1 | `B0HKX1PZKB` | **158** | #88 Furniture | — | [YORWEN 14 In Queen Bed Frame, Metal Platform Bed 15-Minute Solo S](https://parseshelf.com/best-sellers/asin/B0HKX1PZKB/) |
| 2 | `B0FXJ8VZ39` | **145** | #3 Computers & Accessories | $119.99 | [Amazon Kindle 16GB (newest model), Now thinner, lighter, and fast](https://parseshelf.com/best-sellers/asin/B0FXJ8VZ39/) |
| 3 | `B0764HS4SL` | **119** | #4 Kitchen Utensils & Gadgets | $29.99 | [Fullstar Pro Original Vegetable Chopper & Spiralizer, All-in-1 Ki](https://parseshelf.com/best-sellers/asin/B0764HS4SL/) |
| 4 | `B0H5J729H7` | **113** | #11 Salon & Spa Equipment | $119.99 | [Sparge Hot Towel Dispenser,Face Towel Warmer Home,Disposable Towe](https://parseshelf.com/best-sellers/asin/B0H5J729H7/) |
| 5 | `B0F5W7BQ2G` | **110** | #8 Electronics for Kids | $349.99 | [Nex Playground - The Active Play System for Kids & Families + 12-](https://parseshelf.com/best-sellers/asin/B0F5W7BQ2G/) |
| 6 | `B00BAGTNAQ` | **107** | #82 Cats | $24.99 | [ChomChom Roller Pet Hair Remover – Original Size Reusable Lint Ro](https://parseshelf.com/best-sellers/asin/B00BAGTNAQ/) |
| 7 | `B0FH6YL3XC` | **107** | #7 Kitchen Utensils & Gadgets | $24.99 | [Astercook Bamboo Cutting Boards for Kitchen | Reversible boards w](https://parseshelf.com/best-sellers/asin/B0FH6YL3XC/) |
| 8 | `B0GCM26PJW` | **96** | #25 Salon & Spa Equipment | $65.54 | [Massage Headrest for Bed, Massage Face Cradle at Home Adjustable ](https://parseshelf.com/best-sellers/asin/B0GCM26PJW/) |
| 9 | `B01HRCU3SW` | **92** | #33 Tools & Home Improvement | $17.99 | [RAK Magnetic Wristband for Tools, 10 Powerful Magnets, Holds Scre](https://parseshelf.com/best-sellers/asin/B01HRCU3SW/) |
| 10 | `B0DZFGTCLR` | **87** | #7 Home Décor | $18.99 | [Innqoo Candle Warmer Lamp with Timer Home Decor Birthday Gifts fo](https://parseshelf.com/best-sellers/asin/B0DZFGTCLR/) |
| 11 | `B0HDP3FRRJ` | **85** | #97 Lighting & Ceiling Fans | $139.99 | [One Fire 3D Galaxy Projector, 66 Scenes HD Star Projector Bluetoo](https://parseshelf.com/best-sellers/asin/B0HDP3FRRJ/) |
| 12 | `B0GPZQZZ28` | **83** | #7 Potty Training | $16.99 | [Frida Drop Down Potty Training Seat for Toddlers & Kids, Easy to ](https://parseshelf.com/best-sellers/asin/B0GPZQZZ28/) |
| 13 | `B0FT21HKZ6` | **77** | #1 Monitors | $72.97 | [Sceptre New 22-Inch Gaming Monitor, FHD 1080p, Up to 144Hz, HDMI,](https://parseshelf.com/best-sellers/asin/B0FT21HKZ6/) |
| 14 | `B0BHTXDTJ1` | **76** | #18 Arts, Crafts & Sewing | $22.95 | [Lamare Vision Board Book -1000+ Images, Vision Board Supplies for](https://parseshelf.com/best-sellers/asin/B0BHTXDTJ1/) |
| 15 | `B08FVHS5R1` | **72** | #4 Dairy, Eggs & Plant-Based Alternatives | $17.99 | [Horizon Organic Shelf Stable Whole Milk Boxes, 18ct​ | 8g Protein](https://parseshelf.com/best-sellers/asin/B08FVHS5R1/) |
| 16 | `B0113UZJE2` | **70** | #3 Kitchen Utensils & Gadgets | $9.99 | [Etekcity Food Kitchen Scale, Digital Grams and Ounces, 11lb | Tar](https://parseshelf.com/best-sellers/asin/B0113UZJE2/) |
| 17 | `B01ECMRFTA` | **70** | #25 Interior Accessories | $33.99 | [Car Trunk Organizer for SUV & Truck Cargo Storage, Large, Black |](https://parseshelf.com/best-sellers/asin/B01ECMRFTA/) |
| 18 | `B0BLXZ4YBJ` | **69** | #6 Hair Care | $9.99 | [YANIBEST Adjustable Soft Satin Bonnet Sleeping Reduce Frizz, Doub](https://parseshelf.com/best-sellers/asin/B0BLXZ4YBJ/) |
| 19 | `B0D22TGD88` | **69** | #96 Kitchen & Dining | $35.99 | [TRAVELISIMO Electric Lunch Box for Adults 100W Heated Lunch Box F](https://parseshelf.com/best-sellers/asin/B0D22TGD88/) |
| 20 | `B00MUEHPGQ` | **68** | #31 Kitchen Utensils & Gadgets | $27.99 | [PriorityChef Large 15oz Potato Ricer, Heavy Duty Stainless Steel ](https://parseshelf.com/best-sellers/asin/B00MUEHPGQ/) |

## Top 15 Brands by Live ChatGPT Lookups & Top-100 Presence

| Brand | Ranked Top-100 ASINs | Best Rank | ChatGPT Lookups (7d) |
|---|---:|---:|---:|
| [Apple](https://parseshelf.com/best-sellers/brand/apple/) | 98 | #1 | **275** |
| [Medicube](https://parseshelf.com/best-sellers/brand/medicube/) | 12 | #2 | **230** |
| [Scotch](https://parseshelf.com/best-sellers/brand/scotch/) | 27 | #1 | **215** |
| [LEGO](https://parseshelf.com/best-sellers/brand/lego/) | 77 | #2 | **186** |
| [Anker](https://parseshelf.com/best-sellers/brand/anker/) | 36 | #1 | **164** |
| [Frida](https://parseshelf.com/best-sellers/brand/frida/) | 16 | #7 | **152** |
| [KitchenAid](https://parseshelf.com/best-sellers/brand/kitchenaid/) | 18 | #1 | **139** |
| [Veken](https://parseshelf.com/best-sellers/brand/veken/) | 10 | #11 | **137** |
| [Astercook](https://parseshelf.com/best-sellers/brand/astercook/) | 9 | #3 | **124** |
| [Melissa & Doug](https://parseshelf.com/best-sellers/brand/melissa-doug/) | 26 | #4 | **122** |
| [Fullstar](https://parseshelf.com/best-sellers/brand/fullstar/) | 1 | #4 | **119** |
| [AstroAI](https://parseshelf.com/best-sellers/brand/astroai/) | 10 | #1 | **117** |
| [Levoit](https://parseshelf.com/best-sellers/brand/levoit/) | 15 | #1 | **114** |
| [Sparge](https://parseshelf.com/best-sellers/brand/sparge/) | 1 | #11 | **113** |
| [Nex Playground](https://parseshelf.com/best-sellers/brand/nex-playground/) | 2 | #8 | **110** |

*Notes: Best Sellers ranks are observed public list positions on Amazon.com. Sales estimates are calibrated on observed public Amazon past-month unit floor badges (`bs_bought`). ChatGPT lookup counts reflect verified `ChatGPT-User` page fetches to ParseShelf, not recommendations or sales. ParseShelf is not affiliated with Amazon or OpenAI.*
