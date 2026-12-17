Retail Sales Data Cleaning & Exploratory Analysis (PostgreSQL)

An end-to-end SQL data analytics project analyzing 2,000 retail point-of-sale transactions (2022–2023) across Clothing, Beauty, and Electronics to audit data quality, uncover demographic buying habits, rank top-performing customers, and evaluate store shift demand using PostgreSQL.

📌 Project Overview & Business Objective

Retail operations teams rely on clean transactional records to optimize inventory allocation, schedule store staff across peak shifts, and tailor promotions to core customer demographics. This project transforms raw transactional logs (retail_sales.csv) into actionable merchandising and operational insights by:
• Building a structured PostgreSQL table schema and removing incomplete transactional records
• Measuring category-level revenue contribution and high-value order frequency (> $1,000)
• Profiling customer demographics (gender split across categories and average buyer age)
• Identifying peak revenue months per year and order volume across store shifts (Morning, Afternoon, Evening)

🛠️ Tech Stack & PostgreSQL Techniques

• Database: PostgreSQL
• Schema Design & Data Hygiene (DDL/DML): CREATE TABLE, PRIMARY KEY constraints, IS NULL auditing, and DELETE sanitization.
• Advanced SQL Querying:
	• Window Functions & Subqueries: RANK() OVER (PARTITION BY EXTRACT(YEAR FROM sale_date) ORDER BY AVG(total_sale) DESC) to isolate the best-performing sales month for each year.
	• Common Table Expressions (CTEs) & Conditional Logic: WITH shift_table AS (...) paired with CASE WHEN hour bucketing (Morning, Afternoon, Evening) to analyze intraday staffing demand.
	• Date/Time & Numeric Aggregations: EXTRACT(YEAR/MONTH/HOUR FROM ...), TO_CHAR(), ROUND(...::numeric, 2), SUM(), AVG(), and COUNT(DISTINCT ...).

🗄️ Database Schema & Data Cleaning (retail_sales)

sql
CREATE TABLE retail_sales (
    transactions_id INT PRIMARY KEY,
    sale_date       DATE,
    sale_time       TIME,
    customer_id     INT,
    gender          VARCHAR(15),
    age             INT,
    category        VARCHAR(15),
    quantiy         INT,
    price_per_unit  FLOAT,
    cogs            FLOAT,
    total_sale      FLOAT
);
Use code with caution.

Data Sanitization Audit

• Audited the raw 2,000-row dataset for missing values across critical financial and volume fields (quantiy, price_per_unit, cogs, total_sale) and removed incomplete transactions (transactions_id 679, 746, 1225) to ensure 100% accurate revenue and margin calculations.

📋 9 Business Problems Solved


#	Business Question	Key SQL Techniques Used
1
	Count the total number of unique customers	COUNT(DISTINCT customer_id)
2
	Retrieve all Clothing transactions in Nov 2022 with quantity >= 4	TO_CHAR(sale_date, 'yyyy-mm') = '2022-11', multi-condition WHERE
3
	Calculate total sales revenue for each product category	GROUP BY category, SUM(total_sale)
4
	Find the average age of customers purchasing from the Beauty category	WHERE category = 'Beauty', ROUND(AVG(age), 2)
5
	Identify all high-value transactions where total_sale > 1000	WHERE total_sale > 1000
6
	Analyze transaction volume by gender within each category	Multi-dimensional GROUP BY category, gender, COUNT(transactions_id)
7
	Calculate monthly average sales and identify the best-performing month in each year	EXTRACT(YEAR/MONTH), RANK() OVER (PARTITION BY Year ORDER BY Avg_sales DESC)
8
	Identify the top 5 customers based on highest total spending	GROUP BY customer_id, SUM(total_sale), ORDER BY ... DESC LIMIT 5
9
	Segment orders into Morning, Afternoon, and Evening shifts and count order volume	CTE (WITH shift_table), CASE WHEN EXTRACT(HOUR FROM sale_time)


💡 Strategic Business Takeaways

• Shift-Based Workforce Optimization: Bucketing transactions into Morning (< 12:00), Afternoon (12:00–17:00), and Evening (> 17:00) reveals when customer footfall peaks—especially high-volume evening transactions—allowing store managers to optimize cashier and floor coverage.
• Seasonal Inventory & Promotion Planning: Ranking average monthly sales across 2022 and 2023 pinpoints recurring seasonal peaks (such as Q4 holiday surges), guiding stock replenishment and promotional budgets.
• VIP Retention & Demographic Targeting: Identifying the top 5 highest-spending customers and mapping category preferences by gender and age supports targeted loyalty rewards and personalized merchandising.

