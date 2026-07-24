# Global Electronics Retailer Sales Analytics Dashboard

## Project Overview

This project analyzes the sales performance of a global electronics retailer using **Python** for data cleaning and transformation, and **Tableau** for interactive dashboard visualization.

The dashboard provides business stakeholders with valuable insights into sales trends, product performance, customer demographics, profitability, and regional performance, enabling data-driven decision-making.

---

## Project Objectives

- Analyze overall business performance using key KPIs.
- Identify top-performing product categories and brands.
- Understand customer demographics and purchasing behavior.
- Monitor sales trends over time.
- Evaluate regional sales performance.
- Compare revenue and profit across products.

---

## Tools & Technologies

| Tool | Purpose |
|------|---------|
| Python | Data Cleaning & Transformation |
| Pandas | Data Manipulation |
| NumPy | Data Processing |
| Tableau | Interactive Dashboard |
| Excel | Data Validation |
| GitHub | Version Control |

---

## Dataset

The project uses multiple datasets:

- Customers.csv
- Products.csv
- Sales.csv
- Stores.csv
- Exchange_Rates.csv

These datasets were merged using Python to create a single analytics-ready dataset.

---

# Dashboard Pages

---
# Dashboard 1 – Executive Overview

This dashboard focuses on sales trends and product profitability.

### KPI Cards

- Total Revenue
- Total Profit
- Total Orders
- Total Customers
- Average Order Value

### Visualizations

- Monthly Sales Trend
- Sales by Country (Map)
- Profit vs Revenue (Scatter Plot)

### Filters

- Category
- Month
- Year
- Gender

### Business Insights

- Sales experienced significant growth between **2018–2020**.
- The United States contributes the largest share of total revenue.
- Products with higher revenue generally produce higher profit.
- Average Order Value helps monitor customer purchasing behavior.

---

# Dashboard 2 – Product & Customer Insights

This dashboard provides a high-level summary of business performance.

### Visualizations

- Customer Age Distribution
- Category Performance
- Brand Analysis (Pie Chart)

### Filters

- Category
- Month
- Year
- Gender

### Business Insights

- Customers aged **61+** represent the largest customer segment.
- **Computers** generate the highest revenue among all product categories.
- **Adventure Works** contributes more revenue than **Wide World Importers**.
- Revenue is distributed across multiple product categories, with Computers being the primary revenue driver.

---

# Key Performance Indicators (KPIs)

- Total Revenue
- Total Profit
- Total Orders
- Total Customers
- Average Order Value

---

# Data Preparation (Python)

The dataset was cleaned and transformed using Python.

### Data Cleaning

- Removed unwanted symbols from currency columns
- Converted date columns into datetime format
- Handled missing values
- Merged multiple datasets
- Created calculated fields

### Feature Engineering

- Revenue
- Profit
- Cost
- Customer Age
- Age Group
- Month
- Quarter
- Year
- Delivery Days

---

# Tableau Features Used

- KPI Cards
- Interactive Filters
- Maps
- Scatter Plot
- Pie Chart
- Bar Chart
- Line Chart
- Dashboard Navigation
- Color Legends
- Calculated Fields
- Tooltips

---

# Business Insights

### Executive Insights

- Computers are the highest revenue-generating category.
- Customers aged **61+** contribute the largest customer base.
- Adventure Works generates higher sales than Wide World Importers.

### Sales Insights

- Revenue increased significantly during 2019–2020.
- Revenue and profit have a strong positive correlation.
- The United States is the strongest performing market.

### Customer Insights

- Customer purchasing behavior differs across age groups.
- Sales are well distributed across multiple product categories.
- Dashboard filters enable deeper customer segmentation.

---

# Dashboard Preview

## Executive Overview

<img width="1406" height="1125" alt="image" src="https://github.com/user-attachments/assets/3e62e55f-76c3-48b6-9406-dbab0905c791" />


---

## Product & Customer Insights

<img width="1407" height="1125" alt="image" src="https://github.com/user-attachments/assets/c8e15e21-76aa-4e33-8d3b-d042b06c5d88" />


---

# Project Structure

```
Global_Electronics_Retailer/
│
├── Data/
│   ├── Customers.csv
│   ├── Products.csv
│   ├── Sales.csv
│   ├── Stores.csv
│   └── Exchange_Rates.csv
│
├── Python/
│   └── Data_Cleaning.ipynb
│
├── Tableau/
│   └── Global_Electronics_Dashboard.twbx
│
├── Images/
│   ├── executive_dashboard.png
│   └── product_customer_dashboard.png
│
├── README.md
└── requirements.txt
```

---

# Skills Demonstrated

- Data Cleaning
- Data Transformation
- Data Modeling
- Exploratory Data Analysis (EDA)
- Business Intelligence
- Dashboard Design
- Data Visualization
- Tableau
- Python
- Pandas
- Git & GitHub

---


## 👤 Author

**Antara Dutta**

**Aspiring Data Analyst**

### Connect with me
- 📧 Email: *antaradutta085@gmail.com*

---

⭐ If you found this project helpful, don't forget to **star this repository**!
