# Credit Card Customer & Transaction Analysis 

A two-page Power BI dashboard covering revenue, customer segments, card usage and delinquency.

## Project workflow

`CSV files → PostgreSQL → Power BI → refresh with new data`

1. **Data loading:** created tables in PostgreSQL and loaded the CSV files into them.
2. **EDA and preprocessing:** explored and prepared the data.
3. **Connection:** imported the data into Power BI from PostgreSQL.
4. **Modelling:** data modelling in Power BI and used DAX to create new columns and measures.
5. **Dashboards:** built the customer analysis and transaction report pages.
6. **Refresh:** added new data to PostgreSQL and refreshed the dashboards, so the same pipeline handles updates without rebuilding the reports.

## Calculated columns and measures

| Name | Purpose |
|---|---|
| Age group | Groups customers into age bands (20-30 to 60+) |
| Income group | Segments customers into Low, Mid and High income |
| Revenue | Revenue figure used across both dashboards |
| WoW revenue % | Tracks the week-over-week percentage change in revenue |

## Dashboard preview

### Customer analysis
![Customer analysis](customer_analysis.png)

### Transaction report
![Transaction report](transaction_report.png)

## Headline KPIs

| Metric | Value |
|---|---|
| Revenue | 10.98M |
| Interest earned | 7.98M (about 73% of revenue) |
| Customers | 10,293 |
| Total customer income | 588M |
| Transaction count | 667K |
| Transaction amount | 45.5M |
| Satisfaction score | 3.19 |
| Delinquency rate | 6.06% |

## Key insights

### Revenue and cards
- **Blue cards drive the business**, with about 85% of revenue. Silver adds 9%, Gold 4% and Platinum under 2%.
- **Quarterly revenue is stable**, moving from 2.71M in Q1 to 2.80M in Q4, with a small dip in Q2 (2.69M).
- **Bills are the top spending category** (2.8M), followed by Entertainment (2.0M) and Fuel (1.9M). Travel is lowest (1.0M).
- **Swipe accounts for 65% of revenue**, Chip for 29% and Online for only 6%.

### Customers
- **Ages 40–60 contribute about three quarters of revenue**, led by the 40–50 group.
- **Women are 58% of customers, but revenue is split roughly evenly**, so men generate more revenue per customer.
- **High-income customers are the largest income segment** (about 4.5M). Men dominate it, while the Low segment is almost entirely women.
- **Businessmen are the most valuable job group**: about 19% of customers and 29% of revenue (about 1,630 per customer).
- **Self-employed is the largest job group** (2,628) but has the lowest revenue per customer (about 720).
- **53% of customers have 2 or 3 dependents.**

### Geography
- **Texas, California and New York each contribute about 2.5M**, together around 68% of revenue.

## Recommendations
1. Reduce reliance on Blue cards by testing upgrade offers to Silver and Gold for high-spending customers.
2. Encourage online usage with targeted rewards, especially on bill payments.
3. Grow engagement among self-employed customers and those under 40.
4. Monitor delinquency by segment to find where the 6.06% is concentrated.
5. Focus retention on the three largest states and test growth campaigns in Florida and New Jersey.

## Tools
- PostgreSQL (storage, EDA and preprocessing)
- Power BI and DAX (modelling and visualisation)
