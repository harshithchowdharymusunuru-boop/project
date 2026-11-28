# Project Report: BlinkIT Grocery Sales Analysis

## 1. Summary

Sales totals are driven mainly by how many items are listed, while average sales per record is similar across outlet groups. The data has 8,523 records, 1,559 items and 10 outlets, with total sales of 1,201,681 (currency not stated).

## 2. Data cleaning

| Issue | Extent | Treatment |
| --- | --- | --- |
| Mixed fat content labels | 5 labels for 2 values | Merged into Low Fat and Regular |
| Missing item weight | 1,463 rows in OUT019 and OUT027 | Filled from the same item; 4 rows used the item type median |
| Zero item visibility | 526 rows | Filled with the item's median |
| Conflicting outlet size | OUT010, OUT017, OUT045 show 3 sizes each | Kept as recorded and flagged |

Non-consumable items also carry a Low Fat label in the source; it was left unchanged.

## 3. Methodology

Summary tables and charts, correlation, share of variation explained (eta squared) and one-way ANOVA at the 5% level. Item type and fat content were tested using one row per item.

## 4. Products and categories

![Total sales by item type](../images/sales_by_item_type.png)

- The top five item types give 59.0% of sales.
- Item type totals follow record counts closely (correlation 0.997).
- Differences in average sales between item types are not statistically significant (p = 0.35).
- Low Fat items give 64.6% of sales, with almost the same average as Regular items.
- The top 20% of items give 36.5% of sales.

## 5. Outlets and locations

| Outlet type | Records | Total sales | Average |
| --- | --- | --- | --- |
| Supermarket Type1 | 5,577 | 787,550 | 141.2 |
| Grocery Store | 1,083 | 151,939 | 140.3 |
| Supermarket Type2 | 928 | 131,478 | 141.7 |
| Supermarket Type3 | 935 | 130,715 | 139.8 |

![Sales by outlet](../images/sales_by_outlet.png)

Outlet type (p = 0.88), location tier (p = 0.98) and size (p = 0.36) show no significant difference in average sales.

## 6. Performance drivers

| Factor | Variation in sales explained |
| --- | --- |
| Item identity | 99.97% |
| Item type | 1.25% |
| Outlet identity | 0.03% |

![Correlation](../images/correlation.png)

For 900 items sold in both formats, the median grocery-to-supermarket ratio is 0.9998. `Sales` may therefore reflect item price or value more than demand, and its definition should be confirmed.

## 7. Recommendations

| Action | How to measure |
| --- | --- |
| Confirm what Sales measures; add date, quantity, cost and margin | Fields in the next extract |
| Pilot a wider range in one grocery store | Added sales, margin and stock cost |
| Protect stock availability in the top five item types | Out-of-stock rate |
| Avoid choosing outlet size or location from this data alone | Revenue and cost per outlet |
| Test display changes before spending on visibility | Controlled trial |
| Fix data entry rules | Errors per extract |

## 8. Limitations and conclusion

There are no dates, quantities, costs or margins, outlet size conflicts for three outlets, and there are only 10 outlets. Within these limits, product range breadth is the clearest lever. Transaction-level data is needed for stronger conclusions.
