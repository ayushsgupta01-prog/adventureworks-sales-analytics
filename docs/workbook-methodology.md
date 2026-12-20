# Workbook methodology

The workbook was examined in read-only mode. Its saved tables, formulas, PivotTable definitions, drawing objects, chart series and slicer connections were inspected, and the summary results were independently recalculated from the supplied training CSV.

## Worksheet architecture

| Worksheet | Saved scope | Purpose |
| :--- | :--- | :--- |
| AdventureWorks_Sales (2) | Table13, A1:T49 | Original 15 fields plus data-cleaning/validation helpers |
| Feature_Engineering | Table1, A1:Z49 | Prepared dataset, date components and status-specific measures |
| EDA | 10 PivotTables and 10 charts | Exploratory summaries and custom helpers |
| KPI_Development | A1:B11, supporting Pivot_KPI at E4:I8 | Slicer-aware business measures |
| Dashboard | 6 KPI cards, 6 chart copies, 3 slicers | Interactive presentation |
| Business_Insights | A1:D9 | Eight findings, recommendations and priorities |

The original 48 × 15 source data cells match the prepared data copy. The workbook has eleven PivotTables sharing the 48-record Table1 cache, sixteen chart objects overall, and 33 slicer-to-pivot connections.

## Formula examples

The source value columns on Feature_Engineering include K (order date), L (status), M (quantity) and N (order total). The following formulas are the stored row-2 expressions; the prepared formulas fill through row 49.

| Field | Example formula | Purpose |
| :--- | :--- | :--- |
| Cleaned product name (P) | `=TRIM((CLEAN((D2))))` | Remove extra ordinary spaces and nonprintable characters |
| Order year (Q) | `=YEAR(K2)` | Year grouping |
| Order month (R) | `=TEXT(K2,"mmmm")` | Readable month label |
| Month number (S) | `=MONTH(K2)` | Chronological sorting |
| Order quarter (T) | `="Q"&ROUNDUP(MONTH(K2)/3,0)` | Quarter classification |
| Order day (U) | `=TEXT(K2,"dddd")` | Weekday label |
| Year-month (V) | `=TEXT(K2,"yyyy-mm")` | Cross-year month grouping |
| Shipped Revenue (W) | `=IF(L2="Shipped",N2,0)` | Shipped order value |
| Pending Order Value (X) | `=IF(L2="Processing",N2,0)` | Processing order value |
| Cancelled Order Value (Y) | `=IF(L2="Cancelled",N2,0)` | Cancelled order value |
| Shipped Quantity (Z) | `=IF(L2="Shipped",M2,0)` | Units on shipped orders |

The source-table audit formula `=IF(ROUND(F2*M2,2)=ROUND(N2,2),"Valid","Mismatch")` returns Valid for all 48 records. The prepared source uses copied values rather than formulas linking to the original table; update and synchronize it deliberately before refreshing.

## EDA register

All analyses use the shared prepared table. Saved ranges are in the EDA worksheet.

| Analysis | Saved pivot / range | Measures and chart |
| :--- | :--- | :--- |
| Category | PivotTable1, A3:D11 | Sum shipped/pending/cancelled value; stacked bar |
| Subcategory | PivotTable2, F3:G15 | Top shipped value; horizontal bar |
| Product | PivotTable3, K4:L18 | Top shipped value; horizontal bar |
| Month | PivotTable5, U4:X7 | Status-specific sums; line chart |
| Status | PivotTable6, AA4:AB8 | Count of Order ID; single-ring doughnut |
| Payment | PivotTable4, AF4:AK7 | Count and value measures; stacked bar through helper |
| Customer | PivotTable9, AM4:AQ18 | Top shipped value, count and shipped units; helper-based rank |
| Product size | PivotTable14, AY4:BD7 | Counts, shipped units and status amounts; stacked bar |
| Product price | PivotTable19, BF4:BI53 | Average price, shipped quantity; scatter with linear trendline |
| Product weight | PivotTable28, BQ4:BS53 | Average weight, shipped quantity; scatter with linear trendline |

The Top 10 filters include ties: 11 subcategories and 13 products/customers in the unfiltered state. Ordinary charts use helper tables where a native PivotChart is unsuitable. See the customer-chart limitation in the QA notes.

## KPI and slicer architecture

Pivot_KPI on KPI_Development contains Order Status as the row field, Count of Order ID, and sums of the three status-specific order values. A selection in a connected slicer filters the pivot, and GETPIVOTDATA returns the corresponding measure.

Representative stored formulas:

```excel
=GETPIVOTDATA("Count of Order ID",$E$4)
=GETPIVOTDATA("Sum of Shipped Revenue",$E$4)
=IFERROR(GETPIVOTDATA("Count of Order ID",$E$4,"Order Status","Shipped"),0)
=IFERROR(B7/B2,0)
```

The last formula calculates the fulfilment rate from shipped orders divided by total orders. Without eligible orders, the saved workbook returns 0 through IFERROR; interpret that carefully because an empty selection has no mathematically defined rate.

Dashboard cards link to KPI_Development!B2, B3, B4, B5, B6 and B10. The six dashboard charts summarize month, status, top products, top customers, payment and size. Year-Month, Product Size and Payment Method each connect to all eleven pivots in the saved file.

The raw-source ID counts are distinct in this dataset, so Count of Order ID is equivalent to count of distinct orders here. This would not necessarily hold for a general order-line table.
