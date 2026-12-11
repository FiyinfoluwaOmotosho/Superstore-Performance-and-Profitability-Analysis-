# Superstore-Performance-and-Profitability-Analysis

## Project overview

This project looks at where a US retail store makes money and where it loses it. The data is the Sample Superstore dataset from Kaggle: 9,994 order lines from January 2014 to December 2017, covering 793 customers, 49 states, four regions and three product categories.

We cleaned the data in Excel, wrote the measures in DAX, and built one interactive Power BI dashboard with filters for year, region and category.

Over the four years the store made $2.30M in revenue and $286.4K in profit, a margin of 12.47%. Two things hold the profit back. Sales discounted by more than 20% lose money overall, and Furniture earns a margin of only 2.5%, compared with about 17% for Technology and Office Supplies.

### Abstract
<img width="2002" height="1237" alt="image" src="https://github.com/user-attachments/assets/4dc73845-aa58-4ca3-ad10-82c0a8f551a6" />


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


## Analysis and logic

Each chart below is built from the cleaned data and responds to the slicers.

### Top 10 revenue by sub-category

Revenue is summed for each of the 17 sub-categories and the top 10 are ranked. Phones ($330K) and Chairs ($328K) lead, but Chairs earn a margin of 8.1% against 13.5% for Phones, so similar sales do not mean similar value.

<img width="512" height="267" alt="image" src="https://github.com/user-attachments/assets/a22b691b-6ee0-4466-ada9-7d5c9dfeddd7" />


### Profit by sub-category

Profit is summed for each sub-category and sorted from the lowest up. Tables lose $17.7K, Bookcases $3.5K and Supplies $1.2K, even though Tables are the fourth best sub-category by revenue.

<img width="584" height="269" alt="Screenshot 2026-12-11 150011" src="https://github.com/user-attachments/assets/2a6bcc56-2178-4fc0-9906-c01fef09d433" />



### Profit by category

Each category's profit is shown as a share of the $286.4K total. Technology gives 51% and Office Supplies 43%, while Furniture gives only 6% despite selling more than Office Supplies. Its margin is 2.5%, against about 17% for the other two.

<img width="502" height="270" alt="image" src="https://github.com/user-attachments/assets/5786fd03-79d5-47a3-9afa-de3047c7670b" />


### Total customers by segment

Customers are counted once each, using a distinct count of Customer ID. Of the 793 customers, 52% are Consumer, 30% Corporate and 19% Home Office, but Home Office has the best margin at 14.0% against 11.5% for Consumer.

<img width="520" height="260" alt="image" src="https://github.com/user-attachments/assets/a7813dee-aa92-4e0f-a49f-1cdb6fe9bd90" />


### Sales by month

Revenue is grouped by calendar month with all four years added together, so the chart shows the usual seasonal pattern. September to December bring in 51.6% of revenue, November is the highest month at $352K and February the lowest at $60K.

<img width="1040" height="362" alt="image" src="https://github.com/user-attachments/assets/2bf7ddf3-e958-4997-b79f-aa40445f0588" />


### Top 10 units sold by state

Quantity is summed for each state. California (7.7K), New York (4.2K) and Texas (3.7K) lead, but six of the ten states lose money, with Texas the worst at -$25.7K.

<img width="602" height="345" alt="image" src="https://github.com/user-attachments/assets/72982fbc-cf45-4496-9b1a-c68927b3ccd4" />


### State and city map

The map shows the same order data by location and can be filtered like the other charts.

<img width="600" height="415" alt="image" src="https://github.com/user-attachments/assets/99f0953d-d7ec-426f-803e-7cd3c7f50b27" />


### Average shipping days by region

Shipping time is the ship date minus the order date, averaged for each region, to compare delivery speed across the country.

<img width="522" height="277" alt="image" src="https://github.com/user-attachments/assets/3bc8f5c9-00f6-489a-ba65-6bc27c5a9cb8" />

### Key observations

