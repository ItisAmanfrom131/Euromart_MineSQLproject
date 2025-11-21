# 🛒 Euromart Sales Analysis (SQL)

## 📄 Project Overview
This project involves a comprehensive analysis of the **Euromart** sales data. The goal was to transform raw sales records into actionable business insights. The project covers the full data analysis lifecycle: from **Data Cleaning** and schema optimization to **Advanced Analytics** using complex SQL querying techniques.

## 📂 Dataset Structure
The project analyzes two primary tables:
1. **`OrderList`**: Contains order-level details (Order Date, Customer Name, Geography).
2. **`EachOrderBreakdown`**: Contains product-level details (Sales, Profit, Discount, Category).

## 🛠️ Technical Skills Demonstrated
* **Data Cleaning (ETL):** `PARSENAME` for string parsing, `ROW_NUMBER()` for deduplication, and `CASE` statements for data standardization.
* **Database Normalization:** Establishing Primary/Foreign Keys to enforce referential integrity.
* **Advanced SQL:** Window Functions (`RANK`, `ROW_NUMBER`), Common Table Expressions (CTEs), Subqueries, and Joins.
* **Business Logic:** Cohort Analysis (New customer acquisition) and Pareto Principle application (Profit contribution).

## 🚀 Project Workflow

### 1. Data Cleaning & Modeling (`DataCleaning.sql`)
Before analysis, the raw data required significant transformation:
* **Schema Definition:** Established a relationship between `OrderList` and `EachOrderBreakdown` using `OrderID`.
* **Geography Parsing:** Split the composite `City_State_Country` column into individual columns using `PARSENAME`.
* **Categorization:** Derived a new `Category` column based on product name prefixes (TEC, OFS, FUR).
* **Deduplication:** Removed duplicate entries using a CTE and Window Functions.

### 2. Exploratory Data Analysis (Beginner - Intermediate)
Initial exploration focused on high-level metrics:
* Top 10 highest revenue orders.
* Sales distribution by Product Category.
* Identification of the highest-spending customers.
* Seasonal trends (identifying peak sales months).

### 3. Advanced Business Analytics
Deep-dive analysis to answer complex business questions:
* **Customer Acquisition:** Calculated the number of new customers acquired specifically in 2014.
* **Profit Contribution:** Calculated the percentage contribution of each sub-category to the total global profit.
* **Customer Retention:** Analyzed average sales per customer for recurring clients (orders > 1).
* **Category Performance:** Ranked top-performing sub-categories within their respective parent categories.

## 💡 Key Insights
* *Derived from the SQL output (Example)*: The "Technology" category drives the highest profit margins, while specific sub-categories in "Furniture" require optimization.
* Data cleaning revealed substantial duplication in the raw source, which was resolved to ensure accuracy.

## 💻 How to Run
1. Import the raw data into **SQL Server (T-SQL)**.
2. Run `DataCleaning.sql` first to structure and clean the database.
3. Execute the exploration scripts in order (Beginner → Intermediate → Advanced).

---
*Author: [Your Name]*
