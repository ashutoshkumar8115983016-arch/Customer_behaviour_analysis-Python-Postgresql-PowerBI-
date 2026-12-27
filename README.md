# Customer Shopping Behaviour Analysis

An end-to-end data analysis project using **Python, PostgreSQL and Power BI** on a dataset of 3,900 customer purchases. It was built as a guided (tutorial-based) project to practise the complete workflow, from raw CSV to dashboard.

![Power BI Dashboard](PowerBI/PowerBI.png)

## Workflow

`CSV` → `Python (cleaning)` → `PostgreSQL (analysis)` → `Power BI (dashboard)`

## Tools

- **Python:** pandas, SQLAlchemy, psycopg2
- **Database:** PostgreSQL
- **Visualisation:** Power BI

## Data Preparation (Python)

- Explored the data (3,900 rows, 18 columns)
- Filled 37 missing review ratings with the median rating of each category
- Standardised column names to snake_case
- Created `age_group` using age quartiles
- Converted purchase frequency labels into number of days
- Removed the redundant `promo_code_used` column
- Loaded the cleaned data into PostgreSQL

## Business Questions (SQL)

1. How much revenue comes from male and female customers?
2. Which customers used a discount and still spent more than the average?
3. Which 5 products have the highest average review rating?
4. How does average spend differ between Standard and Express shipping?
5. How do subscribers and non-subscribers compare on spend and revenue?
6. Which 5 products are most often bought with a discount?
7. How many customers are New, Returning or Loyal?
8. What are the top 3 products in each category?
9. Among customers with more than 5 previous purchases, how many subscribe?
10. How much revenue does each age group contribute?

## Dashboard Highlights

| Metric | Value |
|---|---|
| Total customers | 3,900 |
| Total revenue | $233,081 |
| Average purchase amount | $59.76 |
| Average review rating | 3.75 |

- **Clothing** is the top category ($104,264), followed by Accessories ($74,200).
- **Male customers** contribute 67.74% of revenue.
- Only **27%** of customers are subscribers.
- **Young adults** generate the most revenue (about $62K).

## Repository Structure

| Folder | Contents |
|---|---|
| [`Python`](Python) | Jupyter notebook and its PDF copy |
| [`SQL`](SQL) | Analysis queries |
| [`PowerBI`](PowerBI) | Dashboard file and screenshot |

## How to Run

1. Install the libraries: `pip install pandas numpy sqlalchemy psycopg2-binary`
2. Create a PostgreSQL database named `Customer_view`.
3. Place `customer_shopping_behavior_.csv` in the `Python` folder.
4. Run the notebook and enter your PostgreSQL password when asked.
5. Run the queries from the `SQL` folder.
6. Open the dashboard file in Power BI Desktop.