1. Heavy discounts lose money. Orders discounted by more than 20% brought in $363K in revenue and lost $135K, a margin of -37.3%. Orders with no discount earn 29.5% and those discounted up to 20% earn 11.9%, so the loss starts once the discount goes past 20%.

2. Furniture sells a lot and earns very little. It has the second highest revenue of the three categories at $742K, but its margin is only 2.5% and it gives 6% of total profit. Within it, Tables lose $17.7K and Bookcases lose $3.5K.

3. High sales volume does not mean profit. Six of the ten states with the most units sold lose money overall, led by Texas at -$25.7K. California and New York sell the most and both make a profit, at $76.4K and $74.0K.

## Insights

1. Discounting costs the store more than any weak product does. Orders discounted by more than 20% are 14% of all order lines, but they lost $135K. Without them, total profit would be $421.8K instead of $286.4K, and the margin would be 21.8% instead of 12.47%. Those orders cancel out nearly a third of the profit the rest of the business makes.

2. Furniture's low margin comes from discounting. 26% of Furniture revenue was sold at discounts above 20%, against 5.5% for Office Supplies and 15% for Technology. Those orders lost $54.5K. Without them, Furniture would earn a margin of 13.3%. Tables show it most clearly: 43.5% of their revenue was heavily discounted and lost $30.7K, while the other Tables orders made $13.0K.

3. The Central region has a discount problem, not a demand problem. Its average discount is 24.0%, against 10.9% in the West. A quarter of Central revenue (25.8%) came from orders discounted by more than 20%, compared with 2.4% in the West. This is the likely reason for the margin gap of 7.9% in Central against 14.9% in the West.

4. Binders are a profitable product that discounting turns into a weaker one. Their average discount is 37.2%, the highest of any sub-category. Heavily discounted Binders orders lost $38.5K, while the rest earn a margin of 41.1%.

5. Half the year's revenue comes in four months. September to December bring in 51.6% of sales, so stock and cash need to be ready for the second half of the year, and the quiet months from January to August are when the store has room to plan.

# Recommendation And Conclusion

## Recommendations

1. Cap discounts at 20% and ask for approval above that. Orders discounted by more than 20% have a margin of -37.3%, so every sale in that band costs the store money. Some of those customers might not buy without the discount, but the store would still make more profit by losing them.

2. Stop heavy discounting on Tables and Bookcases, or raise their prices. Tables earn 11.1% and Bookcases 8.8% on the orders that are not heavily discounted, so both can make money at a normal price. Heavy discounts are what turn them into losses.

3. Review how discounts are given in the Central region. Its average discount of 24.0% is more than double the West's 10.9%, and the West earns twice the margin. Bringing Central closer to West practice is the quickest way to improve the lowest margin of the four regions.

4. Lower the discounts on Binders. They earn 41.1% when sold at a normal price, and the average discount of 37.2% is what costs the store $38.5K.

6. Look at the discounts in Texas, Ohio, Pennsylvania and Illinois before pushing sales there. Each is in the top 10 by units sold and each loses money, so selling more in them without a change in pricing would add to the loss.

7. Plan stock and cash for September to December, when 51.6% of the revenue arrives, and use the slower months from January to August to prepare.

## Conclusion

The store grew from $484K in revenue in 2014 to $733K in 2017 and ended the period with a margin of 12.47%. The data points to one main reason the margin is not higher: orders discounted by more than 20%. They make up 14% of order lines and lost $135K, which accounts for the weak results in Furniture, Tables and the Central region. Without them the margin would have been 21.8%.

The products, customers and regions are not the problem. Technology and Office Supplies earn about 17%, and most sub-categories make money at normal prices. Discounting is the one thing the store can change quickly, and it is where the first changes should be made.

## Author

Omotosho Fiyinfoluwa, final-year Computer Science student at Adeleke University, Ede, Osun State, Nigeria.

LinkedIn: [Omotosho Fiyinfoluwa ](https://www.linkedin.com/in/fiyin-foluwa-omotosho-a08a0544a/)
