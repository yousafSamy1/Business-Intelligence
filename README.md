# 📊 Olist E-Commerce Business Intelligence & Power BI Dashboard

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?logo=powerbi&logoColor=black)
![Data Modeling](https://img.shields.io/badge/Data_Modeling-Star_Schema-blue)
![Analytics](https://img.shields.io/badge/Analytics-DAX_%26_Power_Query-orange)
![License](https://img.shields.io/badge/License-MIT-green)

A comprehensive **Business Intelligence & Executive Analytics Dashboard** built in **Power BI** analyzing 100k+ Brazilian E-Commerce orders from the **Olist Dataset** (2016–2018).

---

## 🌟 Key Insights & Features

* 📈 **Executive Revenue & KPI Dashboard:** Real-time metrics tracking Total Revenue, Total Orders, Average Order Value (AOV), freight costs, and month-over-month growth.
* 🚚 **Logistics & Delivery Performance:** Analysis of estimated vs. actual delivery times, carrier delays, and regional fulfillment bottlenecks across Brazilian states.
* 💳 **Payment Gateway Breakdown:** Financial breakdown of payment methods (Credit Card, Boleto, Vouchers, Debit) and installment plan distributions.
* 📦 **Product Category & Sales Velocity:** Revenue ranking across product categories with English translations and product review correlation.
* 🗺️ **Customer & Seller Geolocation:** Spatial mapping of customers and sellers to analyze regional market penetration and logistics costs.

---

## 🛠️ Tech Stack & Methodology

* **BI Platform:** Microsoft Power BI (`.pbix`)
* **Data Modeling:** Star Schema architecture connecting Orders, Customers, Products, Payments, Reviews, and Sellers.
* **ETL & Data Cleaning:** Power Query M-Language for data transformations and null handling.
* **Calculated Measures:** Custom **DAX** (Data Analysis Expressions) for dynamic KPIs, time intelligence, and customer retention metrics.
* **Source Datasets:** Relational Excel datasets containing multi-table e-commerce data.

---

## 📁 Repository Contents

```
DATA2/
├── newww.pbix                                 # Complete Interactive Power BI Report File
├── olist_customers_dataset.xlsx               # Customer Demographics & Locations
├── olist_geolocation_dataset.xlsx             # Zip Code Coordinates
├── olist_orders_dataset.xlsx                  # Order Status & Timestamp Logs
├── olist_order_items_dataset.xlsx             # Items per Order & Pricing
├── olist_order_payments_dataset.xlsx          # Payment Types & Installment Counts
├── olist_order_reviews_dataset.xlsx           # Customer Ratings & Review Comments
├── olist_products_dataset.xlsx                # Product Dimensions & Categories
├── olist_sellers_dataset.xlsx                 # Seller Locations & Accounts
├── product_category_name_translation.xlsx     # Category Name Translations (PT -> EN)
└── README.md                                  # Documentation
```

---

## 👤 Author & Credits

**Yousef Samy** — *Back End & Data Analytics Developer*  
[GitHub Profile](https://github.com/yousafSamy1)
