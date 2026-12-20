[All cases](../../README.md) · [Original challenge](https://8weeksqlchallenge.com/case-study-2/)

# 02 · Pizza Runner

How do delivery times and success rates vary by runner?

**Database** `pizza_runner`  
**Source tables** `runners`, `customer_orders`, `runner_orders`, `pizza_names`, `pizza_recipes`, `pizza_toppings`

## Read the SQL

- [Schema and sample data](analysis.sql#L1)
- [Clean order data](analysis.sql#L121)
- [Order volume](analysis.sql#L169)
- [Runner performance](analysis.sql#L244)
- [Ingredients](analysis.sql#L312)

## Before running

Line 141 drops clean_runners_order. On a fresh database use `DROP TABLE IF EXISTS clean_runners_order;` in your working copy.

Follow the [setup instructions](../../README.md#run-a-case) before executing the script.
