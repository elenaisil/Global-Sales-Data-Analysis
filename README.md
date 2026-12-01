# 📊 Global Sales & Operations Dashboard

## 📌 Project Overview
This project presents an end-to-end data analysis of a messy, global e-commerce dataset. The goal was to take raw, unstructured data, perform rigorous data cleaning, extract meaningful business insights, and build an interactive Tableau dashboard to aid executive decision-making.

🔗 **[View the Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/elena.sengul/viz/GlobalSalesDashboard_17961527380940/Dashboard)**

---

## 🛠️ Tech Stack & Tools
*   **Data Cleaning & Transformation:** DuckDB (SQL, String Manipulation, Aggregations)
*   **Data Visualization:** Tableau Public
*   **Documentation:** Markdown, Word

---

## 🧹 Data Cleaning & Preparation Process
The raw dataset contained several data quality issues that would have skewed the analysis. I used SQL (DuckDB) to resolve the following challenges:

1.  **Inconsistent Date Formats:** The `Order_Date` column contained at least 5 different formats (e.g., `YYYY-MM-DD`, `DD/MM/YYYY`, `DD-Mon-YY`). I used `STRPTIME` and `CASE WHEN` logic to standardize all dates into a single `YYYY-MM-DD` format.
2.  **Inconsistent Categorical Text:** Standardized country names (e.g., "USA", "U.S.A", "US" → "United States") and payment methods (e.g., "upi", "U.P.I" → "UPI") using `CASE WHEN` and `LIKE` operators.
3.  **Invalid Quantities & Logical Inconsistencies:** Identified rows with `Quantity <= 0` that were still marked as "Delivered". These were filtered out of the final sales dataset to ensure accurate revenue calculations.
4.  **Duplicate Records:** Identified and removed exact duplicate orders using `SELECT DISTINCT` to prevent double-counting and ensure data integrity.
5.  **Handling Missing Values:** Managed missing data strategically (e.g., filled missing `Discount_Percent` with 0, labeled missing `Shipping_City` as "Unknown", and left missing `Customer_Rating` as NULL to avoid skewing the average CSAT).

### 🖼️ Some of the SQL Query Screenshots (Proof of Work)
*(Click on the images to view them in full size)*

**1. Fixing Inconsistent Date Formats:**
[![Date Format Fixing](https://github.com/elenaisil/Global-Sales-Data-Analysis/raw/main/SQL_fixing_date_format.png)](https://github.com/elenaisil/Global-Sales-Data-Analysis/blob/main/SQL_fixing_date_format.png)

**2. Fixing Inconsistent Names:**
[![Inconsistencies](https://github.com/elenaisil/Global-Sales-Data-Analysis/raw/main/SQL_fixing_inconsistencies.png)](https://github.com/elenaisil/Global-Sales-Data-Analysis/blob/main/SQL_fixing_inconsistencies.png)

**3. Handling Missing Values (Imputation):**
[![Missing Values](https://github.com/elenaisil/Global-Sales-Data-Analysis/raw/main/SQL_missing_values.png)](https://github.com/elenaisil/Global-Sales-Data-Analysis/blob/main/SQL_missing_values.png)

---

## 💡 Key Business Insights
Based on the cleaned data and Tableau dashboard, here are the major findings:

*   **Revenue Concentration:** The business is heavily reliant on Electronics (~$349K)** and **Home & Kitchen (~$257K). Together, these two categories drive the vast majority of the **$1.40M Total Net Revenue**. Underperforming categories like Grocery (~$40K) and Books (~$55K) require a strategic review to see if they are worth the operational effort.
*   **Declining Trend:** The monthly revenue trend shows a volatile pattern with a slight overall decline from 2024 to 2026. While there are seasonal peaks (reaching up to $52K), the "valleys" are getting deeper (dropping to $36K–$38K), pulling the overall average trend line downward.
*   **Operational Anomaly (Returns & Cancellations):** The overall Cancel & Return Rate is 18.4%. The stacked bar chart reveals a systemic operational issue: the rates are almost perfectly uniform across all product categories (ranging from ~16% to ~19%). This strongly suggests the problem is not product quality, but rather external factors like logistics delays, shipping friction, or a confusing checkout process.
*   **Geographic Focus:** The US, UAE, and UK are the primary revenue drivers. The UAE shows disproportionately high revenue compared to its geographic size/expected volume, warranting a check for large B2B clients or localized marketing success.

---

## 📊 Dashboard Preview
![Dashboard Preview](https://github.com/elenaisil/Global-Sales-Data-Analysis/blob/main/Sales-dashboard.png)

---

## 📂 Repository Structure
*   `main_sales.csv`: The final, cleaned dataset used for sales analysis.
*   `returns.csv`: The cleaned dataset containing only returns and cancellations.
*   `sales_project.duckdb`: The DuckDB database file containing all SQL queries, raw tables, and clean tables.
*   `sales_project_documentation.docx`: Detailed documentation of the data cleaning process and exploratory data analysis (EDA).
*  `Global-Sales-Dashboard.twbx`: The Tableau Packaged Workbook containing the interactive dashboard, calculated fields, and visualizations (can be opened directly in Tableau Desktop).
