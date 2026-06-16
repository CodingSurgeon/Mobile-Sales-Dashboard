# Mobile-Sales-Dashboard
# 📱 Mobile Sales Dashboard — Power BI

An interactive sales analytics dashboard built in Power BI, analyzing real-world 
mobile phone transactions across India from October 2021 to July 2022.

## 📊 Dashboard Overview

This dashboard provides a comprehensive view of mobile phone sales performance 
across multiple brands, cities, and customer segments. It enables stakeholders 
to track revenue trends, monitor brand performance, and understand customer 
buying behavior through interactive visuals and filters.

## 🗂️ Dataset Details

| Field | Info |
|---|---|
| Source File | Day_-_30_-_Mobile_Sales_Data.xlsx |
| Total Records | 1,000 transactions |
| Time Period | October 2021 – July 2022 |
| Columns | 14 fields |

### Columns Included
- **Transaction ID, Day, Month, Year, Day Name** — Date & time breakdown
- **Brand** — Apple, Samsung, OnePlus, Vivo, Xiaomi
- **Mobile Model** — iPhone 11/12/SE, Galaxy A51/S21/Note 20, OnePlus 8T/9/Nord, Vivo S1/V20/Y51, Redmi 9/Note 10, Mi 11
- **Units Sold & Price Per Unit** — Sales volume and pricing
- **Customer Name & Age** — Demographic data
- **City** — 20+ Indian cities including Delhi, Mumbai, Kolkata, Chennai, Bangalore
- **Payment Method** — UPI, Credit Card, Debit Card, Cash
- **Customer Ratings** — 1 to 5 scale

## 📈 Key Visuals in the Dashboard

- **KPI Cards** — Total Sales (₹769M), Total Quantity (19K), Transactions (4K), Average Sale
- **Total Sales by City** — Bing Map with city-level bubbles
- **Sales by Mobile Model** — Horizontal bar chart
- **Customer Ratings Distribution** — Bar chart (1–5 scale)
- **Transactions by Payment Method** — Pie chart (UPI, Credit Card, Debit Card, Cash)
- **Total Quantity Sold by Month** — Line chart showing monthly trends
- **Brand & Model Slicer** — Filter by Apple, Samsung, OnePlus, Vivo, Xiaomi
- **Month Slicer** — Filter January through December

## 🛠️ Tools Used

- **Power BI Desktop** — Dashboard design & visualization
- **Microsoft Excel** — Raw data source (.xlsx)
- **DAX** — Measures for KPIs (Total Sales, Average, Transaction Count)

## 🚀 How to Use

1. Download the `.pbix` file
2. Open with **Power BI Desktop** (free download from microsoft.com)
3. Use the **month slicer** on the left to filter by month
4. Use the **brand buttons** to filter by mobile brand
5. Click any visual to cross-filter the entire dashboard

## 📁 Files

| File | Description |
|---|---|
| `Mobile_sales_dashboard.pbix` | Power BI dashboard file |
| `Day_-_30_-_Mobile_Sales_Data.xlsx` | Raw sales dataset (1000 rows) |
