# Credit-Card-Financial-Customer-Analytics-Dashboard
End-to-End SQL + Power BI Project | PostgreSQL · Power BI · DAX · Excel

Overview
An end-to-end Business Intelligence project analyzing 10,000+ weekly credit card transaction and customer records. Built a complete SQL pipeline (PostgreSQL) connected directly to Power BI for automated updates, engineered dynamic DAX measures for customer segmentation and WoW revenue tracking, and delivered a 2-page interactive dashboard uncovering revenue drivers, customer behavior, and credit risk.

Key Findings: Blue & Silver cards drive 93% of transactions · 40–60 age group generates maximum revenue · 6% delinquency rate tracked for credit risk.

🛠️ Tech Stack
Tool	Purpose
PostgreSQL	Database, ETL, SQL transformations
Power BI Desktop	Interactive dashboards & data modeling
DAX	Calculated columns, KPIs, time intelligence
Excel	Data exploration & validation
Git/GitHub	Version control & hosting
📁 Repository Structure
text
credit-card-analytics-dashboard/
├── data/
│   ├── credit_card.csv
│   ├── cust_add.csv
│   └── data_dictionary.md
├── sql/
│   ├── 01_create_tables.sql
│   ├── 02_import_data.sql
│   ├── 03_data_cleaning.sql
│   └── 04_analytics_queries.sql
├── powerbi/
│   ├── Credit_Card_Dashboard.pbix
│   ├── theme.json
│   └── screenshots/
│       ├── financial_dashboard.png
│       └── customer_dashboard.png
├── dax/measures.dax
├── docs/project_report.md
├── README.md
└── LICENSE
🗄️ SQL Pipeline
Schema Creation
sql
CREATE TABLE credit_card (
    client_num INT PRIMARY KEY,
    card_category VARCHAR(20),
    annual_fees DECIMAL(10,2),
    activation_30days DECIMAL(10,2),
    week_start_date DATE,
    total_trans_ct INT,
    total_trans_amt DECIMAL(12,2),
    interest_earned DECIMAL(12,2),
    delinquent_acct VARCHAR(5),
    avg_utilization_ratio DECIMAL(5,3)
);

CREATE TABLE cust_add (
    client_num INT PRIMARY KEY,
    customer_job VARCHAR(50),
    income DECIMAL(12,2),
    cust_satisfaction_score INT,
    education_level VARCHAR(30),
    marital_status VARCHAR(20),
    age INT,
    gender CHAR(1),
    dependent_count INT,
    state_cd VARCHAR(10),
    zipcode VARCHAR(10),
    use_chip VARCHAR(20),
    exp_type VARCHAR(30),
    FOREIGN KEY (client_num) REFERENCES credit_card(client_num)
);
Data Cleaning
sql
-- Remove duplicates
DELETE FROM credit_card
WHERE ctid NOT IN (
    SELECT MIN(ctid) FROM credit_card
    GROUP BY client_num, week_start_date
);

-- Validate nulls
SELECT COUNT(*) FROM credit_card
WHERE client_num IS NULL OR total_trans_amt IS NULL;
Analytics Queries
sql
-- Revenue by card category
SELECT card_category,
       SUM(total_trans_amt) AS total_revenue,
       SUM(interest_earned) AS total_interest,
       COUNT(DISTINCT client_num) AS customers
FROM credit_card
GROUP BY card_category
ORDER BY total_revenue DESC;

-- Income segmentation
SELECT CASE
         WHEN income < 50000 THEN 'Low Income'
         WHEN income <= 100000 THEN 'Medium Income'
         ELSE 'High Income'
       END AS income_group,
       COUNT(*) AS client_count
FROM cust_add
GROUP BY 1;
📐 DAX Measures
dax
-- Core KPIs
Total Revenue = SUM(credit_card[total_trans_amt])
Total Transactions = SUM(credit_card[total_trans_ct])
Total Interest Earned = SUM(credit_card[interest_earned])
Total Client Count = DISTINCTCOUNT(credit_card[client_num])

