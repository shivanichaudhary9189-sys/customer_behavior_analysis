# Customer Behaviour Analysis

An end-to-end analysis of customer shopping behaviour using **Python, SQL (PostgreSQL) and Power BI**. The project cleans the raw data, answers 10 business questions with SQL, and presents the findings in an interactive dashboard.

> Personal learning project built on a public customer shopping dataset.

## Dashboard

![Dashboard](Dashboard.png)

## Dataset

- **Source:** Public customer shopping behaviour dataset
- **Size:** 3,900 rows, 18 columns
- **Key columns:** Age, Gender, Item Purchased, Category, Purchase Amount (USD), Review Rating, Subscription Status, Shipping Type, Discount Applied, Previous Purchases, Frequency of Purchases

## Tools Used

| Tool | Purpose |
|------|---------|
| Python (Pandas, SQLAlchemy) | Data cleaning, feature engineering, loading data into the database |
| PostgreSQL | Business analysis with SQL |
| Power BI | Interactive dashboard |

## Approach

1. **Data cleaning (Python)**
   - Explored the data with `info()`, `describe()` and null checks
   - Filled 37 missing Review Ratings using the median rating of each product category
   - Standardized column names (lowercase, underscores)
   - Dropped `promo_code_used` after confirming it was identical to `discount_applied`
2. **Feature engineering (Python)**
   - `age_group`: customers split into 4 groups (Young Adult, Adult, Middle-aged, Senior)
   - `purchase_frequency_days`: converted text frequencies such as "Weekly" or "Monthly" into number of days
3. **SQL analysis:** loaded the cleaned data into PostgreSQL and answered 10 business questions
4. **Dashboard (Power BI):** built visuals for revenue by category, sales and revenue by age group, subscription split, and slicers for gender, category, shipping type and subscription status

## Key Insights

- **Total revenue is about $233K** from 3,900 customers, with an average purchase of about $59.76.
- **Male customers drive most of the revenue** (about 68%, $157,890 vs $75,191), but they are also about 68% of customers. Average spend is nearly the same (Male $59.54, Female $60.25).
- **Subscribers do not spend more.** Average spend is $59.49 for subscribers and $59.87 for non-subscribers. Only about 27% of customers are subscribed, which suggests room to improve the subscription offer.
- **Clothing is the top category** (about 45% of revenue, $104,264), followed by Accessories. Outerwear is the lowest.
- **Most customers are loyal:** about 80% have more than 10 previous purchases.
- **Heavy discounting on some items:** Hat (50%), Sneakers (49.7%) and Coat (49.1%) have the highest share of purchases made with a discount.
- **Highest rated products:** Gloves (3.86), Sandals (3.84), Boots (3.82), Hat (3.80), Handbag (3.78). Ratings are close together.
- **Age groups contribute fairly evenly** to revenue, with Young Adults (18-31) slightly ahead.

## SQL Analysis

All queries are in [`customer_behavior_analysis.sql`](customer_behavior_analysis.sql). Questions answered:

1. Total revenue from Male vs Female customers
2. Discount customers who spent above the average purchase amount
3. Top 5 products by average review rating
4. Average purchase amount: Standard vs Express shipping
5. Subscribers vs non-subscribers: average spend and total revenue
6. Top 5 products by share of purchases with a discount
7. Customer segments (New, Returning, Loyal) based on previous purchases
8. Top 3 most purchased products within each category
9. Are repeat buyers more likely to subscribe?
10. Revenue contribution of each age group

Example:

```sql
-- Which 5 products have the highest percentage of purchases with discount applied?
select item_purchased,
round(100.0 * sum(case when discount_applied = 'Yes' then 1 else 0 end)/count(*),2) as discount_rate
from customer
group by item_purchased
order by discount_rate desc
limit 5;
```

## Repository Structure

```
customer-behaviour-analysis/
├── README.md
├── customer_shopping_behavior.csv
├── customer_shopping_behaviour_analysis.ipynb
├── customer_behavior_analysis.sql
├── customer.pbix
└── Dashboard.png
```

## How to Run

1. Run the notebook to clean the data and load it into a local PostgreSQL database (update the database credentials in the notebook with your own).
2. Run the queries in `customer_behavior_analysis.sql`.
3. Open `customer.pbix` in Power BI Desktop.
