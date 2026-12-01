# Swiggy Sales & Order Analytics Dashboard (Excel)

An interactive Excel dashboard built to analyze order trends, revenue distribution, top restaurants, and customer ratings across nearly 200,000 food delivery orders.

![Dashboard Preview](dashboard-preview.png)

---

## 📌 Project Overview
This project transforms a flat transactional dataset of 197,430 orders into an interactive executive dashboard using native Excel tools: Pivot Tables, Dynamic Formulas, and Slicers.

### Core Key Performance Indicators (KPIs)
* **Total Sales:** ₹5,30,12,506
* **Total Orders:** 1,97,430
* **Average Order Value (AOV):** ₹268.51
* **Average Rating:** 4.34 / 5.0
* **Total Rating Count:** 55,91,574

---

## 💡 Key Business Insights
* **Peak Ordering Days:** Sales peak on Saturdays (₹77.8L) and Sundays (₹76.4L), with mid-week lulls on Tuesdays (₹73.6L).
* **Dietary Preferences:** Vegetarian orders contribute ~63.8% (₹3.38 Cr) of total revenue, while Non-Veg accounts for ~36.2% (₹1.92 Cr).
* **Top Revenue Drivers:** KFC (₹42.5L) and McDonald's (₹33.4L) lead individual restaurant sales.
* **Top Metro Cities:** Bengaluru leads demand with ₹54.6L in revenue, followed by Lucknow, Hyderabad, and Mumbai.

---

## 🛠️ How It Was Built

1. **Data Cleaning & Structure (`Swiggy Data` sheet):**
   * Contains 197,430 rows with 14 attributes including state, city, date, price, rating, dish category, and food type.

2. **Aggregation Layer (`Analysis` sheet):**
   * Built 8 Pivot Tables to summarize quarterly trends, daily orders, state-level sales, and dietary splits.
   * Connected 4 dynamic Slicers (`Month`, `Food Type`, `State`, `Category`) using Report Connections for global filtering.

3. **Treemap Solution:**
   * Excel does not natively support Treemap charts directly from Pivot Tables.
   * To solve this, dynamic `OFFSET` formulas were used to mirror the top restaurant values into a standard range, enabling a fully responsive Treemap.

---

## 📁 Repository Structure

```text
├── dashboard-preview.png    # High-resolution screenshot of the dashboard
├── Swiggy Sales Data.xlsx   # Full interactive workbook (Data, Analysis & Dashboard)
└── README.md                # Project documentation