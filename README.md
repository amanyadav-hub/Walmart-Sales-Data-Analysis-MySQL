# Walmart-Sales-Data-Analysis-MySQL
Exploratory Data Analysis of Walmart sales data using MySQL — covering feature engineering, product performance, customer behavior, and revenue insights.
# 🛒 Walmart Sales Data Analysis — MySQL

## 📌 Project Overview

This project performs an end-to-end **Exploratory Data Analysis (EDA)** on Walmart sales transaction data using **MySQL**. The goal is to understand sales trends, customer behavior, product performance, and revenue patterns across multiple branches and cities.

---

## 📂 Dataset Description

File: `WalmartSalesData_csv.csv`

The dataset contains "1,000 sales transactions" from 3 Walmart branches located in "Yangon, Naypyitaw, and Mandalay (Myanmar)"

| Column | Description |
|---|---|
| Invoice ID | Unique transaction identifier |
| Branch | Branch code (A, B, C) |
| City | City of the branch |
| Customer Type | Member or Normal |
| Gender | Customer gender |
| Product Line | Category of product sold |
| Unit Price | Price per unit |
| Quantity | Number of units sold |
| Tax 5% | VAT applied on purchase |
| Total | Total amount including tax |
| Date | Date of transaction |
| Time | Time of transaction |
| Payment | Payment method used |
| COGS | Cost of Goods Sold |
| Gross Margin % | Gross margin percentage |
| Gross Income | Profit earned |
| Rating | Customer satisfaction rating (1–10) |

---

## 🛠️ Tools & Technologies

-   Database: MySQL
-   Language: SQL
- Concepts Used: DDL, DML, Aggregate Functions, CASE statements, Feature Engineering, Subqueries

---

## ⚙️ Feature Engineering

Three new columns were derived from existing data to enable deeper analysis:

| New Column | Description |
|---|---|
| `time_of_day` | Classifies time into Morning, Afternoon, or Evening |
| `day_name` | Day of the week extracted from the date |
| `month_name` | Month name extracted from the date |

---

## 🔍 Business Questions Answered

### 🏪 Generic
- How many unique cities does the data have?
- In which city is each branch located?

### 📦 Product Analysis
- How many unique product lines exist?
- What is the most common payment method?
- Which product line generates the most revenue?
- Which product line has the highest VAT?
- Which branch sold above-average quantity?
- Average rating per product line

### 💰 Sales Analysis
- Sales volume by time of day per weekday
- Which customer type generates the most revenue?
- Which city has the highest VAT?
- Which customer type pays the most VAT?

### 👥 Customer Analysis
- Most common customer type and gender
- Gender distribution per branch
- Best time of day for customer ratings
- Best day of the week by average rating

---

## 🚀 How to Run

1. Open your **MySQL Workbench** or any MySQL client.
2. Run the SQL file to create the database and table:
   ```sql
   SOURCE Walmart_Sales_Data_Using_MYSQL.sql;
   ```
3. Import the CSV into the `sales` table using MySQL's **Table Data Import Wizard** or the `LOAD DATA INFILE` command:
   ```sql
   LOAD DATA INFILE 'path/to/WalmartSalesData_csv.csv'
   INTO TABLE sales
   FIELDS TERMINATED BY ','
   ENCLOSED BY '"'
   LINES TERMINATED BY '\n'
   IGNORE 1 ROWS;
   ```
4. Execute the analysis queries to explore the data.

---

## 📊 Key Insights (Summary)

- **Branch A (Yangon)** had the highest number of transactions.
- **Food and Beverages** and **Fashion Accessories** were among the top-selling product lines.
- **Evening** hours had the highest sales volume.
- **Member** customers contributed slightly more revenue than **Normal** customers.
- **January** recorded the highest total revenue and COGS.
- Customers tend to give higher ratings during **Afternoon** hours.

---

## 📁 Repository Structure

```
Walmart-Sales-Data-Analysis-MySQL/
│
├── WalmartSalesData_csv.csv         # Raw sales dataset
├── Walmart_Sales_Data_Using_MYSQL.sql  # SQL queries (schema + analysis)
└── README.md                        # Project documentation
```

---

## 🙋‍♂️ Author

Aman Yadav 
Aspiring Data Analyst | MySQL | Python | Power BI  
📧amanyadav11981@gmail.com  
🔗 https://www.linkedin.com/in/aman-yadav-a1a5b8216

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
