# E-Commerce Orders & Sales Target Analysis (Power BI)

An interactive three-page Power BI report analyzing 2023 e-commerce order performance, sales manager target attainment, order channels, and customer demographics across 14 countries for a Bengaluru-headquartered mobile accessories company.

---

## Business Objectives
- Evaluate 2023 revenue and order volume against assigned annual targets across sales teams and individual sales managers.
- Identify top-performing sales managers, Point-of-Contact (POC) gaps, and revenue distribution across digital order sources.
- Analyze geographic revenue concentration, customer gender split, product category performance, and non-ordering customer segments.

---

## Dataset & Data Model
- **Source File:** `case-study-orders-dataset-power-bi-1715772996.xlsx`
- **Core Tables:**
  - `Orders`: Order ID, Customer ID, Order Date, Order Value, Order Source, Sales POC, and Manager mappings.
  - `Customers`: Customer ID, Gender, Age, Country (14 countries), and Customer Category (`A`–`E`).
  - `Sales Targets`: 2023 annual revenue targets by Sales Team (`Alpha`, `Beta`, `Delta`, `Epsilon`, `Gamma`) and Sales Manager.
- **Data Preparation & Modeling:**
  - Cleaned and standardized table relationships in Power BI Desktop across `Orders`, `Customers`, and `Sales Targets`.
  - Built calculated columns and DAX measures for KPI tracking and target variance analysis.

---

## Key DAX Measures & Calculations
- **Total Orders:** Distinct count of orders placed in 2023.
- **Total Sales:** Total order revenue (`~12M` overall).
- **Average Order Value (AOV):** Average revenue per order.
- **DidNotOrder & `% Customers Did Not Order`:** Identifies registered customers with zero orders (`41.88%` overall inactive rate across customer segments).
- **Sales Difference & `% Target Completion`:** Compares actual sales against 2023 targets at the manager and team levels (`-21.70K` average sales variance).

---

## Report Pages & Key Insights

### 1. Sales Targets & POC
![Sales Targets & POC](Screenshot%20(3422).png)
- **Team Targets:** `Beta` (~`1.9M`) and `Delta` (~`1.7M`) carry the highest 2023 sales targets among the five sales teams.
- **Manager Attainment:** Tracks actual sales vs. target and average `% target completion` (`80%–110%` range) across all sales managers, alongside `Sales Difference` filtering (`-21.70K` average variance) and POC target bucket counts.

### 2. Manager & Source Revenue
![Manager & Source Revenue](Screenshot%20(3423).png)
- **Top Sales Managers:** `Noah Meier` (`1.40M`) and `Benjamin Chen` (`1.03M`) lead revenue generation by a wide margin compared to the rest of the sales team (`0.15M`–`0.54M`).
- **Order Channels:** Total revenue (`12M`) is evenly distributed across all four acquisition channels — **App** (`26.14%`), **Website** (`25.34%`), **WhatsApp** (`24.61%`), and **Other** (`23.91%`).

### 3. Customer Demographics
![Customer Demographics](Screenshot%20(3424).png)
- **Geographic Concentration:** The **USA** (`4.3M`) is the largest market, followed by **France** (`1.6M`), **Spain** (`1.4M`), **India** (`1.4M`), and **Australia** (`1.0M`).
- **Gender & Category Split:** Revenue is balanced evenly between Female (`50.04%`, `6M`) and Male (`49.96%`, `6M`) customers, and fairly consistent across Categories `A`–`D` (`3.0M`–`3.1M` each).
- **Customer Retention Opportunity:** `41.88%` of registered customers did not place an order in 2023 (`39.86%` Female, `43.93%` Male), with Category `E` showing `100.00%` non-ordering customers.

---

## Tools Used
- **Power BI Desktop** (Power Query, Data Modeling, DAX, Interactive Visuals & Custom Theme Formatting)
- **Microsoft Excel** (Source Dataset)

---

## How to View the Report
1. Download `E-commerce orders case study Final.pbix` from this repository.
2. Open the file in **Power BI Desktop** to explore interactive slicers, cross-filtering, and underlying DAX formulas.