-- WoW Revenue Growth
WoW Revenue Growth % =
VAR Current = [Total Revenue]
VAR Previous = CALCULATE([Total Revenue], DATEADD('Date'[Date], -7, DAY))
RETURN DIVIDE(Current - Previous, Previous)

-- Customer Segmentation
Income Group =
SWITCH(TRUE(),
    cust_add[income] < 50000, "Low Income",
    cust_add[income] <= 100000, "Medium Income",
    "High Income"
)

Age Group =
SWITCH(TRUE(),
    cust_add[age] < 30, "20-30",
    cust_add[age] < 40, "30-40",
    cust_add[age] < 50, "40-50",
    cust_add[age] < 60, "50-60",
    "60+"
)

-- Risk Analysis
Delinquency Rate =
DIVIDE(
    CALCULATE(DISTINCTCOUNT(credit_card[client_num]),
              credit_card[delinquent_acct] = "Yes"),
    [Total Client Count]
)
📈 Dashboard Pages
Page 1 — Financial Dashboard
KPI Cards: Revenue (55M) · Transaction Amount (45M) · Interest Earned (7.84M) · Transaction Count (656K)

Visuals: Revenue & Transaction Trend by Quarter (combo chart) · Revenue by Expense Type · Revenue by Education Level · Customer Count by Income Group · Customer Count by Gender · Customer Count by Quarter · Revenue by Customer Job · Revenue by Card Category · Revenue by Use Chip · Card Category Summary Table

Page 2 — Customer Analytics Dashboard
KPI Cards: Sum of Income (576M) · Avg Satisfaction (3.19) · Interest Earned (7.84M) · Revenue (55M)

Visuals: Revenue Trend by Year/Quarter/Month/Day/Gender (line) · Revenue by Education Level · Customer Count by Income Group · Customer Count by Quarter · Revenue by Age Group & Gender (butterfly chart) · Revenue by Marital Status · Revenue by Customer Job · Customer Job Summary Table · Customer Count by Gender

🔍 Key Business Insights
#	Insight	Action
1	Blue & Silver cards = 93% of transactions	Focus retention on core tiers
2	40–60 age group = max revenue	Target premium offers & limit increases
3	6% delinquency rate	Proactive credit risk monitoring
4	Married customers = 28M (vs 23M single)	Relationship-based marketing
5	Graduate segment leads with 22M	Tailor products to educated professionals
6	Swipe dominates (~40M vs Chip ~15M)	Maintain POS; drive chip adoption
7	Businessman = top job category	Develop SME-focused products
8	Medium Income = largest base	Upsell to High Income via limit increases
🚀 How to Run
bash
# 1. Clone
git clone https://github.com/yourusername/credit-card-analytics-dashboard.git
cd credit-card-analytics-dashboard

# 2. Setup DB
psql -U postgres -c "CREATE DATABASE credit_card_db;"
psql -U postgres -d credit_card_db -f sql/01_create_tables.sql

# 3. Import data
psql -U postgres -d credit_card_db -c "\copy credit_card FROM 'data/credit_card.csv' CSV HEADER;"
psql -U postgres -d credit_card_db -c "\copy cust_add FROM 'data/cust_add.csv' CSV HEADER;"

# 4. Clean & analyze
psql -U postgres -d credit_card_db -f sql/03_data_cleaning.sql
psql -U postgres -d credit_card_db -f sql/04_analytics_queries.sql

# 5. Open powerbi/Credit_Card_Dashboard.pbix in Power BI Desktop
#    → Update data source to local PostgreSQL → Refresh
📸 Screenshots
Financial Dashboard	Customer Analytics
https://powerbi/screenshots/financial_dashboard.png	https://powerbi/screenshots/customer_dashboard.png
📊 Data Model
text
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   Date Table    │     │   cust_add      │     │ Card Category   │
│  (week_start)   │────►│  (Customer Dim) │◄───►│  (Dimension)    │
└────────┬────────┘     └────────┬────────┘     └─────────────────┘
         │                       │
         └───────────┬───────────┘
                     ▼
            ┌─────────────────┐
            │  credit_card    │
            │  (Fact Table)   │
            └─────────────────┘
