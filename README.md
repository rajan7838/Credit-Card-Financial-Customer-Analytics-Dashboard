# Credit-Card-Financial-Customer-Analytics-Dashboard
End-to-End SQL + Power BI Project | PostgreSQL · Power BI · DAX · Excel

Overview
An end-to-end Business Intelligence project analyzing 10,000+ weekly credit card transaction and customer records. Built a complete SQL pipeline (PostgreSQL) connected directly to Power BI for automated updates, engineered dynamic DAX measures for customer segmentation and WoW revenue tracking, and delivered a 2-page interactive dashboard uncovering revenue drivers, customer behavior, and credit risk.

Key Findings: Blue & Silver cards drive 93% of transactions · 40–60 age group generates maximum revenue · 6% delinquency rate tracked for credit risk.

Overview: End-to-end BI project analyzing 10,000+ weekly credit card transaction & customer records using PostgreSQL, Power BI, DAX, and Excel.

SQL Pipeline: Built schema, imported data, cleaned duplicates/nulls, and ran analytical queries in PostgreSQL connected directly to Power BI for automated refresh.

DAX Measures: Engineered dynamic measures using SWITCH, CALCULATE, FILTER, and DATEADD for income/age segmentation, WoW revenue growth, and delinquency rate.

Financial Dashboard: KPI cards (Revenue 55M, Transaction Amount 45M, Interest 7.84M, Transactions 656K) plus visuals for card category, expense type, job, chip usage, and quarterly trends.

Customer Dashboard: KPIs (Income 576M, Avg Satisfaction 3.19) plus visuals for age/gender revenue, marital status, education, job, and quarterly customer counts.

Key Insight 1: Blue & Silver cards drive 93% of transactions — focus retention on core tiers.

Key Insight 2: 40–60 age group generates maximum revenue — target premium offers and limit increases.

Key Insight 3: 6% delinquency rate tracked for proactive credit risk monitoring.

How to Run: Clone repo → create DB → import CSVs → run SQL scripts → open .pbix in Power BI → refresh data source.

Repository: Includes data/, sql/, powerbi/, dax/, docs/, screenshots, README, and MIT License.
