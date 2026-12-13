# Google Play Store Market Analysis Dashboard

## Project Overview
This interactive Microsoft Power BI dashboard provides a comprehensive market analysis of the Google Play Store ecosystem. Designed to uncover key trends in app distribution, user ratings, monetization strategies, and installation volume, the report enables stakeholders to make data-driven decisions regarding app development and market entry.

---

## Key Performance Indicators (KPIs)
* **Average App Rating:** `4.19`
* **Average App Size:** `21.52 MB`
* **Total Sum of Installs:** `168 Billion`
* **Apps Over 1M Downloads:** `4K`
* **Average Days Since Last Update:** `282.72 Days`
* **Total Analyzed Apps:** `10.839K`

---

## Dashboard Visuals & Insights

### 1. Interactive Slicers
* **Filters:** Users can dynamically slice the entire report by **Category**, **Type** (Free vs. Paid), and **Content Rating**.

### 2. Sum of Installs by Category (Column Chart)
* **Insight:** **Game** and **Communication** categories dominate overall download volume, far outpacing other categories such as Productivity, Social, and Tools.

### 3. Count of App by Type (Donut Chart)
* **Insight:** The marketplace is heavily skewed toward the freemium/ad-supported model, with **92.62% (`10.04K`)** of apps being **Free** and only **7.38% (`0.8K`)** being **Paid**.

### 4. Average App Rating and Sum of Installs by Category (Scatter Plot)
* **Insight:** High installation numbers are concentrated within categories maintaining an average rating between **4.1 and 4.4**, highlighting the strong correlation between app quality and user adoption.

### 5. Count of App by Month (Line Chart)
* **Insight:** App updates and releases experience a massive seasonal spike in **July and August**, indicating peak developer activity during mid-year.

### 6. Count of App by Content Rating (Column Chart)
* **Insight:** The vast majority of apps target the **Everyone** demographic, followed distantly by **Teen**, **Mature 17+**, and **Everyone 10+**.

---

## Dataset & Data Modeling
The report utilizes two primary tables imported into Power BI:
* **`googleplaystore`**: Contains core app metadata including Category, Rating, Reviews, Size, Installs, Type, Price, Content Rating, Genres, Last Updated date, and Android Version.
* **`googleplaystore_user_reviews`**: Contains user sentiment metrics (`Sentiment`, `Sentiment_Polarity`, `Sentiment_Subjectivity`, and `Translated_Review`).

### Data Cleaning & Feature Engineering (Power Query & DAX)
* Removed duplicate app entries and handled missing/corrupted values (`NaN`).
* Standardized `Size` into numerical megabytes (`Size_Main`) and stripped symbols (`+`, `,`) from `Installs` to enable accurate aggregations.
* Created custom DAX measures and calculated columns, including `Apps_Over_1M`, `Days_Since_Last_Update`, `Average App Rating`, and `Price Tier`.

---

## Tools & Technologies
* **Microsoft Power BI Desktop:** Data modeling, DAX calculations, and interactive report design.
* **Power Query:** ETL (Extract, Transform, Load) and data cleaning.

---

## How to Use
1. Clone or download this repository.
2. Open the `.pbix` file in **Microsoft Power BI Desktop**.
3. Use the dropdown slicers on the top left (**Category**, **Type**, **Content Rating**) to filter the metrics across all visuals.
