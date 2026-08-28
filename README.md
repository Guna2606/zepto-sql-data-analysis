# Zepto SQL Data Analysis

## Project Overview

This project performs **data exploration, data cleaning, and business-oriented analysis** on a Zepto product dataset using **PostgreSQL**.

The objective is to understand product pricing, discounts, stock availability, product categories, inventory, and estimated revenue using SQL queries.

The project demonstrates how SQL can be used to transform raw e-commerce data into meaningful insights.

---

##  Dataset

The dataset contains information about Zepto products, including:

* Product category
* Product name
* MRP
* Discount percentage
* Available quantity
* Discounted selling price
* Product weight
* Stock availability
* Quantity

The dataset contains **3,732 product records** and 9 columns.

---

## 🛠️ Technologies Used

* **PostgreSQL**
* **SQL**
* **Git**
* **GitHub**

---

## 🔍 Project Workflow

The analysis was performed in the following stages:

### 1. Data Exploration

The dataset was explored using SQL queries to:

* Count the total number of records
* View sample records
* Check for NULL values
* Identify distinct product categories
* Compare in-stock and out-of-stock products
* Identify products appearing multiple times

### 2. Data Cleaning

The following cleaning operations were performed:

* Identified products with zero MRP or selling price
* Removed products with zero MRP
* Converted product prices from **paise to rupees**

### 3. Data Analysis

The following business questions were answered using SQL:

#### Q1. Top 10 best-value products

Identified products with the highest discount percentages.

#### Q2. High-MRP products that are out of stock

Found products with an MRP greater than ₹300 that are currently out of stock.

#### Q3. Estimated revenue by category

Calculated estimated revenue using:

```text
Discounted Selling Price × Available Quantity
```

#### Q4. Products with high MRP and low discount

Identified products where:

* MRP > ₹500
* Discount < 10%

#### Q5. Categories with the highest average discount

Calculated the average discount percentage for each category and identified the top 5 categories.

#### Q6. Price per gram

Calculated the price per gram for products weighing at least 100 grams.

Formula:

```text
Price per Gram = Discounted Selling Price / Weight in Grams
```

#### Q7. Product weight classification

Products were grouped into three categories:

| Weight          | Category |
| --------------- | -------- |
| Less than 1000g | Low      |
| 1000g–4999g     | Medium   |
| 5000g and above | Bulk     |

#### Q8. Total inventory weight by category

Calculated the total inventory weight for each product category using:

```text
Weight × Available Quantity
```

---

## 📁 Repository Structure

```text
zepto-sql-data-analysis/
│
├── data/
│   └── zepto_v2.csv
│
├── sql/
│   └── zepto_analysis.sql
│
└── README.md
```

---

## 💡 SQL Concepts Demonstrated

This project demonstrates practical use of:

* `SELECT`
* `WHERE`
* `GROUP BY`
* `HAVING`
* `ORDER BY`
* `DISTINCT`
* `COUNT()`
* `SUM()`
* `AVG()`
* `ROUND()`
* `CASE`
* `DELETE`
* `UPDATE`
* `LIMIT`
* Aggregate functions
* Filtering and sorting
* Data cleaning
* Business-oriented SQL analysis

---

## 📈 Key Learning Outcomes

Through this project, I practiced:

* Importing and working with a real-world dataset
* Creating tables in PostgreSQL
* Performing data exploration
* Identifying and handling data-quality issues
* Writing SQL queries for business questions
* Using aggregate functions with `GROUP BY`
* Filtering grouped results using `HAVING`
* Performing calculations using SQL
* Extracting actionable insights from e-commerce data

---

## 🚀 How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/zepto-sql-data-analysis.git
```

### 2. Open PostgreSQL

Create or select a PostgreSQL database.

### 3. Run the SQL script

Open:

```text
sql/zepto_analysis.sql
```

Run the script in PostgreSQL/pgAdmin.

### 4. Import the dataset

Import:

```text
data/zepto_v2.csv
```

into the `zepto` table.

### 5. Execute the analysis queries

Run the queries in the SQL file to reproduce the analysis.

---

## 🎯 Conclusion

This project demonstrates how PostgreSQL and SQL can be used to analyze e-commerce product data and answer practical business questions related to pricing, discounts, inventory, stock availability, product weight, and estimated revenue.

It also serves as a practical demonstration of SQL skills for a **Data Analyst / SQL Developer** portfolio.

---

## 👤 Author

**Your Name**

GitHub: `https://github.com/yourusername`

---

## ⭐ Future Improvements

Possible future enhancements include:

* Creating dashboards using Power BI or Tableau
* Adding visualizations for the analysis results
* Performing deeper product-level analysis
* Analyzing discount and pricing relationships
* Adding more business questions
* Automating the data-cleaning process
