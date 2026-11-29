# Amazon US Best Sellers, Sales Benchmarks & ChatGPT Shopping Demand Daily Dataset (2026)

Updated automatically every day from [ParseShelf](https://parseshelf.com/best-sellers/) (**Latest snapshot: `2026-11-29`**).

This repository publishes free daily CSV datasets of:
1. **`data/chatgpt-top-amazon-products-7d.csv`** — Top 50 Amazon US products most frequently fetched by OpenAI's live `ChatGPT-User` browsing agent over the last 7 days (verified against OpenAI's published IP ranges).
2. **`data/amazon-best-sellers-top5-sample.csv`** — Today's Top 5 Best Sellers across **200 Amazon.com categories** (1,000 rows), with observed USD prices, ratings, review counts, and 7-day ChatGPT lookup counts.
3. **`data/amazon-us-categories-200.csv`** — Complete directory of all **200 tracked Amazon US Best Sellers categories & numeric Browse Node IDs**, median prices, and calibrated Top-10 monthly sales floors ([live CSV endpoint](https://parseshelf.com/amazon-categories-list-csv/)).
4. **`data/amazon-department-sales-benchmarks.csv`** — Empirical 2026 Amazon BSR-to-Sales benchmarks across all **22 US departments** calibrated on real observed `"K+ bought in past month"` badges ([interactive Sales Estimator](https://parseshelf.com/best-sellers/sales-estimator/)).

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
| [Health & Household](https://parseshelf.com/best-sellers/hpc/sales-estimator/) | 97,750+ | 62,000+ | 26,950+ | $14.00 | [FBA Calc](https://parseshelf.com/best-sellers/hpc/fba-calculator/) |
| [Beauty & Personal Care](https://parseshelf.com/best-sellers/beauty/sales-estimator/) | 44,000+ | 38,678+ | 12,100+ | $13.99 | [FBA Calc](https://parseshelf.com/best-sellers/beauty/fba-calculator/) |
| [Grocery & Gourmet Food](https://parseshelf.com/best-sellers/grocery/sales-estimator/) | 39,850+ | 33,676+ | 11,000+ | $8.57 | [FBA Calc](https://parseshelf.com/best-sellers/grocery/fba-calculator/) |
| [Office Products](https://parseshelf.com/best-sellers/office-products/sales-estimator/) | 32,900+ | 29,443+ | 9,050+ | $17.03 | [FBA Calc](https://parseshelf.com/best-sellers/office-products/fba-calculator/) |
| [Home & Kitchen](https://parseshelf.com/best-sellers/home-garden/sales-estimator/) | 30,250+ | 26,551+ | 8,350+ | $21.99 | [FBA Calc](https://parseshelf.com/best-sellers/home-garden/fba-calculator/) |
| [Pet Supplies](https://parseshelf.com/best-sellers/pet-supplies/sales-estimator/) | 22,800+ | 20,218+ | 6,250+ | $14.44 | [FBA Calc](https://parseshelf.com/best-sellers/pet-supplies/fba-calculator/) |
| [Baby](https://parseshelf.com/best-sellers/baby-products/sales-estimator/) | 18,750+ | 17,131+ | 5,150+ | $19.95 | [FBA Calc](https://parseshelf.com/best-sellers/baby-products/fba-calculator/) |
| [Tools & Home Improvement](https://parseshelf.com/best-sellers/hi/sales-estimator/) | 18,600+ | 14,380+ | 5,100+ | $17.09 | [FBA Calc](https://parseshelf.com/best-sellers/hi/fba-calculator/) |
| [Patio, Lawn & Garden](https://parseshelf.com/best-sellers/lawn-garden/sales-estimator/) | 10,900+ | 12,730+ | 3,000+ | $25.49 | [FBA Calc](https://parseshelf.com/best-sellers/lawn-garden/fba-calculator/) |
| [Sports & Outdoors](https://parseshelf.com/best-sellers/sporting-goods/sales-estimator/) | 13,700+ | 12,629+ | 3,800+ | $18.99 | [FBA Calc](https://parseshelf.com/best-sellers/sporting-goods/fba-calculator/) |
| [Toys & Games](https://parseshelf.com/best-sellers/toys-and-games/sales-estimator/) | 14,750+ | 10,827+ | 4,050+ | $20.99 | [FBA Calc](https://parseshelf.com/best-sellers/toys-and-games/fba-calculator/) |
| [Kitchen & Dining](https://parseshelf.com/best-sellers/kitchen/sales-estimator/) | 12,300+ | 10,120+ | 3,400+ | $19.94 | [FBA Calc](https://parseshelf.com/best-sellers/kitchen/fba-calculator/) |
| [Clothing, Shoes & Jewelry](https://parseshelf.com/best-sellers/fashion/sales-estimator/) | 8,950+ | 10,079+ | 2,450+ | $16.14 | [FBA Calc](https://parseshelf.com/best-sellers/fashion/fba-calculator/) |
| [Arts, Crafts & Sewing](https://parseshelf.com/best-sellers/arts-crafts/sales-estimator/) | 8,300+ | 9,420+ | 2,300+ | $11.88 | [FBA Calc](https://parseshelf.com/best-sellers/arts-crafts/fba-calculator/) |
| [Automotive](https://parseshelf.com/best-sellers/automotive/sales-estimator/) | 10,200+ | 8,862+ | 2,800+ | $16.48 | [FBA Calc](https://parseshelf.com/best-sellers/automotive/fba-calculator/) |

## Top 20 Amazon Products ChatGPT Looked Up Most (Last 7 Days)

Because Amazon's `robots.txt` blocks ChatGPT's live browsing agent, ChatGPT reads public Best Sellers trackers like ParseShelf for current prices, ranks, and specs.

| # | ASIN | ChatGPT Lookups (7d) | Category Rank | Price | Product |
|---:|---|---:|---|---:|---|
| 1 | `B0BFC7WQ6R` | **164** | #3 Home Décor | $44.99 | [Amazon Echo Spot, Great for nightstands, offices and kitchens, Sm](https://parseshelf.com/best-sellers/asin/B0BFC7WQ6R/) |
| 2 | `B0D6SX8VLQ` | **145** | #5 Home Audio & Theater | $49.99 | [Amazon Echo Dot Max (newest model), Alexa speaker with room-filli](https://parseshelf.com/best-sellers/asin/B0D6SX8VLQ/) |
| 3 | `B07WSGBTQP` | **139** | #27 Novelty & More | $49.99 | [Funziez! Adult Onesie Halloween Costume One Piece Cosplay for Men](https://parseshelf.com/best-sellers/asin/B07WSGBTQP/) |
| 4 | `B0D77M8GYY` | **139** | #41 Novelty & More | $32.99 | [COSUSKET Snug Fit Unisex Adult Onesie Pajamas, Flannel Cosplay An](https://parseshelf.com/best-sellers/asin/B0D77M8GYY/) |
| 5 | `B0DZCRJS4V` | **139** | #100 Novelty & More | $29.99 | [JUOLOET Unisex Adult Onesie Pajamas Animal One Piece Snug Fit Hal](https://parseshelf.com/best-sellers/asin/B0DZCRJS4V/) |
| 6 | `B0GWRYRKKD` | **139** | #17 Costumes & Accessories | $39.99 | [Funziez! Adult Slim One Piece Onesie Halloween Costume for Men an](https://parseshelf.com/best-sellers/asin/B0GWRYRKKD/) |
| 7 | `B0C9MCCCS4` | **134** | #76 Building Supplies | $22.99 | [120W Solar Rechargeable 144 LED Work Light, 10000LM Flood Light (](https://parseshelf.com/best-sellers/asin/B0C9MCCCS4/) |
| 8 | `B08J8G3K3N` | **130** | #3 Bikes, Skates & Ride-Ons | $139.99 | [Step2 Up & Down Rapid Ride & Hide Roller Coaster Toy for Kids, 9 ](https://parseshelf.com/best-sellers/asin/B08J8G3K3N/) |
| 9 | `B077PZLX6M` | **123** | #26 Industrial & Scientific | $8.49 | [DIYMAG Magnetic Hooks 20pcs 30lbs+ Cruise Essentials 2026 Magnet ](https://parseshelf.com/best-sellers/asin/B077PZLX6M/) |
| 10 | `B0CLVTLNKK` | **122** | #80 Bass Guitars | $529.99 | [Ibanez SR Standard 5-string Electric Bass - Black Ice Frozen Matt](https://parseshelf.com/best-sellers/asin/B0CLVTLNKK/) |
| 11 | `B0H9SYK5Q7` | **119** | #2 Fan Shop | $29.95 | [EA SPORTS FC 27 Standard Edition PlayStation5 |Physical Disc I Vi](https://parseshelf.com/best-sellers/asin/B0H9SYK5Q7/) |
| 12 | `B0C7CZFN37` | **114** | #97 Baby Foods | $41.61 | [Pedialyte Electrolyte Solution, Strawberry, Hydration Drink, 12 b](https://parseshelf.com/best-sellers/asin/B0C7CZFN37/) |
| 13 | `B0CDL7WDYL` | **112** | #67 Novelty & More | $28.07 | [ATOZ Onesie for Kids, Animal Pajamas Halloween Cosplay Costume Gi](https://parseshelf.com/best-sellers/asin/B0CDL7WDYL/) |
| 14 | `B0C2Z4L3S6` | **111** | #92 Electrical | $6.99 | [Zip Ties Assorted Sizes(4”+6”+8”+12”), 400 Pack, Black Cable Ties](https://parseshelf.com/best-sellers/asin/B0C2Z4L3S6/) |
| 15 | `B0GV621HD7` | **109** | #49 Computers & Accessories | $249.99 | [Amazon Kindle Paperwhite Signature Edition 32GB (newest model), T](https://parseshelf.com/best-sellers/asin/B0GV621HD7/) |
| 16 | `B0DTB2N2D9` | **102** | #2 Arts & Crafts | $14.99 | [Crayola Marker Airbrush Spray Art Kit, Arts & Crafts Toys, Holida](https://parseshelf.com/best-sellers/asin/B0DTB2N2D9/) |
| 17 | `B081HH5X61` | **100** | #97 Electrical | $6.28 | [Nettbe Reusable Cable Ties, 60-Pack Adjustable Cord Management St](https://parseshelf.com/best-sellers/asin/B081HH5X61/) |
| 18 | `B0BCR7M9KX` | **99** | #30 Digital Picture Frames | $74.99 | [Amazon Echo Hub (newest model), 8", Redesigned with customizable ](https://parseshelf.com/best-sellers/asin/B0BCR7M9KX/) |
| 19 | `B08GCXJ5JQ` | **95** | #89 Costumes & Accessories | — | [CHETOSHO Unicorn Hooded Onesie Girls Halloween One Piece Kids Cos](https://parseshelf.com/best-sellers/asin/B08GCXJ5JQ/) |
| 20 | `B08L9JSC9F` | **94** | #33 Costumes & Accessories | $34.99 | [Funziez! Adult Slim One Piece Onesie Halloween Costume for Men an](https://parseshelf.com/best-sellers/asin/B08L9JSC9F/) |

## Top 15 Brands by Live ChatGPT Lookups & Top-100 Presence

| Brand | Ranked Top-100 ASINs | Best Rank | ChatGPT Lookups (7d) |
|---|---:|---:|---:|
| [Medicube](https://parseshelf.com/best-sellers/brand/medicube/) | 19 | #1 | **220** |
| [Crayola](https://parseshelf.com/best-sellers/brand/crayola/) | 21 | #2 | **198** |
| [Apple](https://parseshelf.com/best-sellers/brand/apple/) | 81 | #1 | **156** |
| [COSUSKET](https://parseshelf.com/best-sellers/brand/cosusket/) | 1 | #41 | **139** |
| [Step2](https://parseshelf.com/best-sellers/brand/step2/) | 5 | #3 | **131** |
| [Samsung](https://parseshelf.com/best-sellers/brand/samsung/) | 85 | #1 | **125** |
| [DIYMAG](https://parseshelf.com/best-sellers/brand/diymag/) | 1 | #26 | **123** |
| [Owala](https://parseshelf.com/best-sellers/brand/owala/) | 16 | #1 | **115** |
| [ATOZ](https://parseshelf.com/best-sellers/brand/atoz/) | 1 | #67 | **112** |
| [Ring](https://parseshelf.com/best-sellers/brand/ring/) | 22 | #1 | **109** |
| [Nettbe](https://parseshelf.com/best-sellers/brand/nettbe/) | 1 | #97 | **100** |
| [CHETOSHO](https://parseshelf.com/best-sellers/brand/chetosho/) | 1 | #89 | **95** |
| [Funziez](https://parseshelf.com/best-sellers/brand/funziez/) | 1 | #33 | **94** |
| [LEGO](https://parseshelf.com/best-sellers/brand/lego/) | 81 | #1 | **92** |
| [Fruit](https://parseshelf.com/best-sellers/brand/fruit/) | 10 | #2 | **89** |

*Notes: Best Sellers ranks are observed public list positions on Amazon.com. Sales estimates are calibrated on observed public Amazon past-month unit floor badges (`bs_bought`). ChatGPT lookup counts reflect verified `ChatGPT-User` page fetches to ParseShelf, not recommendations or sales. ParseShelf is not affiliated with Amazon or OpenAI.*
