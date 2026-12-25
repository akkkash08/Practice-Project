# Customer Behavior Analysis (SQL + Tableau)

This project studies the shopping behavior of 3,900 customers. SQL answers 10 business questions, a Tableau dashboard shows the main trends, and the findings lead to business recommendations.

![Customer Behavior Dashboard](Dashboard Image.png)

## Objective

Understand who buys, what they buy and where revenue can grow, looking at age, gender, product category, season, shipping, discounts, subscriptions and purchase history.

## Tools and skills

- **SQL (MySQL):** aggregations, subqueries, CTEs, `CASE` expressions and window functions
- **Tableau:** KPI cards, bar and pie charts, and filters for gender, category and shipping type

## Dataset

`cleaned_data.csv` holds 3,900 customer records. The analysis uses gender, age group, category, item purchased, purchase amount, review rating, season, shipping type, discount applied, subscription status and previous purchases.

## Business questions

| # | Question | SQL used |
|---|---|---|
| 1 | How much revenue comes from male and female customers? | `SUM`, `GROUP BY` |
| 2 | Who used a discount but still spent above the average? | Subquery |
| 3 | Which 5 products have the highest average rating? | `AVG`, `ORDER BY`, `LIMIT` |
| 4 | How does average spend differ between Standard and Express shipping? | `IN`, `AVG` |
| 5 | Do subscribers spend more than non-subscribers? | `COUNT`, `SUM`, `AVG` |
| 6 | Which 5 products are most often bought with a discount? | CTE, conditional `SUM` |
| 7 | How many customers are New (1 previous purchase), Returning (2–25) or Loyal (26+)? | CTE, `CASE` |
| 8 | What are the top 3 products in each category? | CTE, `ROW_NUMBER()` |
| 9 | Do repeat buyers (more than 5 previous purchases) subscribe? | `WHERE`, `COUNT` |
| 10 | How much revenue does each age group contribute? | `SUM`, `GROUP BY` |

## Key metrics

| Customers | Revenue | Avg. purchase | Avg. rating | Subscribers |
|---|---|---|---|---|
| 3,900 | 233,081 | 59.76 | 4 (rounded) | 27% |

## Key insights

- **Clothing leads.** It brings about 104K (45%) of revenue, followed by Accessories at 74K (32%), Footwear at 36K (15%) and Outerwear at 19K (8%).
- **Order volume drives the gap.** The average purchase is similar in every category (about 57–60). Clothing earns more because it gets about 1,740 orders, while Outerwear gets about 320.
- **Most customers don't subscribe.** 73%, or about 2,850 customers, have no subscription.
- **Age groups are close.** The youngest group leads with about 62K in revenue, and the other three fall between 56K and 59K.
- **Seasons are fairly even.** Fall is highest (about 60K) and Summer lowest (about 56K), a gap of roughly 7%.

## Business recommendations

| Recommendation | Why | What to track |
|---|---|---|
| Offer non-subscribers, starting with repeat buyers, a joining perk such as free shipping | 73% of customers are not subscribed | Subscription rate and repeat purchases against a control group |
| Bundle accessories with clothing and keep best sellers in stock | The two categories bring about 76% of revenue | Average purchase amount and stock-outs |
| Review the range, pricing and promotion timing of Outerwear and Footwear | They bring about 8% and 15% of revenue | Orders per category in each season |
| Test a Summer campaign | Summer is the weakest season | Summer orders and revenue |
| Give Loyal customers rewards and Returning customers a reason to come back | Purchase history (Q7) shows who is already engaged | Customers moving from Returning to Loyal |
| Reduce discounts gradually on the most discount-heavy products (Q6) | Some of these sales might happen without a discount | Orders and revenue per product, before and after |

These recommendations come from descriptive analysis, so test each one on a small scale before a full rollout.

## Repository structure

- `README.md`: project overview
- `queries.sql`: analysis queries
- `cleaned_data.csv`: cleaned dataset
- `customer_behavior_dashboard.twbx`: Tableau workbook
- `Dashboard_Image.png`: dashboard preview

## How to run

1. In MySQL, create a database named `P1customer_behavior` and import `cleaned_data.csv` as a table named `sales`.
2. Run `queries.sql`.
3. Open the workbook in Tableau to explore the dashboard.
