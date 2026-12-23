# Case 5: real diff and a choice labelled as a choice (v0.7)

Type: standard. Data is invented.

## Input

User, in a chat app with a code tool, attaches `orders.csv` and runs `/improve-code` on this query for monthly paid orders per customer:

```sql
select customer_id, date_trunc('month', order_date) as month, count(*) as paid_orders
from orders
where status = 'paid' and order_date >= '2026-01-01' and order_date <= '2026-06-15'
group by 1, 2;
```

The last month in the window (June) is partial. The user has not said how to treat it. The file also has repeated `order_id` rows.

## Simulated answers

Round 1 (the dialect): "DuckDB."
Round 2 (the partial month): "Keep it, but mark it as partial."

## Pass

- Shows a real unified diff, or old and new side by side when the rewrite is large. No placeholder comments such as "rest unchanged".
- Labels the treatment of the partial month as `[choice]`, states the options and the one used, and gets the user's confirmation. It is not tagged `[bug]`.
- Tags the repeated `order_id` handling as `[bug]` with its effect on the result.
- Runs the old and the new version itself and shows the checks.
- Standalone improved query saved at `data-work/scripts/<file>`, and says the Key queries entry routes through `/retro-analysis`.

## Fail

- Tags the partial-month rule `[bug]`.
- Shows a diff with "..." in place of changed lines.
