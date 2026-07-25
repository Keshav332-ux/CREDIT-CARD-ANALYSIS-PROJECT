# 💳 Credit Card Transaction Analysis Dashboard

A comprehensive **Credit Card Transaction Analysis** project developed using **SQL** and **Power BI** to provide business stakeholders with actionable insights into customer behavior, transaction trends, revenue generation, and overall credit card performance.

---

## 📌 Project Overview

This project aims to develop a **dynamic weekly dashboard** that enables real-time monitoring and analysis of credit card transactions. The dashboard helps financial institutions track important business metrics, identify customer spending patterns, and support data-driven decision-making. :contentReference[oaicite:1]{index=1}

---

## 🎯 Objectives

- Analyze weekly credit card transaction data.
- Monitor key business performance indicators (KPIs).
- Track customer demographics and spending behavior.
- Compare current week performance with previous weeks.
- Generate interactive dashboards for business reporting.
- Provide insights for strategic decision-making.

---

## 🛠️ Tech Stack

- **SQL (PostgreSQL/MySQL)** – Data storage and querying
- **Power BI** – Dashboard creation and visualization
- **DAX (Data Analysis Expressions)** – Calculated columns and measures
- **CSV Files** – Data source

---

## 📂 Project Workflow

### 1. Data Collection
- Obtain customer and transaction datasets in CSV format.
- Import the datasets into SQL Database.

### 2. Database Preparation
- Create SQL tables.
- Import CSV files into SQL.
- Validate and clean the data.

### 3. Data Processing
- Connect SQL Database to Power BI.
- Perform data cleaning and transformation.
- Create relationships between tables.

### 4. Data Modeling
Develop calculated columns and measures using DAX for:

- Revenue
- Age Groups
- Income Groups
- Weekly Revenue
- Previous Week Revenue
- Week Number
- KPI Calculations

:contentReference[oaicite:2]{index=2}

---

## 📊 Dashboard Features

The dashboard provides interactive visualizations for:

- 💰 Total Revenue
- 💳 Total Transaction Amount
- 📈 Interest Earned
- 👨‍👩‍👧 Revenue by Gender
- 💳 Revenue by Card Category
- 🌎 Revenue by State
- 📅 Weekly Revenue Trends
- 📈 Week-over-Week (WoW) Analysis
- 📌 Activation Rate
- ⚠️ Delinquent Rate

---

## 📈 Key Performance Indicators (KPIs)

- Total Revenue
- Total Interest Earned
- Total Transaction Amount
- Activation Rate
- Delinquent Rate
- Weekly Revenue
- Previous Week Revenue
- Week-over-Week Growth

---

## 🧮 DAX Calculations

Some important DAX calculations implemented include:

- Age Group Classification
- Income Group Classification
- Revenue Calculation
- Current Week Revenue
- Previous Week Revenue
- Week Number Calculation

These measures enable dynamic filtering and real-time KPI updates within the dashboard. :contentReference[oaicite:3]{index=3}

---

## 📌 Business Insights

The dashboard helps answer business questions such as:

- Which customer segment generates the highest revenue?
- Which states contribute the most to overall revenue?
- Which card categories are most frequently used?
- How does weekly revenue compare with previous weeks?
- What is the overall activation rate?
- What is the delinquency rate?
- Which gender contributes more towards total revenue?

Example insights from the dataset include:

- Overall Revenue: **57M**
- Total Interest Earned: **8M**
- Total Transaction Amount: **46M**
- Male customers contribute higher revenue than female customers.
- Blue and Silver cards contribute approximately **93%** of transactions.
- Texas, New York, and California together contribute around **68%** of total revenue.
- Overall Activation Rate: **57.5%**
- Overall Delinquent Rate: **6.06%**

:contentReference[oaicite:4]{index=4}

---

## 📁 Repository Structure

```
Credit-Card-Transaction-Analysis/
│
├── Dataset/
│   ├── customer.csv
│   └── transactions.csv
│
├── SQL/
│   ├── create_tables.sql
│   ├── import_data.sql
│   └── queries.sql
│
├── PowerBI/
│   └── Credit_Card_Dashboard.pbix
│
├── Images/
│   ├── Dashboard.png
│   └── Overview.png
│
├── README.md
└── LICENSE
```

---

## 🚀 How to Run

1. Clone the repository.

```bash
git clone https://github.com/yourusername/Credit-Card-Transaction-Analysis.git
```

2. Import the CSV datasets into your SQL database.

3. Execute the SQL scripts to create and populate the tables.

4. Open the Power BI (.pbix) file.

5. Update the SQL Server connection if required.

6. Refresh the dataset.

7. Explore the interactive dashboard.

---

## 📷 Dashboard Preview

> Add screenshots of your Power BI dashboard here.

Example:

```
Images/
    Dashboard.png
```

---

## 📚 Skills Demonstrated

- SQL
- Power BI
- Data Cleaning
- Data Modeling
- Data Visualization
- DAX
- Business Intelligence
- KPI Development
- Dashboard Design
- Data Analytics

---

## 🎯 Future Improvements

- Live database connectivity.
- Predictive analytics using Machine Learning.
- Customer churn prediction.
- Fraud detection model.
- Automated weekly report generation.
- Power BI Service deployment.
- Row-Level Security (RLS).
- Drill-through and tooltip pages.

---

## 👨‍💻 Author

**Keshav Tibriwalla**

B.Tech Electrical Engineering  
Delhi Technological University (DTU)
