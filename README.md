# 📊 Churn Analysis & Customer Intelligence

An end-to-end data analytics and customer intelligence pipeline designed for a subscription-based OTT platform. This project extracts multi-table relational data from SQLite/MySQL databases into Python, performs data cleaning, feature engineering, and exploratory data analysis (EDA), and translates behavioral metrics into actionable retention strategies.

---

## 🎯 Business Problem
In a competitive subscription landscape (OTT, SaaS, E-commerce), customer retention is critical to sustaining recurring revenue. The objective of this project is to analyze customer demographics, subscription tiers, and customer support escalations to answer three core business questions:
1. **Who** is churning or is at high risk of leaving?
2. **Why** are subscribers canceling their plans?
3. **When** is the "danger zone" during a customer's lifecycle?

---

## 🛠️ Tech Stack
* **Databases:** SQLite (`customer_churn.db`), MySQL (`churn_db`)
* **Data Extraction & ORM:** `sqlite3`, `SQLAlchemy`, `PyMySQL`
* **Data Manipulation & Analysis:** `Python`, `Pandas`, `NumPy`
* **Data Visualization:** `Matplotlib`, `Seaborn`
* **Reporting & Export:** Microsoft Excel (`exported_churn_data.xlsx`), PowerPoint

---

## 🗄️ Database Schema
The analysis integrates three relational tables from the `customer_churn` database:

| Table Name | Description | Key Columns |
| :--- | :--- | :--- |
| **`db_customer`** | Customer demographic and geographic attributes. | `customerid`, `name`, `country`, `state`, `gender`, `dob`, `interests`, `pincode` |
| **`db_subscription`** | Plan tiers, contract structures, billing, and churn metrics. | `customerid`, `subscription_start_date`, `subscription_type`, `renewal_date`, `plan_type`, `contract_type`, `cancellation_date`, `cancellation_reason`, `monthly_charges`, `cltv`, `churn_score` |
| **`db_support`** | Customer service interactions, complaints, and satisfaction. | `customerid`, `complaint_date`, `escalations`, `csat_score`, `col_1`, `comment` |

---

## 🔄 Project Workflow & Methodology

### 1. Database Integration & ETL
* Connected to the local SQLite database (`customer_churn.db`) and migrated all three tables (`db_customer` [21 rows], `db_subscription` [21 rows], `db_support` [9 rows]) into a MySQL database (`churn_db`) using `SQLAlchemy` and `PyMySQL`.

### 2. Data Cleaning & Standardization
* **Schema & Null Handling:** Renamed `name` to `customer_name` and dropped sparse/irrelevant columns (`interests`, `pincode`, `col_1`, `comment`).
* **Data Type Conversion:** Parsed string dates (`dob`, `subscription_start_date`, `renewal_date`, `cancellation_date`, `complaint_date`) into `datetime64[ns]` format.
* **Value Standardization:** Cleaned whitespace and unified inconsistent gender labels (`Men` $\rightarrow$ `Male`, `Women` $\rightarrow$ `Female`).
* **Missing Value Imputation:** Imputed missing `country` fields based on customer `state` values (mapping `Kathmandu` to `Nepal` and Indian states to `India`).
* **Deduplication:** Resolved one-to-many join inflation in `db_support` by calculating `complaint_count` per user and retaining the latest support record prior to merging.

### 3. Feature Engineering
* **`churn_flag`:** Binary target indicator (`1` if `cancellation_date` is present, `0` otherwise).
* **`active_tenure_days`:** Calculated exact customer lifespan in days from `subscription_start_date` to `cancellation_date` (or current date for active users).
* **`churn_risk`:** Segmented subscribers into `Low` (`< 50`), `Moderate` (`50–69`), and `High` (`>= 70`) risk tiers based on `churn_score`.
* **Ordinal Encoding:** Mapped categorical tiers (`plan_type`, `contract_type`, `churn_risk`) into ordered numerical values for correlation analysis.

### 4. Exploratory Data Analysis & Visualizations
* Built line charts, bar plots, pie charts, correlation heatmaps, pairplots, and multi-dimensional `catplot` grids to evaluate churn across time, geography, plan tiers, and support escalations.
* Exported the cleaned, merged dataset to Excel (`exported_churn_data.xlsx`) for downstream BI reporting.

---

## 📈 Key Insights & Metrics

* **Overall Churn vs. Retention:** 
  * Notebook Output (Merged View): **34.8% Churn Rate** vs. **65.2% Retention Rate**.
  * Unique Subscriber Baseline: **28.6% Churn Rate** vs. **71.4% Retention Rate**.
* **Plan Tier Vulnerability:** **Basic plan** subscribers exhibit the highest churn rate at **66.67%**, compared to **25.00%** for **Premium** and **22.22%** for **Standard** plans.
* **Contract Type Disparity:** **Monthly** subscribers churn at **55.6%**—nearly **6.7x higher** than **Annual** subscribers (**8.3%**).
* **Support Escalation Impact:** There is a strong positive correlation (**0.72**) between support `escalations` and `churn_flag`, with an overall escalation rate of **21.74%**.
* **Revenue & Tenure Metrics:**
  * **True Overall ARPU:** ₹18.85
  * **Average Active Tenure:** ~1,451 – 1,540 days
  * **Monthly Revenue Lost / At Risk:** ₹103.92 (merged) / ₹73.94 (unique cohorts), representing **~18%** revenue leakage and **2,047** in lost CLTV.
* **Temporal & Geographic Hotspots:** Peak cancellations occurred in **September 2024**, with **Karnataka** emerging as the most heavily impacted region.

---

## 💡 Business Recommendations & Action Items
1. **Contract Migration Strategy:** Incentivize high-risk **Monthly** subscribers to upgrade to **Annual** contracts through targeted discounts or bundled perks to curb the 55.6% monthly churn rate.
2. **Proactive Support Intervention:** Flag customers with escalated support tickets (`escalations = Y`) and low CSAT scores for immediate outreach by retention specialists before cancellation occurs.
3. **Regional & Tier Investigation:** Audit service quality, pricing changes, and technical issues in **Karnataka** and within the **Basic** tier around September 2024.
4. **High-Value Cohort Prioritization:** Focus retention campaigns on `High` and `Moderate` churn-risk users ranked by **CLTV** via personalized email, SMS, and phone follow-ups.

---

## 🚀 How to Run the Project

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd Churn_Analysis_And_Customer_Intelligence
   ```
2. **Install required dependencies:**
   ```bash
   pip install numpy pandas matplotlib seaborn sqlalchemy pymysql openpyxl
   ```
3. **Configure Database Credentials:**
   * Ensure MySQL Server is running locally on port `3306`.
   * Update `mysql_password` and `sqlite_file_path` in the second code cell of `Churn_Analysis_And_Customer_Intelligence.ipynb`.
4. **Execute the Notebook:**
   * Run all cells sequentially in Jupyter Notebook or JupyterLab to replicate the ETL pipeline, KPI calculations, and visualizations.

---
