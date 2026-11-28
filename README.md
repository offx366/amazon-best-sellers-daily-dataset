# Amazon US Best Sellers, Sales Benchmarks & ChatGPT Shopping Demand Daily Dataset (2026)

Updated automatically every day from [ParseShelf](https://parseshelf.com/best-sellers/) (**Latest snapshot: `2026-11-28`**).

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
| [Health & Household](https://parseshelf.com/best-sellers/hpc/sales-estimator/) | 96,200+ | 61,548+ | 26,500+ | $13.98 | [FBA Calc](https://parseshelf.com/best-sellers/hpc/fba-calculator/) |
| [Beauty & Personal Care](https://parseshelf.com/best-sellers/beauty/sales-estimator/) | 44,950+ | 38,231+ | 12,400+ | $13.96 | [FBA Calc](https://parseshelf.com/best-sellers/beauty/fba-calculator/) |
| [Grocery & Gourmet Food](https://parseshelf.com/best-sellers/grocery/sales-estimator/) | 39,750+ | 33,115+ | 10,950+ | $8.99 | [FBA Calc](https://parseshelf.com/best-sellers/grocery/fba-calculator/) |
| [Office Products](https://parseshelf.com/best-sellers/office-products/sales-estimator/) | 31,950+ | 28,911+ | 8,800+ | $15.99 | [FBA Calc](https://parseshelf.com/best-sellers/office-products/fba-calculator/) |
| [Home & Kitchen](https://parseshelf.com/best-sellers/home-garden/sales-estimator/) | 29,650+ | 28,870+ | 8,150+ | $20.05 | [FBA Calc](https://parseshelf.com/best-sellers/home-garden/fba-calculator/) |
| [Pet Supplies](https://parseshelf.com/best-sellers/pet-supplies/sales-estimator/) | 20,900+ | 19,162+ | 5,750+ | $14.95 | [FBA Calc](https://parseshelf.com/best-sellers/pet-supplies/fba-calculator/) |
| [Baby](https://parseshelf.com/best-sellers/baby-products/sales-estimator/) | 19,000+ | 17,895+ | 5,250+ | $18.99 | [FBA Calc](https://parseshelf.com/best-sellers/baby-products/fba-calculator/) |
| [Patio, Lawn & Garden](https://parseshelf.com/best-sellers/lawn-garden/sales-estimator/) | 10,600+ | 14,648+ | 2,900+ | $23.35 | [FBA Calc](https://parseshelf.com/best-sellers/lawn-garden/fba-calculator/) |
| [Sports & Outdoors](https://parseshelf.com/best-sellers/sporting-goods/sales-estimator/) | 13,500+ | 14,430+ | 3,700+ | $16.99 | [FBA Calc](https://parseshelf.com/best-sellers/sporting-goods/fba-calculator/) |
| [Tools & Home Improvement](https://parseshelf.com/best-sellers/hi/sales-estimator/) | 18,800+ | 14,386+ | 5,200+ | $15.99 | [FBA Calc](https://parseshelf.com/best-sellers/hi/fba-calculator/) |
| [Toys & Games](https://parseshelf.com/best-sellers/toys-and-games/sales-estimator/) | 14,500+ | 10,674+ | 4,000+ | $19.99 | [FBA Calc](https://parseshelf.com/best-sellers/toys-and-games/fba-calculator/) |
| [Kitchen & Dining](https://parseshelf.com/best-sellers/kitchen/sales-estimator/) | 11,650+ | 10,130+ | 3,200+ | $18.04 | [FBA Calc](https://parseshelf.com/best-sellers/kitchen/fba-calculator/) |
| [Arts, Crafts & Sewing](https://parseshelf.com/best-sellers/arts-crafts/sales-estimator/) | 8,050+ | 9,523+ | 2,200+ | $10.31 | [FBA Calc](https://parseshelf.com/best-sellers/arts-crafts/fba-calculator/) |
| [Automotive](https://parseshelf.com/best-sellers/automotive/sales-estimator/) | 9,950+ | 9,367+ | 2,750+ | $15.19 | [FBA Calc](https://parseshelf.com/best-sellers/automotive/fba-calculator/) |
| [Clothing, Shoes & Jewelry](https://parseshelf.com/best-sellers/fashion/sales-estimator/) | 8,100+ | 9,296+ | 2,250+ | $14.99 | [FBA Calc](https://parseshelf.com/best-sellers/fashion/fba-calculator/) |

## Top 20 Amazon Products ChatGPT Looked Up Most (Last 7 Days)

Because Amazon's `robots.txt` blocks ChatGPT's live browsing agent, ChatGPT reads public Best Sellers trackers like ParseShelf for current prices, ranks, and specs.

| # | ASIN | ChatGPT Lookups (7d) | Category Rank | Price | Product |
|---:|---|---:|---|---:|---|
| 1 | `B0BFC7WQ6R` | **179** | #3 Home Décor | $44.99 | [Amazon Echo Spot, Great for nightstands, offices and kitchens, Sm](https://parseshelf.com/best-sellers/asin/B0BFC7WQ6R/) |
| 2 | `B07WSGBTQP` | **153** | #27 Novelty & More | $49.99 | [Funziez! Adult Onesie Halloween Costume One Piece Cosplay for Men](https://parseshelf.com/best-sellers/asin/B07WSGBTQP/) |
| 3 | `B0D6SX8VLQ` | **153** | #5 Home Audio & Theater | $49.99 | [Amazon Echo Dot Max (newest model), Alexa speaker with room-filli](https://parseshelf.com/best-sellers/asin/B0D6SX8VLQ/) |
| 4 | `B0D77M8GYY` | **153** | #44 Novelty & More | $25.49 | [COSUSKET Snug Fit Unisex Adult Onesie Pajamas, Flannel Cosplay An](https://parseshelf.com/best-sellers/asin/B0D77M8GYY/) |
| 5 | `B0DZCRJS4V` | **153** | #100 Novelty & More | $29.99 | [JUOLOET Unisex Adult Onesie Pajamas Animal One Piece Snug Fit Hal](https://parseshelf.com/best-sellers/asin/B0DZCRJS4V/) |
| 6 | `B0GWRYRKKD` | **153** | #17 Costumes & Accessories | $39.99 | [Funziez! Adult Slim One Piece Onesie Halloween Costume for Men an](https://parseshelf.com/best-sellers/asin/B0GWRYRKKD/) |
| 7 | `B08J8G3K3N` | **147** | #3 Bikes, Skates & Ride-Ons | $118.99 | [Step2 Up & Down Rapid Ride & Hide Roller Coaster Toy for Kids, 9 ](https://parseshelf.com/best-sellers/asin/B08J8G3K3N/) |
| 8 | `B0C9MCCCS4` | **145** | #76 Building Supplies | $22.99 | [120W Solar Rechargeable 144 LED Work Light, 10000LM Flood Light (](https://parseshelf.com/best-sellers/asin/B0C9MCCCS4/) |
| 9 | `B077PZLX6M` | **137** | #15 Industrial & Scientific | $8.49 | [DIYMAG Magnetic Hooks 20pcs 30lbs+ Cruise Essentials 2026 Magnet ](https://parseshelf.com/best-sellers/asin/B077PZLX6M/) |
| 10 | `B0C2Z4L3S6` | **133** | #92 Electrical | $6.99 | [Zip Ties Assorted Sizes(4”+6”+8”+12”), 400 Pack, Black Cable Ties](https://parseshelf.com/best-sellers/asin/B0C2Z4L3S6/) |
| 11 | `B0H9SYK5Q7` | **128** | #1 Fan Shop | $29.95 | [EA SPORTS FC 27 Standard Edition PlayStation5 |Physical Disc I Vi](https://parseshelf.com/best-sellers/asin/B0H9SYK5Q7/) |
| 12 | `B0CLVTLNKK` | **125** | #80 Bass Guitars | $529.99 | [Ibanez SR Standard 5-string Electric Bass - Black Ice Frozen Matt](https://parseshelf.com/best-sellers/asin/B0CLVTLNKK/) |
| 13 | `B0GV621HD7` | **114** | #51 Computers & Accessories | $249.99 | [Amazon Kindle Paperwhite Signature Edition 32GB (newest model), T](https://parseshelf.com/best-sellers/asin/B0GV621HD7/) |
| 14 | `B0C7CZFN37` | **107** | #97 Baby Foods | $41.61 | [Pedialyte Electrolyte Solution, Strawberry, Hydration Drink, 12 b](https://parseshelf.com/best-sellers/asin/B0C7CZFN37/) |
| 15 | `B0BCR7M9KX` | **105** | #28 Digital Picture Frames | $74.99 | [Amazon Echo Hub (newest model), 8", Redesigned with customizable ](https://parseshelf.com/best-sellers/asin/B0BCR7M9KX/) |
| 16 | `B0DTB2N2D9` | **104** | #3 Arts & Crafts | $14.99 | [Crayola Marker Airbrush Spray Art Kit, Arts & Crafts Toys, Holida](https://parseshelf.com/best-sellers/asin/B0DTB2N2D9/) |
| 17 | `B0CDL7WDYL` | **103** | #78 Novelty & More | $28.07 | [ATOZ Onesie for Kids, Animal Pajamas Halloween Cosplay Costume Gi](https://parseshelf.com/best-sellers/asin/B0CDL7WDYL/) |
| 18 | `B081HH5X61` | **100** | #73 Electrical | $6.28 | [Nettbe Reusable Cable Ties, 60-Pack Adjustable Cord Management St](https://parseshelf.com/best-sellers/asin/B081HH5X61/) |
| 19 | `B08YHLVJN3` | **90** | #2 Sports | $13.49 | [Fruit of the Loom Eversoft Fleece Elastic Bottom Sweatpants with ](https://parseshelf.com/best-sellers/asin/B08YHLVJN3/) |
| 20 | `B08SBRRMQF` | **88** | #65 Accessories | $10.39 | [Owala 2-in-1 Water Bottle Brush Cleaner and Water Bottle Straw Cl](https://parseshelf.com/best-sellers/asin/B08SBRRMQF/) |

## Top 15 Brands by Live ChatGPT Lookups & Top-100 Presence

| Brand | Ranked Top-100 ASINs | Best Rank | ChatGPT Lookups (7d) |
|---|---:|---:|---:|
| [Medicube](https://parseshelf.com/best-sellers/brand/medicube/) | 17 | #1 | **243** |
| [Crayola](https://parseshelf.com/best-sellers/brand/crayola/) | 24 | #1 | **199** |
| [Apple](https://parseshelf.com/best-sellers/brand/apple/) | 83 | #1 | **173** |
| [Step2](https://parseshelf.com/best-sellers/brand/step2/) | 4 | #3 | **149** |
| [Samsung](https://parseshelf.com/best-sellers/brand/samsung/) | 85 | #1 | **141** |
| [DIYMAG](https://parseshelf.com/best-sellers/brand/diymag/) | 1 | #15 | **137** |
| [Ring](https://parseshelf.com/best-sellers/brand/ring/) | 24 | #1 | **123** |
| [Owala](https://parseshelf.com/best-sellers/brand/owala/) | 14 | #1 | **122** |
| [LEGO](https://parseshelf.com/best-sellers/brand/lego/) | 76 | #1 | **108** |
| [Pedialyte](https://parseshelf.com/best-sellers/brand/pedialyte/) | 3 | #63 | **108** |
| [ATOZ](https://parseshelf.com/best-sellers/brand/atoz/) | 1 | #78 | **103** |
| [Nettbe](https://parseshelf.com/best-sellers/brand/nettbe/) | 1 | #73 | **100** |
| [Fruit](https://parseshelf.com/best-sellers/brand/fruit/) | 12 | #2 | **96** |
| [Rowenta](https://parseshelf.com/best-sellers/brand/rowenta/) | 6 | #13 | **86** |
| [Funziez](https://parseshelf.com/best-sellers/brand/funziez/) | 1 | #23 | **85** |

*Notes: Best Sellers ranks are observed public list positions on Amazon.com. Sales estimates are calibrated on observed public Amazon past-month unit floor badges (`bs_bought`). ChatGPT lookup counts reflect verified `ChatGPT-User` page fetches to ParseShelf, not recommendations or sales. ParseShelf is not affiliated with Amazon or OpenAI.*
