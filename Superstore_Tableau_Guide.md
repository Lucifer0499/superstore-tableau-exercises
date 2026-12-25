# SampleSuperstore — Tableau Public Exercises Guide & Verified Results

**Dataset copy (ready to connect):** [SampleSuperstore.xlsx](file:///c:/Users/Subrat/Downloads/Games/Superstore_Tableau/SampleSuperstore.xlsx)
**Installed Tableau version detected:** Tableau Public 2026.2 / 2026.3 (`C:\Program Files\Tableau\`)

---

## 0. Data Source Setup & Quality Notes

1. Open **Tableau Public 2026.3** → under **Connect**, choose **Microsoft Excel** → select `c:\Users\Subrat\Downloads\Games\Superstore_Tableau\SampleSuperstore.xlsx`.
2. On the **Data Source** canvas, drag `Orders` in first, then add **Relationships** (logical noodles — preferred over hard joins because they prevent accidental duplication and keep unmatched `Customer` rows accurate):
   - `Orders` ↔ `Customer` on `Customer ID` = `Customer ID`
   - `Orders` ↔ `Product` on `Product ID` = `Product ID`
   - *(Optional)* `Customer` ↔ `People` on `Region` = `Region`
   - *(Optional)* `Orders` ↔ `Returns` on `Order ID` = `Order ID`
3. Verify field roles/types:
   - `Order Date` and `Ship Date` → **Date**
   - `Postal Code` → **String / Geographic Role (ZIP/Postal Code)** (not a measure)
   - `Sales`, `Profit`, `Quantity`, `Discount` → **Measures (Number)**

### Verified Data Quality Quirks (5 sheets checked)
| Sheet | Rows | Finding |
| :--- | ---: | :--- |
| `Orders` | 5,009 | 0 nulls, 0 exact duplicates, 5,009 distinct `Order ID`s (1 line per order ID in this extract). |
| `Product` | 1,729 | 0 duplicates; all `Orders` `Product ID`s match cleanly. |
| `Customer` | 794 | **793** active customers in `Orders`. Row `ABC` (`Sean`, Newark, Ohio) has **0 orders** (excluded automatically by INNER/default relationship with Sales). |
| `Customer` | — | `CG-12520` has leading/trailing spaces: `'         Claire Gute   '`. Use `TRIM([Customer Name])` (below). |
| `Orders` & `Customer` | — | 3 mixed-case IDs (`Co-12640`, `Dl-13600`, `Dp-13240`) appear identically in both sheets, so matching succeeds. |
| `Orders` | — | **Date discrepancy:** For all 5,009 rows, `Order Date` year = `Order ID` year prefix + 1 (`Order Date` spans **2012–2015**, while `Order ID` prefixes show `2011–2014`). Use `Order Date` for Exercise 2 and note this caveat. |
| `People` / `Returns` | 4 / 296 | All 296 returned `Order ID`s exist in `Orders`. |

### Calculated Fields to Create (Right-click Data Pane → *Create Calculated Field*)

1. **`Customer Name (Clean)`** — removes leading/trailing spaces on `CG-12520`:
   ```tableau
   TRIM([Customer Name])
   ```
2. **`Categories Bought (Customer)`** — counts distinct product categories purchased per customer (Exercise 3):
   ```tableau
   { FIXED [Customer ID] : COUNTD([Category]) }
   ```
3. **`Cross-Sell Segment`** — labels each customer as single-category vs. cross-sold (Exercise 3):
   ```tableau
   IF [Categories Bought (Customer)] = 1 THEN "Single Category (1)"
   ELSEIF [Categories Bought (Customer)] = 2 THEN "Dual Category (2)"
   ELSE "All Categories (3)"
   END
   ```
4. **`Profit Margin %`** *(optional, useful for tooltip/summary)*:
   ```tableau
   SUM([Profit]) / SUM([Sales])
   ```
   *(Format → Percentage, 2 decimal places.)*
5. **`Category Mix`** *(optional — shows whether a customer buys 1 vs. multiple categories in a single label without relying on LOD filters)*:
   ```tableau
   IF [Categories Bought (Customer)] = 1 THEN "Single-Category Only"
   ELSE "Multi-Category (Cross-Sell)"
   END
   ```

---

## Exercise 1 — Sales & Profit per Customer + Grand Totals

### Tableau Steps
1. Rename a new worksheet **`Ex 1 - Customer Sales & Profit`**.
2. Drag **`Customer Name (Clean)`** to **Rows** (you can also drag **`Customer ID`** to Rows beside it as best practice to uniquely identify customers).
3. Drag **`Measure Names`** to **Columns** and **`Measure Values`** to **Text** (on the Marks card).
4. In the **Filters** shelf, filter **`Measure Names`** to keep only **`Sales`** (`SUM(Sales)`) and **`Profit`** (`SUM(Profit)`).
5. Right-click **`Sales`** and **`Profit`** pills inside the Measure Values card → **Format** → **Currency (Custom)** → `$`, 2 decimals.
6. Go to the top menu: **Analysis → Totals → Show Column Grand Totals**.
   - *(Optional)* **Analysis → Totals → Column Totals to Top** so Grand Totals are immediately visible without scrolling through 793 customers.
7. *(Optional)* Add **`Profit Margin %`** to Measure Values or Tooltip, and drag **`SUM(Profit)`** to **Color** (diverging Red–Green, stepped or centered at `0`) to highlight the **152** unprofitable customers.

### Verified Check Figures (Exercise 1)
- **Active Customers:** `793` (`ABC / Sean` excluded since 0 orders)
- **Grand Total Sales:** **`$1,099,861.11`**
- **Grand Total Profit:** **`$132,626.41`**
- **Overall Profit Margin:** **`12.06%`**
- **Customers with negative total Profit:** `152`

---

## Exercise 2 — Yearly Sales & Quarter Performance Across Years

Build **two** focused sheets (or combine them in a dashboard **`Ex 2 - Time Performance`**):

### Sheet 2A: Sales by Year (`Ex 2A - Sales by Year`)
1. Drag **`Order Date`** to **Columns** (Tableau defaults to discrete **`YEAR(Order Date)`**, blue pill).
2. Drag **`Sales`** to **Rows** (`SUM(Sales)`).
3. Set Mark type to **Bar** (or **Line** for trend).
4. Turn on **Label** (`T` icon in toolbar, or drag `Sales` to **Label**) to display exact annual Sales.
5. *(Optional)* Drag **`Profit`** to **Tooltip** (or **Color**) and add **Table Calculation → Percent Difference** (`YoY %`) to Tooltip.

### Sheet 2B: Quarter Performance Across Years (`Ex 2B - Quarters Across Years`)
**Option 1 — Grouped Bar Chart (Best for comparing Q1 across all years, Q2 across all years, etc.):**
1. Drag **`Order Date`** to **Columns** → right-click pill → choose discrete **`Quarter`** (`QUARTER(Order Date)`, blue pill — **first** on Columns).
2. Drag **`Order Date`** to **Columns** a second time → leave as discrete **`YEAR(Order Date)`** (blue pill — **second** on Columns).
3. Drag **`Sales`** to **Rows** (`SUM(Sales)`).
4. Drag **`YEAR(Order Date)`** (Ctrl+drag from Columns to copy) to **Color** on the Marks card so each year has a consistent color inside Q1, Q2, Q3, and Q4.
5. *(Optional)* Add a **Reference Line** per pane (**Analytics** pane → drag **Average Line** to **Pane**) to show each quarter's 4-year average!

**Option 2 — Crosstab Matrix (Exact numbers + totals):**
1. **`QUARTER(Order Date)`** (discrete) on **Rows**.
2. **`YEAR(Order Date)`** (discrete) on **Columns**.
3. **`Sales`** (`SUM(Sales)`) on **Text**.
4. **Analysis → Totals → Show Row Grand Totals** and **Show Column Grand Totals**.
5. *(Optional)* Show **Highlight Table** (Mark type = **Square**, `SUM(Sales)` on **Color**) so seasonal peaks jump out visually.

### Verified Check Figures (Exercise 2)

| Quarter | 2012 | 2013 | 2014 | 2015 | Quarter Total | % of Total | 4-Yr Avg / Yr |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Q1** | $27,301.79 | $34,240.11 | $47,381.59 | $52,657.69 | **$161,581.18** | 14.7% | $40,395.29 |
| **Q2** | $42,192.70 | $41,262.64 | $87,337.73 | $66,973.86 | **$237,766.94** | 21.6% | $59,441.74 |
| **Q3** | $54,911.74 | $57,977.07 | $61,122.22 | $91,756.63 | **$265,767.66** | 24.2% | $66,441.91 |
| **Q4** | $83,589.77 | $88,399.09 | $116,335.84 | $146,420.63 | **$434,745.34** | 39.5% | $108,686.33 |
| **Year Total** | **$207,996.00** | **$221,878.92** | **$312,177.39** | **$357,808.81** | **$1,099,861.11** | **100.0%** | — |
| **YoY Growth** | — | +6.7% | +40.7% | +14.6% | — | — | — |
| **Profit** | $20,806.94 | $25,291.21 | $41,813.31 | $44,714.95 | **$132,626.41** | — | — |
| **Margin %** | 10.00% | 11.40% | 13.39% | 12.50% | **12.06%** | — | — |

**Key Seasonal Insights:**
- **Q1** grew steadily every year (+25.4%, +38.4%, +11.1%; **+92.9%** from 2012 to 2015, fastest cumulative growth).
- **Q2** spiked sharply in **2014** (+111.7% YoY to `$87,337.73`), then fell **-23.3%** in 2015 (`$66,973.86`).
- **Q3** grew modestly in 2013–2014 (~+5.5%/yr), then surged **+50.1%** in 2015 (`$91,756.63`).
- **Q4** is consistently the dominant quarter (**39.5%** of all 4-year Sales) and rose every year (+5.8%, +31.6%, +25.9%).

---

## Exercise 3 — Customers Ranked by Sales + Cross-Selling Analysis

Build **two** complementary views so both the ranked customer list and the big-picture cross-selling summary are crystal clear:

### Sheet 3A: Ranked Customers & Category Mix (`Ex 3A - Customer Cross-Sell`)
1. Drag **`Customer Name (Clean)`** to **Rows**.
2. Right-click **`Customer Name (Clean)`** → **Sort…**:
   - **Sort By:** Field
   - **Sort Order:** Descending
   - **Field Name:** `Sales`, **Aggregation:** `Sum`
3. Drag **`Sales`** (`SUM(Sales)`) to **Columns** (horizontal stacked bar chart!).
4. Drag **`Category`** to **Color** on the Marks card so each customer's bar shows the exact mix of `Furniture`, `Office Supplies`, and `Technology`.
5. Drag **`Cross-Sell Segment`** to **Rows** (or **Filters** so users can toggle Single / Dual / All Categories) — if placed on **Filters**, right-click → **Show Filter**.
6. Drag **`Categories Bought (Customer)`** to **Label** or **Rows** (as discrete dimension) right after `Customer Name (Clean)` so you immediately see `1`, `2`, or `3` next to every customer name.
   - *(Tip)* If you put `Categories Bought (Customer)` on **Columns/Rows**, make sure `Customer Name (Clean)` stays **first** on Rows so sorting stays strictly highest-to-lowest `SUM(Sales)` across all customers!
7. Turn on **Show Filter** for `Cross-Sell Segment` so stakeholders can quickly isolate the **82 single-category customers** (upsell targets).

### Sheet 3B: Cross-Selling Summary (`Ex 3B - Cross-Sell Summary`)
1. Drag **`Cross-Sell Segment`** to **Rows**.
2. Drag **`Measure Names`** to **Columns** and **`Measure Values`** to **Text** (filter to `CNTD(Customer ID)`, `SUM(Sales)`, `SUM(Profit)`, and `Profit Margin %`).
3. Alternatively, build a stacked bar or two side-by-side bars comparing **% of Customers** vs. **% of Sales** (Quick Table Calculation → **Percent of Total**).

### Verified Check Figures (Exercise 3)

#### Cross-Selling Tier Summary
| Tier | Customers | % of Customers | Total Sales | % of Sales | Avg Sales / Customer | Total Profit | % of Profit | Margin % |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Single Category (1)** | 82 | 10.3% | $33,362.32 | 3.0% | $406.86 | $1,380.20 | 1.0% | 4.14% |
| **Dual Category (2)** | 332 | 41.9% | $384,084.15 | 34.9% | $1,156.88 | $32,617.05 | 24.6% | 8.49% |
| **All Categories (3)** | 379 | 47.8% | $682,414.64 | 62.0% | $1,800.57 | $98,629.16 | 74.4% | 14.45% |
| **Total** | **793** | **100.0%** | **$1,099,861.11** | **100.0%** | — | **$132,626.41** | **100.0%** | **12.06%** |

#### Exact Category Combinations
| Combination | Customers | % of Customers | Sales | % of Sales |
| :--- | ---: | ---: | ---: | ---: |
| Furniture + Office Supplies + Technology | 379 | 47.8% | $682,414.64 | 62.0% |
| Furniture + Office Supplies | 191 | 24.1% | $206,012.89 | 18.7% |
| Office Supplies + Technology | 134 | 16.9% | $169,833.13 | 15.4% |
| Office Supplies only | 74 | 9.3% | $29,166.12 | 2.7% |
| Furniture + Technology | 7 | 0.9% | $8,238.13 | 0.7% |
| Furniture only | 6 | 0.8% | $3,199.80 | 0.3% |
| Technology only | 2 | 0.3% | $996.40 | 0.1% |

#### Top 10 Customers by Sales
| Rank | Customer ID | Customer Name | Sales | Profit | Categories Bought |
| ---: | :--- | :--- | ---: | ---: | :---: |
| 1 | AB-10105 | Adrian Barton | $12,120.59 | $5,065.20 | 3 (All) |
| 2 | HL-15040 | Hunter Lopez | $11,713.83 | $5,367.16 | 3 (All) |
| 3 | TA-21385 | Tom Ashbrook | $11,649.21 | $3,853.34 | 3 (All) |
| 4 | SE-20110 | Sanjit Engle | $10,639.65 | $2,651.17 | 3 (All) |
| 5 | BS-11365 | Bill Shonely | $10,351.02 | $2,558.20 | 3 (All) |
| 6 | CC-12370 | Christopher Conant | $8,953.37 | $1,155.65 | 3 (All) |
| 7 | GT-14635 | Grant Thornton | $8,174.87 | -$3,780.65 | 2 (Off + Tech) |
| 8 | TB-21400 | Tom Boeckenhauer | $7,291.96 | $2,327.45 | 3 (All) |
| 9 | JH-15985 | Joseph Holt | $6,695.56 | $701.32 | 2 (Fur + Off) |
| 10 | ME-17320 | Maria Etezadi | $6,220.51 | $991.64 | 3 (All) |

*Top 10 customers account for **$93,810.57** (8.5% of total Sales). Highest-spending single-category customer: **Alex Avila** (`AA-10315`, **$5,008.48**, Office Supplies only) — prime cross-sell candidate!*

---

## Saving / Sharing in Tableau Public
- Tableau Public saves workbooks to your **Tableau Public** profile (or as a local packaged workbook depending on edition/version options). Keep [SampleSuperstore.xlsx](file:///c:/Users/Subrat/Downloads/Games/Superstore_Tableau/SampleSuperstore.xlsx) in the same folder while building locally.
