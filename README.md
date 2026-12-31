# Pandas GroupBy Sales Summary

A small Python and Pandas project that summarises sales by product category — total revenue, number of orders, and average order value — using `groupby()` and `agg()`.

## Problem

A raw orders table has one row per order. For reporting, the useful question is usually at category level:

- Which category earns the most revenue?
- How many orders does each category get?
- What is the average order value in each category?

## Sample data

The data below is sample data created only for this example. It is not real company data.

| order_id | category    | amount |
|----------|-------------|--------|
| 101      | Electronics | 15000  |
| 102      | Clothing    | 1200   |
| 103      | Electronics | 8000   |
| 104      | Grocery     | 650    |
| 105      | Clothing    | 1800   |
| 106      | Grocery     | 900    |
| 107      | Electronics | 22000  |
| 108      | Clothing    | 950    |

## Code

```python
import pandas as pd

orders = pd.DataFrame({
    "order_id": [101, 102, 103, 104, 105, 106, 107, 108],
    "category": [
        "Electronics", "Clothing", "Electronics", "Grocery",
        "Clothing", "Grocery", "Electronics", "Clothing",
    ],
    "amount": [15000, 1200, 8000, 650, 1800, 900, 22000, 950],
})

summary = (
    orders.groupby("category")
    .agg(
        total_revenue=("amount", "sum"),
        total_orders=("order_id", "count"),
        avg_order_value=("amount", "mean"),
    )
    .round(2)
    .sort_values("total_revenue", ascending=False)
    .reset_index()
)

print(summary)
```

## Output

```text
      category  total_revenue  total_orders  avg_order_value
0  Electronics          45000             3         15000.00
1     Clothing           3950             3          1316.67
2      Grocery           1550             2           775.00
```

## How it works

1. `groupby("category")` splits the rows into one group per category.
2. `agg()` applies a different calculation to each column in one step: `sum` for revenue, `count` for orders, and `mean` for average order value.
3. Naming each result inside `agg()`, like `total_revenue=("amount", "sum")`, gives clean column names directly.
4. `sort_values()` puts the highest-revenue category first, and `reset_index()` turns the category back into a normal column for reporting or export.

## Key takeaway

`groupby()` with named aggregation in `agg()` replaces several separate calculations with one readable step, and it is the Pandas equivalent of SQL's `GROUP BY` with `SUM`, `COUNT`, and `AVG`.
