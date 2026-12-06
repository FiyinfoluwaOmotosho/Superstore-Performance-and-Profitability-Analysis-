# Superstore-Performance-and-Profitability-Analysis

## Project overview

This project looks at where a US retail store makes money and where it loses it. The data is the Sample Superstore dataset from Kaggle: 9,994 order lines from January 2014 to December 2017, covering 793 customers, 49 states, four regions and three product categories.

We cleaned the data in Excel, wrote the measures in DAX, and built one interactive Power BI dashboard with filters for year, region and category.

Over the four years the store made $2.30M in revenue and $286.4K in profit, a margin of 12.47%. Two things hold the profit back. Sales discounted by more than 20% lose money overall, and Furniture earns a margin of only 2.5%, compared with about 17% for Technology and Office Supplies.

## Business problem

The store sells technology, office supplies and furniture across four US regions. It needs to know where its money comes from and where it is being lost. Using four years of order data, I set out to answer these questions:

- How much revenue and profit did the store make, and what is its overall profit margin?
- Which product categories and sub-categories bring in the most revenue and profit?
- Which regions and states sell the most, and how fast are orders shipped in each region?
- Who are the store's customers, and which segment is the largest?
- How do sales change from month to month, and when are the busiest periods?

## Dataset

The data comes from Kaggle [Site](https://www.kaggle.com/). It is the Superstore dataset, with 21 columns and 9,994 rows of orders placed between 2014 and 2017. Each row is one product line in an order, with the order and ship dates, customer, segment, location, product, revenue, quantity, discount and profit.

## Data preparation

Before analysing it, I prepared the data in Excel:

1. Checked for missing values. There were none.
2. Checked for duplicate rows. There were none.
3. Converted Order Date and Ship Date from General format to Date format.
4. Created a Shipping Time column from the two dates, showing how many days each order took to ship.
5. Added a Profit Margin column (Profit divided by Revenue) for each row.
6. Converted the cleaned data into an Excel table.

## Data Preview
<img width="3200" height="1800" alt="Screenshot 2026-12-01 193857" src="https://github.com/user-attachments/assets/9d0ebb65-0c60-4d50-9c6a-7b72728b67b1" />
