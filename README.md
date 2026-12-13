# Superstore Sales & Profit Analysis Dashboard

An interactive Power BI dashboard designed to track revenue, profitability, shipping efficiency, and customer segment performance across the Superstore retail dataset.

---

## Project Overview

The goal of this project is to transform raw retail transaction data into an actionable executive report. By analyzing sales trends, profit margins, and regional performance, this dashboard helps identify top-performing product categories and pinpoint areas where heavy discounting or high shipping costs erode profitability.

---

## Tools & Technologies

* **Microsoft Power BI Desktop:** Used for data modeling, DAX calculations, and interactive report design.
* **Power Query (M):** Used for data extraction, cleaning, formatting, and schema standardization.
* **Dataset:** Sample Superstore Retail Dataset (Orders, Returns, and Regional Managers).

---

## ⚙️ Data Preparation & Modeling

### 1. Data Cleaning (Power Query)
* Handled missing values, removed duplicate transaction records, and standardized data types (Currency, Dates, Geographic fields).
* Trimmed whitespace and corrected text casing across `Category`, `Sub-Category`, and `Segment` columns.
* Created calculated columns for **Shipping Delay** (`Ship Date - Order Date`) and **Profit Margin**.

### 2. Data Modeling
* Structured the dataset using a **Star Schema** to optimize query performance:
  * **Fact Table:** `Orders` (Sales, Profit, Quantity, Discount).
  * **Dimension Tables:** `Calendar` (Date Table), `Customers`, `Products`, and `Locations`.
* Established one-to-many (`1:*`) active relationships between dimension keys and the `Orders` fact table.

### 3. Key DAX Measures
```dax
Total Sales = SUM(Orders[Sales])

Total Profit = SUM(Orders[Profit])

Total Orders = DISTINCTCOUNT(Orders[Order ID])

Profit Margin % = DIVIDE([Total Profit], [Total Sales], 0)
```

---

## Dashboard Visuals & Structure

The report consists of **15 interactive visual elements** organized on a single executive view:
* **KPI Cards:** Highlighting Total Sales, Total Profit, Profit Margin %, and Total Orders.
* **Sales & Profit Trend (Line/Area Chart):** Tracks monthly and yearly revenue growth alongside profit fluctuations.
* **Regional Performance (Map / Filled Map):** Visualizes sales and profitability across states and regions.
* **Category & Sub-Category Breakdown (Bar Charts):** Compares revenue vs. profit across Technology, Furniture, and Office Supplies.
* **Customer Segment & Ship Mode Analysis (Donut / Stacked Charts):** Breaks down order volume by Consumer, Corporate, and Home Office segments.
* **Interactive Slicers:** Allows dynamic filtering by **Year**, **Region**, **Category**, and **Segment**.

---

## Key Insights

* **Top Revenue Drivers:** `[e.g., Technology generated the highest overall sales, led by Phones and Chairs.]`
* **Profitability Leaks:** `[e.g., The Tables sub-category showed high sales volume but negative overall profit due to aggressive discounting.]`
* **Regional Trends:** `[e.g., The West region outperformed all other regions in both total revenue and net profit margin.]`
* **Seasonality:** `[e.g., Sales consistently peaked in Q4 (November–December) across all product categories.]`

---

## Recommendations

1. **Optimize Discounting Strategy:** Cap maximum discounts on low-margin sub-categories like Furniture and Tables to prevent negative profit margins.
2. **Focus Marketing on High-Margin Products:** Reallocate promotional budget toward top-performing Technology sub-categories (Copiers, Accessories).
3. **Review Shipping Costs:** Audit standard vs. same-day shipping expenses in underperforming regions to improve net margins.

---

## How to Use

1. Download the `.pbix` file from this repository.
2. Open the file using **Microsoft Power BI Desktop**.
3. Use the top slicers to filter the report by date, region, or product category.
