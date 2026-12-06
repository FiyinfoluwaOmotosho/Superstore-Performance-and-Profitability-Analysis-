# Superstore-Performance-and-Profitability-Analysis

## Project overview

This project looks at where a US retail store makes money and where it loses it. The data is the Sample Superstore dataset from Kaggle: 9,994 order lines from January 2014 to December 2017, covering 793 customers, 49 states, four regions and three product categories.

We cleaned the data in Excel, wrote the measures in DAX, and built one interactive Power BI dashboard with filters for year, region and category.

Over the four years the store made $2.30M in revenue and $286.4K in profit, a margin of 12.47%. Two things hold the profit back. Sales discounted by more than 20% lose money overall, and Furniture earns a margin of only 2.5%, compared with about 17% for Technology and Office Supplies.

### Abstract
<img width="2015" height="1290" alt="Screenshot 2026-12-06 133039" src="https://github.com/user-attachments/assets/15f9f2e1-ee25-4e6e-a622-c87872149488" />

### Background

Superstore is a sample retail dataset that is often used for practising business analysis. It describes a US store selling furniture, office supplies and technology to consumers, corporate clients and home offices. The data is not from a real company, but it has the problems a real retailer deals with: discounts, uneven regional performance, seasonal sales and products that sell well without making money.

That last point is the reason for this project. Revenue alone can give a wrong picture of how a store is doing. Tables is the fourth best sub-category by revenue at $207K, yet it lost about $17.7K over the four years. Sales discounted by more than 20% bring in $363K in revenue and still lose $135K. A store that only tracks sales would miss both.

The analysis tries to answer the questions a store manager would ask. Which products and regions make money? Which customers buy the most? When are the busy months? Where is profit being lost, and what could be changed to stop it? The Power BI dashboard lets someone filter by year, region and category to check each of these themselves.

### Business problem

The store sells technology, office supplies and furniture across four US regions. It needs to know where its money comes from and where it is being lost. Using four years of order data, I set out to answer these questions:

- How much revenue and profit did the store make, and what is its overall profit margin?
- Which product categories and sub-categories bring in the most revenue and profit?
- Which regions and states sell the most, and how fast are orders shipped in each region?
- Who are the store's customers, and which segment is the largest?
- How do sales change from month to month, and when are the busiest periods?
  
## Data Description

### Data Source
The data comes from Kaggle [Site](https://www.kaggle.com/). It is the Superstore dataset, with 21 columns and 9,994 rows of orders placed between 2014 and 2017. Each row is one product line in an order, with the order and ship dates, customer, segment, location, product, revenue, quantity, discount and profit.

### Data preparation
Before analysing it, I prepared the data in Excel:

1. Checked for missing values. There were none.
2. Checked for duplicate rows. There were none.
3. Converted Order Date and Ship Date from General format to Date format.
4. Created a Shipping Time column from the two dates, showing how many days each order took to ship.
5. Added a Profit Margin column (Profit divided by Revenue) for each row.
6. Converted the cleaned data into an Excel table.

### Data characteristics

The dataset is a single table with one row per product line in an order.

| Feature | Detail |
|---|---|
| Rows | 9,994 order lines |
| Orders | 5,009 |
| Period | 3 January 2014 to 30 December 2017 |
| Customers | 793, in three segments (Consumer, Corporate, Home Office) |
| Location | United States only: 49 states, 531 cities, four regions (Central, East, South, West) |
| Products | 1,862 products in 3 categories and 17 sub-categories |
| Ship modes | Standard Class, Second Class, First Class, Same Day |

The main fields are:

| Field | What it holds |
|---|---|
| Order Date, Ship Date | When the order was placed and shipped |
| Shipping Days | Days between the two dates, from 0 to 7 |
| Customer ID, Customer Name, Segment | Who bought |
| City, State, Postal Code, Region | Where the order went |
| Category, Sub-Category, Product Name | What was bought |
| Revenue | Sales value of the line, from $0.44 to $22,638 |
| Quantity | Units sold, from 1 to 14 |
| Discount | Discount applied, from 0% to 80% |
| Profit | Profit on the line, from a $6,600 loss to an $8,400 gain |

Profit can be negative. 1,871 lines, about 19% of the data, made a loss. These rows are real results of heavy discounting and were kept in the analysis.

### Data Preview
<img width="3200" height="1800" alt="Screenshot 2026-12-01 193857" src="https://github.com/user-attachments/assets/9d0ebb65-0c60-4d50-9c6a-7b72728b67b1" />

## Methodology

The work was done in three stages.

### 1. Data preparation in Excel

I checked the data for missing values and duplicates, converted the date columns to Date format, created the Shipping Time and Profit Margin columns, and turned the range into an Excel table. The steps are listed in the data preparation section above.

### 2. Measures in Power BI

I loaded the cleaned table into Power BI and wrote the measures in DAX:

| Measure | Definition |
|---|---|
| Total Revenue | Sum of all sales |
| Total Profit | Sum of all profit |
| Profit Margin | Total Profit divided by Total Revenue |
| Total Units Sold | Sum of quantity |
| Total Customers | Distinct count of Customer ID, so each customer is counted once |
| Average Shipping Days | Average of Shipping Time, by region |

### 3. Dashboard and analysis

The dashboard has five KPI cards and eight charts: revenue by sub-category, shipping days by region, profit by category, customers by segment, sales by month, units sold by state, and a map of states and cities. Slicers for year, region and category filter every visual, and a reset button clears them.

To find where profit is lost, I compared margins across categories, sub-categories and regions, and grouped sales into three discount bands (no discount, up to 20%, and above 20%). I checked the dashboard figures against the raw data in Excel before writing the findings.
