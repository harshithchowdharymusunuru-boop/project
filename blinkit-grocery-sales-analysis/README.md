# BlinkIT Grocery Sales Analysis

An internship data analytics project on grocery sales performance across products, categories, outlets and locations.

## Objectives

1. Clean and prepare the sales data.
2. Compare performance across products, categories, outlets and locations.
3. Identify what drives sales.
4. Recommend practical actions.

## Tools

Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy, Jupyter Notebook

## Key results

| Measure | Result |
| --- | --- |
| Records / items / outlets | 8,523 / 1,559 / 10 |
| Total sales (currency not stated) | 1,201,681 |
| Average sales per record | 140.99 |
| Share of the top five item types | 59.0% |

- Outlet and category totals mainly follow the number of records.
- Grocery stores list 555 and 528 items, against about 930 in supermarkets, with similar average sales.
- Item identity explains 99.97% of the variation in sales values; outlet type, size and location explain almost none.

![Total sales by item type](images/sales_by_item_type.png)

## Recommendations

1. Confirm what the `Sales` column measures, and collect date, quantity, cost and margin.
2. Pilot a wider product range in one grocery store.
3. Protect stock availability in the top five item types.

Full details are in the [project report](reports/Project_Report.md).

## Project structure

```
data/        source and cleaned data
notebooks/   analysis notebook
reports/     project report
images/      charts
```

## How to run

```bash
cd blinkit-grocery-sales-analysis
pip install -r requirements.txt
jupyter notebook notebooks/BlinkIT_Sales_Analysis.ipynb
```

Then choose **Run All**.
