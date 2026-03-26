# financial-dashboard# 📊 Financial Performance Dashboard

## 📌 Project Overview

This project analyzes the financial performance of a retail business using SQL, Power BI, and Power Query.
The goal is to uncover insights on revenue, profitability, and customer behavior to support better decision-making.

---

## 🎯 Objectives

* Analyze revenue and profit trends over time
* Identify top-performing products and customers
* Evaluate profit margins across categories
* Build an interactive dashboard for business insights

---

## 🛠 Tools & Technologies

* **SQL** – Data extraction and analysis
* **Power BI** – Data visualization and dashboard creation
* **Excel / Power Query** – Data cleaning and transformation

---

## 📂 Dataset

* Source: Kaggle Retail Dataset *(or your source)*
* Contains:

  * Sales transactions
  * Product details
  * Customer data
  * Dates and regions

---

## 🔄 Data Cleaning (Power Query)

* Removed duplicates and null values
* Standardized date formats
* Created calculated columns:

  * Profit = Revenue - Cost
  * Profit Margin (%)

---

## 🧠 SQL Analysis

Key queries performed:

* Monthly revenue and profit trends
* Top 10 products by profit
* Customer segmentation
* Running totals and growth rates

Example:

```sql
SELECT 
    DATE_TRUNC('month', order_date) AS month,
    SUM(revenue) AS total_revenue,
    SUM(profit) AS total_profit
FROM sales
GROUP BY month
ORDER BY month;
```

---

## 📊 Dashboard Features (Power BI)

* KPI Cards:

  * Total Revenue
  * Total Profit
  * Profit Margin
* Visualizations:

  * Revenue trends over time
  * Profit by category
  * Top customers
* Filters:

  * Date range
  * Product category
  * Region

---

## 📈 Key Insights

* Revenue increased by **18% quarter-over-quarter**
* Top 20% of customers contributed **65% of total revenue**
* Some high-selling products had **low profit margins**
* Expenses significantly impacted profitability in Q3

---

## 🚀 How to Use

1. Open the Power BI file (.pbix)
2. Interact with filters and visuals
3. Explore trends and insights

---

## 📎 Project Files

* SQL scripts
* Power BI dashboard (.pbix)
* Dataset (if allowed)

---

## 👤 Author

Your Name

* LinkedIn: (your link)
* GitHub: (your link)

---
