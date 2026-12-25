# Amazon US Best Sellers, Sales Benchmarks & ChatGPT Shopping Demand Daily Dataset (2026)

Updated automatically every day from [ParseShelf](https://parseshelf.com/best-sellers/) (**Latest snapshot: `2026-12-25`**).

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
| [Health & Household](https://parseshelf.com/best-sellers/hpc/sales-estimator/) | 97,200+ | 71,386+ | 26,750+ | $14.99 | [FBA Calc](https://parseshelf.com/best-sellers/hpc/fba-calculator/) |
| [Beauty & Personal Care](https://parseshelf.com/best-sellers/beauty/sales-estimator/) | 61,600+ | 53,657+ | 16,950+ | $14.90 | [FBA Calc](https://parseshelf.com/best-sellers/beauty/fba-calculator/) |
| [Home & Kitchen](https://parseshelf.com/best-sellers/home-garden/sales-estimator/) | 43,100+ | 39,537+ | 11,900+ | $21.99 | [FBA Calc](https://parseshelf.com/best-sellers/home-garden/fba-calculator/) |
| [Grocery & Gourmet Food](https://parseshelf.com/best-sellers/grocery/sales-estimator/) | 36,300+ | 39,244+ | 10,000+ | $7.49 | [FBA Calc](https://parseshelf.com/best-sellers/grocery/fba-calculator/) |
| [Office Products](https://parseshelf.com/best-sellers/office-products/sales-estimator/) | 29,150+ | 35,500+ | 8,050+ | $16.99 | [FBA Calc](https://parseshelf.com/best-sellers/office-products/fba-calculator/) |
| [Toys & Games](https://parseshelf.com/best-sellers/toys-and-games/sales-estimator/) | 31,100+ | 29,414+ | 8,550+ | $20.99 | [FBA Calc](https://parseshelf.com/best-sellers/toys-and-games/fba-calculator/) |
| [Pet Supplies](https://parseshelf.com/best-sellers/pet-supplies/sales-estimator/) | 18,750+ | 23,532+ | 5,150+ | $14.98 | [FBA Calc](https://parseshelf.com/best-sellers/pet-supplies/fba-calculator/) |
| [Sports & Outdoors](https://parseshelf.com/best-sellers/sporting-goods/sales-estimator/) | 20,800+ | 20,961+ | 5,750+ | $18.99 | [FBA Calc](https://parseshelf.com/best-sellers/sporting-goods/fba-calculator/) |
| [Kitchen & Dining](https://parseshelf.com/best-sellers/kitchen/sales-estimator/) | 17,600+ | 20,827+ | 4,800+ | $19.99 | [FBA Calc](https://parseshelf.com/best-sellers/kitchen/fba-calculator/) |
| [Baby](https://parseshelf.com/best-sellers/baby-products/sales-estimator/) | 18,450+ | 20,740+ | 5,100+ | $19.99 | [FBA Calc](https://parseshelf.com/best-sellers/baby-products/fba-calculator/) |
| [Tools & Home Improvement](https://parseshelf.com/best-sellers/hi/sales-estimator/) | 21,550+ | 17,482+ | 5,950+ | $16.95 | [FBA Calc](https://parseshelf.com/best-sellers/hi/fba-calculator/) |
| [Arts, Crafts & Sewing](https://parseshelf.com/best-sellers/arts-crafts/sales-estimator/) | 11,700+ | 16,034+ | 3,200+ | $11.00 | [FBA Calc](https://parseshelf.com/best-sellers/arts-crafts/fba-calculator/) |
| [Clothing, Shoes & Jewelry](https://parseshelf.com/best-sellers/fashion/sales-estimator/) | 13,300+ | 15,246+ | 3,650+ | $14.99 | [FBA Calc](https://parseshelf.com/best-sellers/fashion/fba-calculator/) |
| [Patio, Lawn & Garden](https://parseshelf.com/best-sellers/lawn-garden/sales-estimator/) | 12,600+ | 14,990+ | 3,450+ | $26.96 | [FBA Calc](https://parseshelf.com/best-sellers/lawn-garden/fba-calculator/) |
| [Automotive](https://parseshelf.com/best-sellers/automotive/sales-estimator/) | 9,650+ | 14,189+ | 2,650+ | $16.94 | [FBA Calc](https://parseshelf.com/best-sellers/automotive/fba-calculator/) |

## Top 20 Amazon Products ChatGPT Looked Up Most (Last 7 Days)

Because Amazon's `robots.txt` blocks ChatGPT's live browsing agent, ChatGPT reads public Best Sellers trackers like ParseShelf for current prices, ranks, and specs.

| # | ASIN | ChatGPT Lookups (7d) | Category Rank | Price | Product |
|---:|---|---:|---|---:|---|
| 1 | `B0HKX1PZKB` | **165** | #88 Furniture | — | [YORWEN 14 In Queen Bed Frame, Metal Platform Bed 15-Minute Solo S](https://parseshelf.com/best-sellers/asin/B0HKX1PZKB/) |
| 2 | `B0FH6YL3XC` | **158** | #5 Kitchen Utensils & Gadgets | $24.99 | [Astercook Bamboo Cutting Boards for Kitchen | Reversible boards w](https://parseshelf.com/best-sellers/asin/B0FH6YL3XC/) |
| 3 | `B0F5W7BQ2G` | **154** | #13 Electronics for Kids | $349.99 | [Nex Playground - The Active Play System for Kids & Families + 12-](https://parseshelf.com/best-sellers/asin/B0F5W7BQ2G/) |
| 4 | `B0FXJ8VZ39` | **129** | #3 Computers & Accessories | $119.99 | [Amazon Kindle 16GB (newest model), Now thinner, lighter, and fast](https://parseshelf.com/best-sellers/asin/B0FXJ8VZ39/) |
| 5 | `B01HRCU3SW` | **119** | #13 Tools & Home Improvement | $17.99 | [RAK Magnetic Wristband for Tools, 10 Powerful Magnets, Holds Scre](https://parseshelf.com/best-sellers/asin/B01HRCU3SW/) |
| 6 | `B0DZFGTCLR` | **113** | #6 Home Décor | $18.99 | [Innqoo Candle Warmer Lamp with Timer Home Decor Birthday Gifts fo](https://parseshelf.com/best-sellers/asin/B0DZFGTCLR/) |
| 7 | `B0D22TGD88` | **108** | #96 Kitchen & Dining | $35.99 | [TRAVELISIMO Electric Lunch Box for Adults 100W Heated Lunch Box F](https://parseshelf.com/best-sellers/asin/B0D22TGD88/) |
| 8 | `B0HQ4L14HX` | **107** | #56 Irons & Steamers | $67.98 | [Lomexi Steamer for Clothes, 15s Fast Heat Up Travel Handheld Garm](https://parseshelf.com/best-sellers/asin/B0HQ4L14HX/) |
| 9 | `B0764HS4SL` | **100** | #2 Kitchen Utensils & Gadgets | $29.99 | [Fullstar Pro Original Vegetable Chopper & Spiralizer, All-in-1 Ki](https://parseshelf.com/best-sellers/asin/B0764HS4SL/) |
| 10 | `B07Z5LGZJM` | **99** | #62 Bedding | $29.99 | [Waitu Wearable Blanket Sweatshirt Gifts for Women and Men, Warm a](https://parseshelf.com/best-sellers/asin/B07Z5LGZJM/) |
| 11 | `B0GPZQZZ28` | **99** | #6 Potty Training | $16.99 | [Frida Drop Down Potty Training Seat for Toddlers & Kids, Easy to ](https://parseshelf.com/best-sellers/asin/B0GPZQZZ28/) |
| 12 | `B07K6YKZBK` | **97** | #6 Exterior Accessories | $24.99 | [EcoNour Windshield Cover for Ice and Snow, Car Front Window Snow ](https://parseshelf.com/best-sellers/asin/B07K6YKZBK/) |
| 13 | `B01ECMRFTA` | **96** | #22 Interior Accessories | $33.99 | [Car Trunk Organizer for SUV & Truck Cargo Storage, Large, Black |](https://parseshelf.com/best-sellers/asin/B01ECMRFTA/) |
| 14 | `B096S3QHWL` | **94** | #45 Cats | $19.54 | [Mora Pets Self Warming Cat Bed Self Heating Cat Dog Mat Pet Pad E](https://parseshelf.com/best-sellers/asin/B096S3QHWL/) |
| 15 | `B0HTQDF4XP` | **94** | #78 Dogs | $17.09 | [PFOXAD Interactive Dog Toy Ball, Automatic Moving Dog Toys with R](https://parseshelf.com/best-sellers/asin/B0HTQDF4XP/) |
| 16 | `B0BLXZ4YBJ` | **90** | #6 Hair Care | $9.99 | [YANIBEST Adjustable Soft Satin Bonnet Sleeping Reduce Frizz, Doub](https://parseshelf.com/best-sellers/asin/B0BLXZ4YBJ/) |
| 17 | `B0FKLYKC9N` | **89** | #35 Sports & Outdoors | $26.99 | [DeeKom Rechargeable Hand Warmers 2 Pack,15H*2 Long Safe Heat | 60](https://parseshelf.com/best-sellers/asin/B0FKLYKC9N/) |
| 18 | `B0GCM26PJW` | **87** | #32 Salon & Spa Equipment | $65.54 | [Massage Headrest for Bed, Massage Face Cradle at Home Adjustable ](https://parseshelf.com/best-sellers/asin/B0GCM26PJW/) |
| 19 | `B00BAGTNAQ` | **85** | #85 Cats | $24.99 | [ChomChom Roller Pet Hair Remover – Original Size Reusable Lint Ro](https://parseshelf.com/best-sellers/asin/B00BAGTNAQ/) |
| 20 | `B0D2W5VW9V` | **84** | #39 Baby Care | $6.99 | [3 Pack Ring Teether Silicone Baby Teether Toys, Teething Toys Rin](https://parseshelf.com/best-sellers/asin/B0D2W5VW9V/) |

## Top 15 Brands by Live ChatGPT Lookups & Top-100 Presence

| Brand | Ranked Top-100 ASINs | Best Rank | ChatGPT Lookups (7d) |
|---|---:|---:|---:|
| [Medicube](https://parseshelf.com/best-sellers/brand/medicube/) | 13 | #2 | **226** |
| [Apple](https://parseshelf.com/best-sellers/brand/apple/) | 99 | #1 | **225** |
| [Astercook](https://parseshelf.com/best-sellers/brand/astercook/) | 9 | #2 | **183** |
| [LEGO](https://parseshelf.com/best-sellers/brand/lego/) | 70 | #3 | **171** |
| [Frida](https://parseshelf.com/best-sellers/brand/frida/) | 17 | #6 | **164** |
| [Scotch](https://parseshelf.com/best-sellers/brand/scotch/) | 27 | #1 | **161** |
| [Nex Playground](https://parseshelf.com/best-sellers/brand/nex-playground/) | 1 | #13 | **154** |
| [Anker](https://parseshelf.com/best-sellers/brand/anker/) | 34 | #1 | **134** |
| [Melissa & Doug](https://parseshelf.com/best-sellers/brand/melissa-doug/) | 28 | #3 | **123** |
| [Veken](https://parseshelf.com/best-sellers/brand/veken/) | 10 | #12 | **121** |
| [RAK](https://parseshelf.com/best-sellers/brand/rak/) | 1 | #13 | **119** |
| [Innqoo](https://parseshelf.com/best-sellers/brand/innqoo/) | 1 | #6 | **113** |
| [Bedsure](https://parseshelf.com/best-sellers/brand/bedsure/) | 18 | #3 | **109** |
| [EcoNour](https://parseshelf.com/best-sellers/brand/econour/) | 5 | #2 | **101** |
| [Fullstar](https://parseshelf.com/best-sellers/brand/fullstar/) | 1 | #2 | **100** |

*Notes: Best Sellers ranks are observed public list positions on Amazon.com. Sales estimates are calibrated on observed public Amazon past-month unit floor badges (`bs_bought`). ChatGPT lookup counts reflect verified `ChatGPT-User` page fetches to ParseShelf, not recommendations or sales. ParseShelf is not affiliated with Amazon or OpenAI.*
