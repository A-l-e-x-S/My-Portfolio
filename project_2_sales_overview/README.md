# 📊 **Sales Overview Dashboard — Global Superstore (2011–2014)**

*(Power BI Project)*

This project presents an interactive **Sales Overview Dashboard** built for the *Global Superstore* dataset covering years **2011–2014**.
The dashboard focuses on high-level business performance, including sales trends, profitability, product categories, customer segments, and regional distribution.

Dataset: **Global Superstore 2011–2014**, 51,290 order lines.

---

# ⭐ **Key Insights**

* **Total Sales** amounted to **$12.64M** and **Total Profit** to **$1.47M**, an overall margin of **11.6%**.
* **Sales grew every year**, from **$2.26M** in 2011 to **$4.30M** in 2014 (+90%).
* **Office Supplies** leads in volume (**19.0K orders**), followed by Technology (**8.4K**) and Furniture (**8.2K**).
* **Consumer** is the largest segment (**51.46%** of orders), followed by Corporate (**30.13%**) and Home Office (**18.41%**).
* The most profitable regions are **Central ($311K)**, **North ($195K)**, and **North Asia ($166K)**.
* **Southeast Asia** earned only **$18K** on **$0.88M** of sales, a margin of about 2%.

---

# 🧹 **Data Quality Note**

The first version of this dashboard showed total profit higher than total sales, which is impossible.
The cause was regional settings in Excel: values such as `17.10` were read as dates and stored as date serial numbers (`45674`).
This affected 6,634 Sales values and 13,427 Profit values out of 51,290 rows.

I went back to the original CSV, restored the numbers, and compared the dashboard totals with the source file.

---

# 🎯 **Business Questions Answered**

This dashboard answers key business questions such as:

1. What are the total sales and profitability across years 2011–2014?
2. Which product categories generate the highest number of orders?
3. How do sales vary by customer segment?
4. Which regions contribute the most to global profit?
5. How do sales trends evolve over time?

---

# 📈 **Dashboard Visuals**

### **1. KPI Cards**

* Total Profit
* Total Sales

### **2. Sales Trends Over Time**

Line chart showing year-over-year growth (2011–2014).

### **3. Orders by Product Category**

Bar chart with the number of unique orders in:

* Office Supplies
* Technology
* Furniture

### **4. Sales by Country**

Map visual showing category-wise sales distribution.

### **5. Orders by Segment**

Donut chart showing distribution between:

* Consumer
* Corporate
* Home Office

### **6. Total Profit by Region**

Column chart showing regional profitability.

---

# 🧮 **DAX Measures Used**

```DAX
Total Sales = SUM('Global-Superstore'[Sales])
Total Profit = SUM('Global-Superstore'[Profit])
```

---

# 📂 **Project Structure**

```
project_2_sales_overview/
│
├── data/
│   └── Global-Superstore.xlsx
│
├── visuals/
│   ├── dashboard.png
│   ├── orders_by_product_category.png
│   ├── sales_trends_over_time.png
│
├── Global Superstore.pbix
├── Global Superstore.pdf
└── README.md
```
---

## 📬 **Author**

**Aleksandr Svirskii**
Data Analyst | Information Science Graduate

* Email: [asvirskii.job@gmail.com](mailto:asvirskii.job@gmail.com)
* LinkedIn: [https://www.linkedin.com/in/aleksandr-svirskii-800b00316](https://www.linkedin.com/in/aleksandr-svirskii-800b00316)
* GitHub: [https://github.com/A-l-e-x-S](https://github.com/A-l-e-x-S)

---

## ⭐ **If you like this project**

Feel free to ⭐ the repository or reach out!
This dashboard is part of a growing portfolio of analytics projects.

---
