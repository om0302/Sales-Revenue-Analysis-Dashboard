# Sales & Revenue Analysis Dashboard

An interactive Power BI dashboard built on the Sample Superstore dataset to analyze sales performance, profitability, and business trends — completed as part of a Data Analytics Internship project.

---

## Project Objective

Build a dashboard to import, clean, and visualize retail sales data — tracking KPIs like total sales, revenue trends, and top-performing products — enabling interactive analysis through charts, filters, and slicers.

---

## Tech Stack

- **Python (Pandas, NumPy)** — data cleaning and preprocessing (Jupyter Notebook)
- **Power BI Desktop** — data modeling, DAX measures, dashboard visualization
- **Dataset**: Sample Superstore Dataset (9,994 rows, 21 original columns)

---

## Dataset Overview

The raw dataset contains order-level retail transaction records with the following fields:

`Row ID, Order ID, Order Date, Ship Date, Ship Mode, Customer ID, Customer Name, Segment, Country, City, State, Postal Code, Region, Product ID, Category, Sub-Category, Product Name, Sales, Quantity, Discount, Profit`

---

## Data Cleaning Process (Python / Pandas)

Performed in `Cleaned_Superstore.ipynb` before loading into Power BI:

1. **Initial inspection** — loaded CSV with `latin1` encoding, reviewed structure with `df.head()` and `df.info()` (9,994 rows × 21 columns)
2. **Null value check** — confirmed zero missing values across all columns using `df.isnull().sum()`
3. **Duplicate check** — confirmed zero duplicate rows using `df.duplicated().sum()`
4. **Data type correction** — converted `Order Date` and `Ship Date` from object/string to proper `datetime64` format using `pd.to_datetime()`
5. **Text standardization** — stripped leading/trailing whitespace from all text (object) columns
6. **Category validation** — verified all categorical fields (`Ship Mode`, `Segment`, `Region`, `Category`, `Sub-Category`) for consistent, clean unique values
7. **Feature engineering** — created 4 new calculated columns:
   - `Order Year` — extracted from Order Date
   - `Order Month` — month name extracted from Order Date
   - `Ship Duration` — days between Order Date and Ship Date
   - `Profit Margin %` — `(Profit / Sales) * 100`
8. **Statistical summary** — reviewed distributions using `df.describe()` (Sales ranged from $0.44 to $22,638.48, mean ≈ $229.86)
9. **Export** — saved final cleaned dataset as `Cleaned_Superstore.csv` (9,994 rows × 25 columns) for use in Power BI

---

## Dashboard Features

### KPI Cards
| KPI | Description |
|---|---|
| Total Sales | 2.30M — sum of all sales revenue |
| Total Discount | 1.56K — aggregate discount applied |
| Profit Margin | 12.47% — overall profit-to-sales ratio |
| Total Profit | 286.40K — sum of all profit |

### Interactive Filters
- Year slicer (2014, 2015, 2016, 2017) for time-based filtering across the whole dashboard

### Charts
| Chart | Type | Purpose |
|---|---|---|
| Monthly Sales & Profit Trend | Line chart | Tracks sales and profit across months to reveal seasonal trends |
| Average Delivery Time by Shipping Method | Column chart | Compares shipping efficiency across Standard, Second, First Class, and Same Day |
| Total Sales by Category | Horizontal bar | Compares revenue across Technology, Furniture, and Office Supplies |
| Sales by State | Geographic map | Visualizes regional sales concentration across the US |
| Sales and Profit by Sub-Category | Horizontal bar | Highlights sub-category performance and identifies loss-making segments |
| Sales by Customer Segment | Donut chart | Breaks down revenue share across Consumer, Corporate, and Home Office |

---

## Key Insights

- **Consumer segment dominates**, contributing 50.56% of total sales, followed by Corporate (30.74%) and Home Office (18.7%)
- **Technology leads category-wise sales** ($0.84M), narrowly ahead of Furniture ($0.74M) and Office Supplies ($0.72M)
- **Standard Class shipping** has the longest average delivery time, while Same Day is fastest — a potential logistics trade-off to highlight
- **Phones and Chairs are the top-performing sub-categories** by sales, while Bookcases and Tables show comparatively weaker performance
- Overall profit margin sits at **12.47%**, indicating healthy but not exceptional profitability — a discount-vs-profit analysis (see Recommended Next Steps) would clarify which transactions erode margin

---

## Recommended Next Additions

- Discount vs Profit Margin scatter chart — to quantify how discounting impacts profitability
- Top 10 Products by Sales table
- Year-over-Year Sales Growth measure
- Regional Sales & Profit comparison chart

---

## Author

**Om** — Data Analytics Intern
Information Technology, C. K. Pithawalla College of Engineering & Technology (GTU)
