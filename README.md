# ☕ Coffee Shop Sales Analysis 

## 📌 Project Overview
This project analyzes **coffee shop sales data** to identify key business insights such as total sales, top-selling products, weekday vs weekend performance, and month-over-month growth.  
The data was cleaned and processed using **MySQL**, and the final dashboard was built in **Power BI** to visualize performance metrics clearly and interactively.

---

## 🛠 Tools Used
- **MySQL** – Data cleaning, transformation, and analysis  
- **Power BI** – Dashboard creation and visualization  
- **Excel/CSV** – Data source  

---

## 🧹 SQL Data Cleaning & Preparation
The raw data contained transaction details such as date, time, product category, unit price, quantity, and store location.

**Steps performed:**
1. Converted `transaction_date` and `transaction_time` columns to proper formats using `STR_TO_DATE()`.  
2. Modified column data types (`DATE` and `TIME`).  
3. Verified table structure using `DESCRIBE`.  
4. Aggregated data to calculate monthly and daily sales trends.

```sql
-- Convert transaction_date and transaction_time to proper formats
UPDATE coffee_shop_sales
SET transaction_date = STR_TO_DATE(transaction_date, '%d-%m-%Y');
ALTER TABLE coffee_shop_sales MODIFY COLUMN transaction_date DATE;

UPDATE coffee_shop_sales
SET transaction_time = STR_TO_DATE(transaction_time, '%H:%i:%s');

📈 Power BI Dashboard Highlights

The interactive Power BI dashboard visualizes insights derived from SQL queries.

Key Features:

KPIs for Total Sales ($117K), Total Orders (24,940), and Total Quantity Sold (35,892)

Sales trend across days and months

Weekday vs Weekend performance

Top 10 products and category-wise contribution

Store-wise sales breakdown

Hourly sales distribution (heatmap)

🧩 Key Insights

Total Sales: $117K

Weekends contribute nearly 35% of total sales.

Barista Espresso and Brewed Coffee are top-selling products.

Peak sales occur between 8 AM – 10 AM.

Hell’s Kitchen and Astoria are top-performing stores.

Consistent month-over-month growth observed between April and May.

🧠 Learning Outcomes

Data cleaning and transformation in SQL

Aggregation and analysis using GROUP BY, CASE, and WINDOW FUNCTIONS

Building interactive dashboards in Power BI

Translating SQL outputs into business insights

ALTER TABLE coffee_shop_sales MODIFY COLUMN transaction_time TIME;


## 💬 Author
**Shipra Rani**  
🔗 [GitHub Profile](https://github.com/shiprarani2593)  
💼 Tools: MySQL | Power BI | Excel  
📧 Contact: shiprarani2593@gmail.com  

If you found this project helpful, ⭐ Star this repository!







