# Amazon US Best Sellers, Sales Benchmarks & ChatGPT Shopping Demand Daily Dataset (2026)

Updated automatically every day from [ParseShelf](https://parseshelf.com/best-sellers/) (**Latest snapshot: `2026-12-18`**).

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
| [Health & Household](https://parseshelf.com/best-sellers/hpc/sales-estimator/) | 95,050+ | 68,967+ | 26,150+ | $13.97 | [FBA Calc](https://parseshelf.com/best-sellers/hpc/fba-calculator/) |
| [Beauty & Personal Care](https://parseshelf.com/best-sellers/beauty/sales-estimator/) | 63,950+ | 53,980+ | 17,600+ | $12.99 | [FBA Calc](https://parseshelf.com/best-sellers/beauty/fba-calculator/) |
| [Home & Kitchen](https://parseshelf.com/best-sellers/home-garden/sales-estimator/) | 39,900+ | 39,737+ | 11,000+ | $23.98 | [FBA Calc](https://parseshelf.com/best-sellers/home-garden/fba-calculator/) |
| [Grocery & Gourmet Food](https://parseshelf.com/best-sellers/grocery/sales-estimator/) | 35,350+ | 37,302+ | 9,750+ | $219.99 | [FBA Calc](https://parseshelf.com/best-sellers/grocery/fba-calculator/) |
| [Office Products](https://parseshelf.com/best-sellers/office-products/sales-estimator/) | 28,000+ | 36,238+ | 7,700+ | $19.99 | [FBA Calc](https://parseshelf.com/best-sellers/office-products/fba-calculator/) |
| [Toys & Games](https://parseshelf.com/best-sellers/toys-and-games/sales-estimator/) | 32,300+ | 32,772+ | 8,900+ | $21.99 | [FBA Calc](https://parseshelf.com/best-sellers/toys-and-games/fba-calculator/) |
| [Sports & Outdoors](https://parseshelf.com/best-sellers/sporting-goods/sales-estimator/) | 19,000+ | 28,157+ | 5,250+ | $19.99 | [FBA Calc](https://parseshelf.com/best-sellers/sporting-goods/fba-calculator/) |
| [Pet Supplies](https://parseshelf.com/best-sellers/pet-supplies/sales-estimator/) | 18,900+ | 23,114+ | 5,200+ | $12.99 | [FBA Calc](https://parseshelf.com/best-sellers/pet-supplies/fba-calculator/) |
| [Baby](https://parseshelf.com/best-sellers/baby-products/sales-estimator/) | 19,050+ | 21,856+ | 5,250+ | $19.99 | [FBA Calc](https://parseshelf.com/best-sellers/baby-products/fba-calculator/) |
| [Kitchen & Dining](https://parseshelf.com/best-sellers/kitchen/sales-estimator/) | 15,400+ | 18,532+ | 4,250+ | $20.99 | [FBA Calc](https://parseshelf.com/best-sellers/kitchen/fba-calculator/) |
| [Tools & Home Improvement](https://parseshelf.com/best-sellers/hi/sales-estimator/) | 21,050+ | 17,656+ | 5,800+ | $16.97 | [FBA Calc](https://parseshelf.com/best-sellers/hi/fba-calculator/) |
| [Arts, Crafts & Sewing](https://parseshelf.com/best-sellers/arts-crafts/sales-estimator/) | 10,750+ | 17,274+ | 2,950+ | $11.90 | [FBA Calc](https://parseshelf.com/best-sellers/arts-crafts/fba-calculator/) |
| [Clothing, Shoes & Jewelry](https://parseshelf.com/best-sellers/fashion/sales-estimator/) | 12,200+ | 15,381+ | 3,350+ | $14.99 | [FBA Calc](https://parseshelf.com/best-sellers/fashion/fba-calculator/) |
| [Patio, Lawn & Garden](https://parseshelf.com/best-sellers/lawn-garden/sales-estimator/) | 12,600+ | 14,579+ | 3,450+ | $26.99 | [FBA Calc](https://parseshelf.com/best-sellers/lawn-garden/fba-calculator/) |
| [Automotive](https://parseshelf.com/best-sellers/automotive/sales-estimator/) | 9,450+ | 13,373+ | 2,600+ | $17.99 | [FBA Calc](https://parseshelf.com/best-sellers/automotive/fba-calculator/) |

## Top 20 Amazon Products ChatGPT Looked Up Most (Last 7 Days)

Because Amazon's `robots.txt` blocks ChatGPT's live browsing agent, ChatGPT reads public Best Sellers trackers like ParseShelf for current prices, ranks, and specs.

| # | ASIN | ChatGPT Lookups (7d) | Category Rank | Price | Product |
|---:|---|---:|---|---:|---|
| 1 | `B0HKX1PZKB` | **158** | #73 Furniture | — | [YORWEN 14 In Queen Bed Frame, Metal Platform Bed 15-Minute Solo S](https://parseshelf.com/best-sellers/asin/B0HKX1PZKB/) |
| 2 | `B0GPZQZZ28` | **155** | #6 Potty Training | $16.99 | [Frida Drop Down Potty Training Seat for Toddlers & Kids, Easy to ](https://parseshelf.com/best-sellers/asin/B0GPZQZZ28/) |
| 3 | `B08J8G3K3N` | **151** | #4 Bikes, Skates & Ride-Ons | — | [Step2 Up & Down Rapid Ride & Hide Roller Coaster Toy for Kids, 9 ](https://parseshelf.com/best-sellers/asin/B08J8G3K3N/) |
| 4 | `B077PZLX6M` | **150** | #28 Industrial & Scientific | $9.99 | [DIYMAG Magnetic Hooks 20pcs 30lbs+ Cruise Essentials 2027 Magnet ](https://parseshelf.com/best-sellers/asin/B077PZLX6M/) |
| 5 | `B0GV621HD7` | **136** | #72 Computers & Accessories | — | [Amazon Kindle Paperwhite Signature Edition 32GB (newest model), T](https://parseshelf.com/best-sellers/asin/B0GV621HD7/) |
| 6 | `B0F5W7BQ2G` | **122** | #17 Electronics for Kids | $299.99 | [Nex Playground - The Active Play System for Kids & Families + 12-](https://parseshelf.com/best-sellers/asin/B0F5W7BQ2G/) |
| 7 | `B07PBFNYXV` | **100** | #37 Dairy, Eggs & Plant-Based Alternatives | — | [Califia Farms - Oat Barista Blend Oat Milk, 32 Oz (Pack of 6), Sh](https://parseshelf.com/best-sellers/asin/B07PBFNYXV/) |
| 8 | `B0DW8BK5RD` | **67** | #59 Freezers | — | [3.5 Cu.Ft Chest Freezer with 7 Temperature Settings, Black | F.W.](https://parseshelf.com/best-sellers/asin/B0DW8BK5RD/) |
| 9 | `B0HQ4L14HX` | **50** | #23 Irons & Steamers | $129.99 | [Lomexi Steamer for Clothes, 15s Fast Heat Up Travel Handheld Garm](https://parseshelf.com/best-sellers/asin/B0HQ4L14HX/) |
| 10 | `B0764HS4SL` | **43** | #3 Kitchen Utensils & Gadgets | $24.99 | [Fullstar Pro Original Vegetable Chopper & Spiralizer, All-in-1 Ki](https://parseshelf.com/best-sellers/asin/B0764HS4SL/) |
| 11 | `B0C15QKM3X` | **43** | #39 Dogs | $19.99 | [WOOF Pupsicle Interactive Dog Ball Toy for Dogs 25-75 lbs - Green](https://parseshelf.com/best-sellers/asin/B0C15QKM3X/) |
| 12 | `B0CTJGJL2T` | **41** | #1 Home Décor | — | [GODONLIF Candle Warmer Lamp with Timer, Birthday Gifts for Women ](https://parseshelf.com/best-sellers/asin/B0CTJGJL2T/) |
| 13 | `B0CFPJYX7P` | **40** | #6 Computers & Accessories | — | [Amazon Kindle Paperwhite 16GB (2024 model) – 7" glare-free displa](https://parseshelf.com/best-sellers/asin/B0CFPJYX7P/) |
| 14 | `B0H4TPXYYY` | **40** | #28 Memorabilia Display & Storage | $20.99 | [VLENAEG Portable 4 Pocket Trading Card Binder, Holds 440 Cards, 5](https://parseshelf.com/best-sellers/asin/B0H4TPXYYY/) |
| 15 | `B0FXJ8VZ39` | **39** | #3 Computers & Accessories | $119.99 | [Amazon Kindle 16GB (newest model), Now thinner, lighter, and fast](https://parseshelf.com/best-sellers/asin/B0FXJ8VZ39/) |
| 16 | `B09BDGQYW5` | **38** | #6 Kitchen & Dining | $29.99 | [Crock-Pot Electric Lunch Box, Portable Food Warmer, Blush Pink, 2](https://parseshelf.com/best-sellers/asin/B09BDGQYW5/) |
| 17 | `B0CPN4YBQ6` | **36** | #12 Action & Toy Figures | — | [Fisher-Price Little People Caring for Animals Farm Playset | Todd](https://parseshelf.com/best-sellers/asin/B0CPN4YBQ6/) |
| 18 | `B0FQFB8FMG` | **36** | #1 Headphones | — | [Apple AirPods Pro 3 Wireless Earbuds with Active Noise Cancellati](https://parseshelf.com/best-sellers/asin/B0FQFB8FMG/) |
| 19 | `B0HTFJ4PBZ` | **36** | #14 Organization & Storage | $18.88 | [Sheep-Shaped Yarn Holder,Yarn Dispenser for Knitting and Crochet ](https://parseshelf.com/best-sellers/asin/B0HTFJ4PBZ/) |
| 20 | `B00BAGTNAQ` | **35** | #87 Cats | — | [ChomChom Roller Pet Hair Remover – Original Size Reusable Lint Ro](https://parseshelf.com/best-sellers/asin/B00BAGTNAQ/) |

## Top 15 Brands by Live ChatGPT Lookups & Top-100 Presence

| Brand | Ranked Top-100 ASINs | Best Rank | ChatGPT Lookups (7d) |
|---|---:|---:|---:|
| [Apple](https://parseshelf.com/best-sellers/brand/apple/) | 100 | #1 | **160** |
| [Frida](https://parseshelf.com/best-sellers/brand/frida/) | 11 | #6 | **158** |
| [YORWEN](https://parseshelf.com/best-sellers/brand/yorwen/) | 1 | #73 | **158** |
| [Medicube](https://parseshelf.com/best-sellers/brand/medicube/) | 13 | #2 | **156** |
| [Step2](https://parseshelf.com/best-sellers/brand/step2/) | 4 | #4 | **151** |
| [DIYMAG](https://parseshelf.com/best-sellers/brand/diymag/) | 2 | #28 | **150** |
| [Kitsch](https://parseshelf.com/best-sellers/brand/kitsch/) | 35 | #1 | **139** |
| [Nex Playground](https://parseshelf.com/best-sellers/brand/nex-playground/) | 1 | #17 | **122** |
| [Califia](https://parseshelf.com/best-sellers/brand/califia/) | 1 | #37 | **100** |
| [Bedsure](https://parseshelf.com/best-sellers/brand/bedsure/) | 17 | #4 | **96** |
| [KitchenAid](https://parseshelf.com/best-sellers/brand/kitchenaid/) | 17 | #2 | **67** |
| [Melissa & Doug](https://parseshelf.com/best-sellers/brand/melissa-doug/) | 27 | #6 | **64** |
| [Owala](https://parseshelf.com/best-sellers/brand/owala/) | 19 | #1 | **63** |
| [Candle](https://parseshelf.com/best-sellers/brand/candle/) | 5 | #5 | **60** |
| [Scotch](https://parseshelf.com/best-sellers/brand/scotch/) | 28 | #1 | **59** |

*Notes: Best Sellers ranks are observed public list positions on Amazon.com. Sales estimates are calibrated on observed public Amazon past-month unit floor badges (`bs_bought`). ChatGPT lookup counts reflect verified `ChatGPT-User` page fetches to ParseShelf, not recommendations or sales. ParseShelf is not affiliated with Amazon or OpenAI.*
