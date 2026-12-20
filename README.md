# 8 Week SQL Challenge

My MySQL work on [Danny Ma’s 8 Week SQL Challenge](https://8weeksqlchallenge.com/). Five of the eight cases are represented here. Each guide links directly to the analysis so you can skip the sample data.

| Case | Business question | Jump to SQL |
| --- | --- | --- |
| [01 · Danny's Diner](case-studies/01-dannys-diner/) | Which purchases came just before and after a customer joined? | [Spending and visits](case-studies/01-dannys-diner/analysis.sql#L63) |
| [02 · Pizza Runner](case-studies/02-pizza-runner/) | How do delivery times and success rates vary by runner? | [Clean order data](case-studies/02-pizza-runner/analysis.sql#L121) |
| [03 · Foodie-Fi](case-studies/03-foodie-fi/) | What happens when a customer's trial ends? | [Customers and trials](case-studies/03-foodie-fi/analysis.sql#L2693) |
| [04 · Data Bank](case-studies/04-data-bank/) | How often do customers move between nodes, and how do they transact? | [Node allocation](case-studies/04-data-bank/analysis.sql#L9410) |
| [05 · Data Mart](case-studies/05-data-mart/) | How do sales vary by channel and customer segment? | [Clean weekly sales](case-studies/05-data-mart/analysis.sql#L17137) |

## Run a case

1. Use a disposable MySQL 8 environment with permission to create databases. Some scripts drop tables. Never use a server containing valuable data.
2. Open a case above and load its `analysis.sql` into MySQL Workbench. Read the case notes first, especially for Danny’s Diner and Pizza Runner.
3. Execute the setup statements in order through the sample inserts. Run any cleaning steps next, then execute individual questions in the same session. Start with a fresh database for each rerun.

## Work in progress

Data Bank still has unanswered questions on percentiles and balances. Data Mart has an open question on missing weeks. Query results have not been independently verified.

## Adding a case

Use `case-studies/NN-short-name/` with a two-digit case number. Include `README.md` for the question, tables, query links and limitations, plus `analysis.sql` for setup and queries. Refresh line links after editing SQL.

[File moves and change history](CHANGELOG.md)
