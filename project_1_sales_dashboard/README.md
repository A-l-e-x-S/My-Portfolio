# 📊 **Sales Performance Dashboard — Global Superstore (2012–2015)**

This project presents an interactive **Power BI dashboard** built on the *Global Superstore* dataset.
The goal is to analyze sales performance, profitability, and category/regional trends to identify business opportunities and areas for optimization.

Dataset used: **Global Superstore 2012–2015**, a sample of 1,000 order lines

---

## 🧠 **Key Insights**

* **Technology** — leader in profit (**145K**), sales (**0.76M**), and margin (**19%**).
* **Furniture** — profit of **82K**, but the lowest margin (**14%**), so its discounts and pricing are worth checking first.
* **Office Supplies** — lowest profit (**62K**) because sales are smaller; margin is **17%**.
* **Best quarter:** Q4 — peak values for both sales and profit.
* **Best year:** 2015 — highest totals (**Sales: 0.61M, Profit: 104K**).
* **Overall profit margin:** **17%** (289K profit on 1.71M sales).

---

## 🎯 **Business Objectives**

The dashboard answers the following key questions:

1. Which product categories drive the highest sales and profit?
2. How do sales and profit change across quarters and years?
3. Which regions perform best in terms of sales and profitability?
4. What is the overall profitability structure of the business?
5. Which categories or regions need further optimization?

---

## 🧮 **Metrics & DAX Measures**

### **Total Sales**

```DAX
Total Sales = SUM('Global_Superstore(CSV)'[Sales])
```

### **Total Profit**

```DAX
Total Profit = SUM('Global_Superstore(CSV)'[Profit])
```

### **Profit Margin**

```DAX
Profit Margin =
DIVIDE([Total Profit], [Total Sales])
```

Conditional formatting thresholds:

* **Profit Margin**

  * < 5% — Bad (Red)
  * 5–15% — Neutral (Yellow)
  * > 15% — Good (Green)

* **Total Profit**

  * ≤ 75,000 — Bad
  * 75,000–120,000 — Neutral
  * ≥ 120,000 — Good

---

## 📈 **Dashboard Visuals**

### **1. KPI Cards**

* Total Profit
* Profit Margin
  Highlighted with conditional formatting rules.

### **2. Category Performance**

* *Sum of Sales and Profit by Category*
* *Quantity Distribution by Category (Pie Chart)*

### **3. Regional Performance**

* *Sum of Sales by Region and Category (Azure Maps)*
  Pie chart bubbles show category distribution by region.

### **4. Trend Analysis**

* *Total Sales & Profit by Quarter*
* *Total Sales & Profit by Year*

Sales grew every year and peaked in Q4. Profit dipped in 2013 (46K, down from 54K in 2012) and then recovered.

---

## 🗂️ **Project Structure**

```
project_1_sales_dashboard/
│
├── data/
│   └── Global_Superstore(CSV).xlsx
│
├── visuals/
│   ├── dashboard.png
│   ├── sales_by_region_and_category_map.png
│   └── category_chart.png
│
├── Global Superstore.pbix
├── Global Superstore.pdf
└── README.md
```

---

## 💡 **Tools Used**

* **Power BI** — data modeling, DAX, visualization
* **Power Query** — data transformation
* **Excel** — initial checks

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
