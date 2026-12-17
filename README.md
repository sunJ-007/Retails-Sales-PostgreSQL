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


💡 Strategic Business Takeaways

• Shift-Based Workforce Optimization: Bucketing transactions into Morning (< 12:00), Afternoon (12:00–17:00), and Evening (> 17:00) reveals when customer footfall peaks—especially high-volume evening transactions—allowing store managers to optimize cashier and floor coverage.
• Seasonal Inventory & Promotion Planning: Ranking average monthly sales across 2022 and 2023 pinpoints recurring seasonal peaks (such as Q4 holiday surges), guiding stock replenishment and promotional budgets.
• VIP Retention & Demographic Targeting: Identifying the top 5 highest-spending customers and mapping category preferences by gender and age supports targeted loyalty rewards and personalized merchandising.

