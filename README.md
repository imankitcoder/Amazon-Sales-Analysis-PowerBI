# 🛒 Amazon Sales Analysis – Power BI Dashboard

An interactive **Power BI dashboard** that analyses Amazon sales data to understand revenue, cost, profit, units sold, and sales performance across regions, item types, and order priorities.

![Dashboard Preview](images/dashboard.png)

---

## 📌 Project Overview

This project turns raw Amazon sales records into a single-page, easy-to-read dashboard. It helps answer questions such as:

- Which **regions** sell the most units and receive the most orders?
- Which **item types** generate the highest profit?
- How does **revenue change over time**?
- How are orders distributed by **order priority**?

---

## 📊 Dashboard Contents

| Section | Visual | What it shows |
|---|---|---|
| KPI Cards | Card | Total Revenue, Total Cost, Total Profit, Units Sold |
| Orders by Region | Pie chart | Share of orders coming from each region |
| Orders by Order Priority | Bar chart | Number of orders per priority level |
| Units Sold by Region | Column chart | Units sold in each region |
| Revenue Trend Over Time | Line chart | Revenue by Year → Quarter → Month → Day (drill-down) |
| Profit by Item Type | Bar chart | Total profit for each product category |
| Units Sold by Item Type | Donut chart | Share of units sold per item type |

---

## 🗂️ Dataset Fields

The report uses a table named **Amazon Sales data** with these columns:

| Column | Description |
|---|---|
| Region | Sales region of the order |
| Item Type | Product category |
| Order Priority | Priority level of the order |
| Order Date | Date the order was placed |
| Units Sold | Number of units sold |
| Total Revenue | Revenue earned from the order |
| Total Cost | Cost of the order |
| Total Profit | Revenue minus cost |


---

## 🛠️ Tools & Skills

- **Power BI Desktop** – data modelling and dashboard design
- **DAX / Power Query** – measures and data preparation
- Custom **dark neon theme** (`AK_Neon_Dark_Theme.json`) for a modern look

---



---

## 📁 Repository Structure

```
├── Ak_powerbi_Amazon_Sales_Analysis.pbix   # Power BI report (data is embedded)
├── AK_Neon_Dark_Theme.json                 # Custom dashboard theme
├── images/
│   └── dashboard.png                       # Dashboard screenshot
└── README.md
```

---



## 👤 Author

**Ak**
- GitHub: [imankitcoder](https://github.com/imankitcoder)
- LinkedIn: [www.linkedin.com/in/ankit-arya-0b58543a8]

