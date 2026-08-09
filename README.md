# ☕ Coffee Shop Sales Analysis & Operational Dashboard

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-00599C?style=for-the-badge&logo=visualstudiocode&logoColor=white)
![Power Query](https://img.shields.io/badge/Power_Query-008080?style=for-the-badge&logo=microsoft&logoColor=white)

## 🖼️ Dashboard Screenshots

### Executive Overview & Operational Analytics
![Coffee Shop Sales Dashboard Banner](https://drive.google.com/thumbnail?id=1AbmD4HR2y2R_jRLb_J1_2AlNxvsGjW_H&sz=w1000)

> *Note: Click the thumbnail above or view the repository files to see full-resolution dashboard previews.*
> 
## 📌 Project Overview
This project was developed as part of my **1st Data Analytics Internship**. The primary goal was to transform raw transactional data into interactive, actionable business intelligence using **Power BI**. 

The dashboard enables stakeholders to track revenue trends, analyze peak sales hours, evaluate store performance, and understand product category contributions.

---

## 📊 Key Metrics & Business Insights

- **Total Revenue:** `$698.81K`
- **Total Orders:** `149.12K`
- **Total Quantity Sold:** `214.47K units`
- **Average Order Value (AOV):** `$4.69`
- **Peak Rush Hours:** Peak sales occur between **8:00 AM – 10:00 AM** daily, serving as a critical indicator for staff scheduling and inventory preparation.
- **Top Categories:** **Coffee** (38.6%) & **Tea** (28.1%) account for over two-thirds of total revenue.
- **Geographic Performance:** Balanced revenue distribution across **Hell's Kitchen**, **Astoria**, and **Lower Manhattan**.

---

## 📁 Dashboard Structure

### Page 1: Executive Overview
- **KPI Banner:** Total Sales, Total Orders, Total Quantity, Average Sales, and Month-over-Month (MoM) Growth %.
- **Monthly Revenue Trend:** Interactive Line Chart tracking sales growth across months.
- **Store Performance:** Clustered Bar Chart comparing location-wise revenue.
- **Category Share:** Donut Chart displaying product category breakdown.

### Page 2: Store & Product Operational Analytics
- **Hourly Sales Trend:** Peak rush hour line chart to guide operational decisions.
- **Product Matrix:** Interactive hierarchy table displaying performance at the `product_type` and `product_detail` levels.
- **Category by Location:** Cross-analysis comparing store locations against product category performance.

---

## 🛠️ Technical Implementation & Skills Applied

1. **Data Cleaning & Transformation:** Utilized **Power Query** for formatting datetime attributes, resolving missing values, and establishing data types.
2. **Data Modeling:** Built a custom `Date Table` and configured a **1-to-Many active relationship** with the core transaction table.
3. **DAX Measures Created:**
   - **Total Sales:** `SUM(Table1[transaction_qty] * Table1[unit_price])`
   - **Average Sales (AOV):** `DIVIDE([Total Sales], [Total Orders], 0)`
   - **Current Month Sales:** `TOTALMTD([Total Sales], 'Date Table'[Date])`
   - **MoM Growth %:** `DIVIDE([CM Sales] - [PM Sales], [PM Sales], 0)`

---

## 👤 Author
**Vishal Yadav**  
*Data Analytics Intern*
