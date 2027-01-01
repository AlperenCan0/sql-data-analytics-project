# SQL Data Analytics

Exploratory and advanced analysis of a sales data warehouse in T-SQL, ending in two reporting views for customers and products.

It builds on the Gold layer of my [SQL Data Warehouse](https://github.com/AlperenCan0/sql-data-warehouse-project) project: a star schema with `fact_sales`, `dim_customers` and `dim_products`.

![Project roadmap](02_docs/Project%20Roadmap.png)

## Key Findings

The data covers 27,659 orders from 18,484 customers between December 2010 and January 2014, worth 29.4M in sales.

- **Bikes carry the business.** They bring in 96.5% of revenue; accessories and clothing share the rest.
- **Two countries lead.** The United States (31.2%) and Australia (30.9%) make up over 60% of sales.
- **2013 was the breakout year.** Sales reached 16.3M, 2.8 times the 2012 total.
- **A small group spends the most.** VIP customers are 9% of buyers but 36.7% of revenue.
- **Much of the catalog is idle.** 165 of the 295 products have no sales.

VIP means at least 12 months of order history and more than 5,000 in spending.

## Analyses

| Script | Question |
|---|---|
| [01](03_scripts/01_database_exploration.sql) – [04](03_scripts/04_measures_exploration.sql) | What is in the data: tables, dimensions, date ranges, key metrics? |
| [05 Magnitude](03_scripts/05_magnitude_analysis.sql) | How are customers, products and revenue distributed? |
| [06 Ranking](03_scripts/06_ranking_analysis.sql) | Which products and customers perform best and worst? |
| [07 Change over time](03_scripts/07_change_over_time_analysis.sql) | How do sales move by month and year? |
| [08 Cumulative](03_scripts/08_cumulative_analysis.sql) | How do running totals and moving averages develop? |
| [09 Performance](03_scripts/09_performance_analysis.sql) | How does each product compare with its average and the previous year? |
| [10 Part-to-whole](03_scripts/10_part_to_whole_analysis.sql) | How much does each category contribute? |
| [11 Segmentation](03_scripts/11_data_segmentation.sql) | Which cost ranges and customer segments exist? |
| [12 Customer report](03_scripts/12_report_customers.sql) | `gold.report_customers`: segment, recency, average order value, monthly spend |
| [13 Product report](03_scripts/13_report_products.sql) | `gold.report_products`: segment, recency, average order revenue, monthly revenue |

## Getting Started

Requires SQL Server 2022 or newer and a client such as SSMS.

1. Create the database in one of two ways:
   - Restore `01_datasets/DataWarehouseAnalytics.bak`.
   - Set the CSV paths in `03_scripts/00_init_database.sql` to your local `csv-files` folder and run it. **This drops any existing `DataWarehouseAnalytics` database.**
2. Run the scripts in `03_scripts` in order.

On a Mac, `00_setup/mac-docker` runs SQL Server in Docker.

## Structure

```
00_setup/      Setup guide and Docker files for Mac
01_datasets/   Database backup and CSV files
02_docs/       Roadmap and notes
03_scripts/    Database setup, analyses and reports
```

## License

[MIT](LICENSE)
