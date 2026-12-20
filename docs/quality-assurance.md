# Quality assurance and limitations

## Checks

- 48 source records, 15 original data fields. The 720 source data cells agree with the CSV after date parsing.
- 48 unique order IDs and customer IDs. All 48 recorded quantity × price checks return Valid.
- The six visible worksheets contain 1,058 stored formula cells; the feature-engineering formulas and KPI formulas have no cached Excel errors.
- The 11 PivotTables share one Table1 cache. The three slicers have all eleven connections each (33 total).
- All ten cached KPI values reconcile with independently calculated aggregates.

The inspection verified files and saved object metadata. A live Microsoft Excel click-through and refresh were not performed.

## Outstanding workbook repairs

**Unused source helper:** `AdventureWorks_Sales (2)!R2:R49` contains 48 `#VALUE!` errors from an invalid addition expression such as `=C:C+C5`. This helper is not part of the Table1 analysis. In a backup copy only, clear its contents or replace it with a deliberately defined validation check.

**Customer rank:** the actual chart series reads `EDA!AM21:AN33`. Rows `AM21:AN24` are blank, so the two customer chart objects omit the leading four customers. With all slicers clear, restore `=TEXT(AM5,"0")` in AM21 and `=AP5` in AN21, and fill both through row 33. Check that thirteen eligible customers appear and that helper values total 50,800. This repair has not been applied.

Fixed-range chart helpers can pick up shifted pivot rows or grand totals under filters. Verify every helper chart during live testing.

## Refresh test

Use a copy of the original workbook, not the read-only public aggregate file:

1. Clear every slicer, refresh all pivots and confirm totals of 48 orders and 147,800 order value.
2. Filter to February 2023; verify 16 orders, 21,300 shipped value, 15,200 pending value and 9,600 cancelled value.
3. Filter to March 2023; verify 32 orders, 48,500 shipped value, 31,900 pending value and 21,300 cancelled value.
4. Clear month, choose PayPal; verify 19 orders, 31,400 shipped value and zero cancelled order value.
5. Clear filters; verify the other slicer items and one combined selection. Check card and chart responses, labels, grand totals, and missing helper rows.
6. Save the corrected copy only after validation.

## Limitations

- A small training dataset covering two months is not representative of the complete business.
- All customers have only one observed order; repeat buying and long-term retention cannot be measured.
- Currency and weight units are unspecified. Business costs, delivery dates and true cancellation causes are missing.
- Shipment-status order values are not audited accounting revenue. Profit margin cannot be computed without cost data.
- Correlations and group differences do not prove causation.
- The original dataset's redistribution terms have not been established. The public repository contains only aggregates and a source-derived static summary, not customer-level records, the Excel workbook or private documentation.
