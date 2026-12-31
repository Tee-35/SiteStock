# SiteStock: Healthcare Supplies Analysis

Tracking orders, stock and spend across six healthcare sites.

> **Simulated data.** Every site, supplier, price and quantity is invented. The problems in the data are based on ones I see in my role as an NHS Facilities Team Leader, but no real NHS data is used.

**Status:** in progress. See [Progress](#progress).

## Background

Healthcare sites order cleaning and hygiene supplies every week, often on spreadsheets filled in by hand. Quantities get typed as "15 box", totals break, and nobody records how much is actually used. That makes it hard for a manager to see what is being spent, what is sitting on shelves and what is about to run out.

SiteStock takes two years of messy order, delivery and stock count files, cleans them, and turns them into answers a manager can act on.

## Questions

1. Which sites order the most and the least?
2. Which site spends the most for its size?
3. How is spend changing over time?
4. Which products have sat unused, where, and for how long?
5. Which sites order more than they use?
6. Which sites run out, and of what?
7. Which supplier delivers late most often?
8. Which few products make up 80% of spend?
9. What did the April 2026 price rise cost?
10. Which products need more stock in winter?

## Data

The files cover 1 December 2024 to 30 November 2026.

| File in `data/raw` | What it holds | Size |
|---|---|---|
| `orders_*.xlsx` | Order lines, one file per site | 6,429 lines across 6 files |
| `deliveries.csv` | What arrived, when and how many | 6,195 rows |
| `stock_counts.xlsx` | Month-end stock counts, one tab per site | 25 counts per product |
| `reference_data.xlsx` | Sites, suppliers, products and price history | 6 sites, 3 suppliers, 40 products |

## Cleaning the data

I cleaned the files in Excel and Power Query. These were the main problems in the raw files:

| Problem | Rows | Fix |
|---|---|---|
| Order total missing or showing `#VALUE!` | 2,943 | Recalculated as quantity × correct price |
| Quantity typed as text, such as "15 box" | 2,839 | Kept the digits only |
| Order date typed as text, such as "4.12.26" | 2,174 | Converted to real dates, read as day first |
| Site name misspelt or shortened | 1,599 | Replaced with one correct name |
| Product code missing or in the wrong format | 420 | Looked up from the product description |
| Price missing, or an old price used after a price rise | 407 | Looked up by product and order date |
| Order lines entered twice | 263 | Matched on site, date and product, and kept the original |
| Stock count of zero written as "nil", "none" or "-" | 192 | Replaced with 0 |

All 19 problems and how I fixed them are in the [issue log](excel/issue_log.csv).

![Raw order file with a text quantity, a broken total and a missing price](images/01-raw-data.png)

### Decisions I made

- **Matched products on description, not code.** Some codes were blank or mistyped, but every description was correct.
- **Looked for duplicates by site, date and product.** Some orders had been entered again under a new reference, so checking the reference alone would have missed them.
- **Left unknown values blank.** 70 deliveries have no date, and five monthly stocktakes were missed. A missed stocktake is not the same as zero stock.

![Every order line in one file matched to a product](images/02-merge-products.png)

### Example: catching a typing mistake

One order asked for 130 boxes of gloves, but only 13 arrived. Comparing every order with its deliveries showed eight quantities that were exactly 10 times too high, because of an extra zero. Correcting them took £7,274.97 off the total spend.

![Order quantity corrected from 130 to 13](images/03-quantity-fix.png)

Three stock counts had the same mistake. Each was higher than the previous count plus everything delivered since, so it could not be right.

![Three stock counts with an extra zero corrected](images/05-stock-count-fix.png)

## Database design

The clean data is designed to load into eight tables.

```mermaid
erDiagram
  sites ||--o{ orders : places
  sites ||--o{ stock_counts : counts
  suppliers ||--o{ products : supplies
  products ||--o{ price_history : "priced at"
  products ||--o{ order_lines : "ordered as"
  products ||--o{ stock_counts : "counted in"
  orders ||--|{ order_lines : contains
  order_lines ||--o{ deliveries : "arrives in"
  sites {
    int site_id PK
    varchar site_name
    varchar site_type
    int floor_area_m2
  }
  suppliers {
    int supplier_id PK
    varchar supplier_name
    int promised_days
  }
  products {
    int product_id PK
    int supplier_id FK
    varchar product_code
    varchar product_name
    varchar category
    varchar pack_size
  }
  price_history {
    int price_id PK
    int product_id FK
    decimal unit_price
    date valid_from
    date valid_to
  }
  orders {
    int order_id PK
    int site_id FK
    varchar order_ref
    date order_date
    date required_date
  }
  order_lines {
    int order_line_id PK
    int order_id FK
    int product_id FK
    int quantity_ordered
  }
  deliveries {
    int delivery_id PK
    int order_line_id FK
    date delivery_date
    int quantity_received
  }
  stock_counts {
    int count_id PK
    int site_id FK
    int product_id FK
    date count_date
    int quantity_counted
    int is_estimate
  }
```

Usage is not recorded, so it is calculated:

**Stock used = opening count + deliveries − closing count**

## Progress

- [x] Define the questions and design the database
- [x] Clean the raw files in Excel and Power Query
- [x] Answer the first questions with PivotTables
- [ ] Load the clean data into MySQL
- [ ] Answer the remaining questions in SQL
- [ ] Build the Power BI dashboard
- [ ] Write up findings and recommendations

## Findings

Four of the ten questions are answered so far. The rest will follow in SQL.

### Which sites order the most and the least?

Alderbrook spends the most, at £71,184 of the £168,963 total (42%). Alderbrook and Eastmere together account for almost two-thirds of all spend. Hollin Street spends the least, at £6,277.

![Total spend by site, with Alderbrook the highest](images/04-spend-by-site.png)

### Which site spends the most for its size?

**Eastmere, at £19.11 per m² over two years.** That is about 40% more than Alderbrook, even though Alderbrook spends more overall.

| Site | Total spend | Floor area m² | Spend per m² |
|---|---|---|---|
| Eastmere Rehabilitation Unit | £36,313 | 1,900 | £19.11 |
| Alderbrook Community Hospital | £71,184 | 5,200 | £13.69 |
| Quillford Health Centre | £28,282 | 2,100 | £13.47 |
| Marlowe Lane Clinic | £9,118 | 800 | £11.40 |
| Hollin Street Clinic | £6,277 | 650 | £9.66 |
| Corven House | £17,789 | 2,400 | £7.41 |

Eastmere has inpatients, which may explain part of the gap. Alderbrook has inpatient wards too, so the difference is worth looking into.

### How is spend changing over time?

Spend is highest in winter and lowest from late spring to summer. January to March averaged about £7,750 a month, 19% more than April to August. Sites could check stock in November, ahead of the busier months.

![Monthly spend, December 2024 to November 2026](images/06-monthly-spend.png)

### Which few products make up 80% of spend?

16 of the 40 products make up 80% of spend, and six make up half. Hand towels alone are 21.5%, at £36,296, more than twice the next product. Those six are the best place to look for savings.

## Limitations

- The data is simulated, so the findings show the method and are not evidence about any real organisation.
- Some stocktakes are missing, so usage for those months can only be worked out across a longer gap.
- Two years is a short history for judging seasonal patterns.
- Prices rose in April 2026, so later spend reflects higher prices as well as the amount ordered.
- Yearly totals cannot be compared, because the data has only December for 2024 and stops in November 2026.

## Folders

| Folder | Contents |
|---|---|
| `data/raw` | Original files, never edited |
| `data/clean` | Cleaned files, ready to load |
| `excel` | Cleaning workbook and issue log |
| `sql` | Table creation, loading and analysis queries |
| `powerbi` | Dashboard file and screenshots |
| `images` | Screenshots used in this README |

## Author

Tyrelle Newton · [GitHub](https://github.com/Tee-35) · [LinkedIn](https://linkedin.com/in/tyrelle-newton)
