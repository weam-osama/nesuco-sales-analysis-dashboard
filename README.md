# NESUCO Sales Analysis and Dashboard (Excel)

An Excel workbook analysing 55,000 sales records from April 2023 to April 2026 for NESUCO, a retail business with 20 products, 20 branches and 10,000 customers. The analysis is built with pivot tables and pivot charts and comes together on a one-page dashboard.

![NESUCO Sales Dashboard](nesuco-sales-dashboard.jpg)

Across the full dataset: 639,121,571 in total sales, 63,623,924 profit, a 9.95% profit margin, 55,000 orders and 20 products.

## Questions it answers

- How much does each product category sell?
- How do sales develop year over year, and across the months?
- Which cities and branches generate the most profit?
- Which customers buy the most?
- Which weekdays are busiest?

## Data sheets

| Sheet | Contents |
| --- | --- |
| `Sales_2023` - `Sales_2026` | One row per sale: `Sales_ID`, `Date`, `Product_ID`, `Customer_ID`, `Branch_ID`, `Quantity`, `Unit Price`, `Discount` (0 to 20%) |
| `Products_Data` | 20 products with name, category (Apparel, Accessories, Home) and unit cost |
| `Customers_Data` | 10,000 customers with segment (Corporate, Retail, Wholesale) and city |
| `Branches_Data` | 20 branches with city and manager |

The four yearly sheets hold 55,000 sales rows in total. Cities covered: Alexandria, Asyut, Cairo, Giza, Mansoura, Port Said, Suez, Tanta.

## Analysis sheets

| Sheet | Contents |
| --- | --- |
| المبيعات حسب المنتج | Sales by product category (pivot) |
| المبيعات خلال سنة | Sales by year, and number of orders by weekday (pivots) |
| المبيعات حسب المنطقة | Profit by city (pivot) |
| تريند المبيعات | Profit by month (pivot) |
| المبيعات بالعملاء | Top-5 customers by sales, plus KPI blocks for sales, profit, total cost, profit margin, orders and number of products |
| Dashboard | The dashboard: KPI tiles, monthly trend line chart, top-5 customers bar chart, sales-by-region pie chart, sales-by-year bar chart, and Year / Month slicers |
| ANALYSIS | Summary sheet with the main pivot figures, linked from the dashboard |
| Sheet1, Sheet2 | Hidden sheets holding pivot drill-through data |

The analysis sheet names are in Arabic; the data and column names are in English.

## Techniques used

- Pivot tables with calculated fields: `Total Sales = Quantity x Unit Price`, `Total Cost = Total Sales x (1 - Discount)`, and a profit field.
- Pivot charts bound to the pivot ranges.
- `GETPIVOTDATA` formulas on the dashboard so the KPI tiles read straight from the pivots.
- Slicers for year, month and category, connected to the pivots.
- A hyperlink from the dashboard to the `ANALYSIS` sheet.

## Data note

The data is synthetic: the customer names, branch names, managers and the 55,000 transactions were generated for practice, not real people or real shops.

## How to open it

Open `nesuco-sales-dashboard-2023-2026.xlsx` in Excel 2016 or later, or Microsoft 365, and enable editing if Excel asks. Pivot charts and slicers need desktop Excel, not Excel Online.

## Notes

Slicer selections are saved with the workbook, so some pivots show a filtered view rather than the full dataset: the sales-by-year pivot, for example, currently totals 230,239,531, the same as the Home category alone, while the product pivot totals 639,121,571 across all three categories. Clear the slicers, or use **Refresh All**, before comparing totals across sheets.
