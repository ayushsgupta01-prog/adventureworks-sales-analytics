# AdventureWorks Sales Analytics | Microsoft Excel

An end-to-end Excel analytics project exploring sales performance, order fulfilment and customer/product patterns. The project uses a small bicycle-order dataset to demonstrate a complete analytical workflow: data preparation, exploratory data analysis (EDA), KPI development, and a slicer-connected dashboard.

![AdventureWorks sales analysis portfolio preview showing four KPIs, category sales, order status and monthly shipped order value](assets/project-showcase.png)

*Static portfolio summary reconstructed from the source data, not a screenshot of the interactive Excel dashboard.*

## Project overview

| Detail | Description |
| :--- | :--- |
| Dataset | 48 orders, 15 original fields, 48 distinct customers |
| Period | February–March 2023 |
| Business objective | Compare shipped, pending and cancelled order value; identify trends and fulfilment gaps |
| Tool | Microsoft Excel |
| Techniques | Data cleaning, validation, calculated columns, EDA, PivotTables, PivotCharts, helper ranges, GETPIVOTDATA and slicers |
| Deliverables | 10 EDA reports, 10 KPI calculations, 6 dashboard charts, 3 slicers, documented findings |
| Repository contents | Aggregate data, portfolio visual, methodology and quality-assurance notes |

## Business questions

- Which categories, subcategories and products account for the most shipped order value?
- How do shipped, pending and cancelled order values vary by month, payment method and size?
- What proportion of orders have been fulfilled, are processing or have been cancelled?
- Which customers have the highest shipped order value?
- Do product price and weight have a meaningful linear relationship with shipped quantity?

## Key performance indicators

| KPI | Verified result |
| :--- | ---: |
| Total orders | 48 |
| Total order value | 147,800 |
| Shipped order value | 69,800 |
| Pending order value | 47,100 |
| Cancelled order value | 30,900 |
| Shipped orders | 24 |
| Processing orders | 18 |
| Cancelled orders | 6 |
| Order fulfilment rate | 50.00% |
| Order cancellation rate | 12.50% |

All 48 orders reconcile: 24 shipped + 18 processing + 6 cancelled = 48. The three status-value measures sum to 147,800. The workbook calls shipped order value “Shipped Revenue”; this is a proxy based on shipment status, not verified accounting revenue. Currency is unspecified in the dataset.

## Analysis workflow

1. **Data preparation:** imported the CSV, normalized text with TRIM/CLEAN, validated types and quantities, reconciled price × quantity to order total.
2. **Feature engineering:** created date fields (year, month, month number, quarter, weekday, year-month) and four status-specific value/quantity fields.
3. **EDA:** built PivotTables and visualizations for categories, subcategories, products, months, order status, payment method, customers, sizes, price and weight.
4. **KPI development:** created a shared-source KPI PivotTable and extracted measures using GETPIVOTDATA and IFERROR.
5. **Dashboard:** linked six KPI cards, six charts, and three slicers (year-month, product size, payment method) to the analysis.
6. **Validation:** reconciled cached results to the source CSV; inspected saved PivotTables, chart ranges and slicer connections; documented remaining repairs and live tests.

Read the [workbook methodology](docs/workbook-methodology.md) for the sheet layout, formulas and EDA details. See [quality assurance and limitations](docs/quality-assurance.md) for the audit and refresh process.

## Key findings

| Finding | Interpretation or next action |
| :--- | :--- |
| Mountain Bikes contributed 30,400 in shipped value (43.55%). | The category leads shipped value within this dataset. |
| 18 processing orders account for 47,100 in pending order value. | Investigate the backlog and prioritise open orders. |
| 6 orders were cancelled (12.50% of orders), representing 30,900 (20.91% of total value). | Examine cancellation reasons and the value at risk. |
| Shipped value increased from 21,300 in February to 48,500 in March (+127.70%). | Record volume also doubled; a two-month sample does not establish sustained growth. |
| All six cancellations are associated with Credit Card orders and size M. | Investigate these segments; the associations do not establish causes. |

Product price and weight explained approximately 0.11% and 1.30% of variation in shipped quantity in separate simple linear fits. Neither showed a strong linear relationship in this small sample.

## Repository structure

```text
adventureworks-sales-analytics/
├── README.md
├── assets/
│   └── project-showcase.png
├── data/
│   └── aggregate_summary.csv
└── docs/
    ├── workbook-methodology.md
    └── quality-assurance.md
```

## Explore the project

1. Open the [aggregate results](data/aggregate_summary.csv) in Excel. Each dimension is a separate aggregation of the same 48 records; do not sum across dimensions.
2. Review the [methodology](docs/workbook-methodology.md) to reconstruct the formulas, PivotTable analyses and dashboard when an authorised copy of the source data is available.
3. Use the [quality-assurance notes](docs/quality-assurance.md) to verify the totals and understand the current workbook issues.

The public preview intentionally contains aggregate results rather than the row-level CSV, original workbook, or personal study handbook. The original dataset's redistribution terms have not been established. The Excel workbook also has two documented outstanding helper repairs. The public release makes no claim that those repairs or live slicer tests have been completed.

## Skills demonstrated

Microsoft Excel · Data cleaning · Data validation · Feature engineering · PivotTables · PivotCharts · Exploratory data analysis · KPI development · Data visualization · Interactive dashboards · GETPIVOTDATA · Analytical documentation · Quality assurance

## About this project

Independent learning and portfolio project by Ayush Gupta. It is not an official Microsoft AdventureWorks report, and the provided training dataset is not asserted to be the complete official AdventureWorks database.
