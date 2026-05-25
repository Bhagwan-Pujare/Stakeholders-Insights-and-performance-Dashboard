# 📊 Stakeholders Insights & Performance Dashboard (Tableau)

An interactive, enterprise-grade executive BI solution built using **Tableau Desktop**. This dashboard delivers deep analytical clarity into investor portfolios, asset distributions, premium timelines, and organizational profitability to empower strategic stakeholders and C-suite executives.

---

## 💼 Executive Summary & Business Insights

The **Stakeholders Insights and Performance Dashboard** aggregates complex corporate financial metrics into an intuitive, interactive canvas. It bridges the gap between raw ledger records and executive decision-making by tracking strategic financial KPIs:

* **Asset Maximization:** Tracks equity distributions and value created by individual underwriters/insurers.
* **Operational Efficiency:** Analyzes historical cost-to-profit ratios to optimize bottom-line performance.
* **Demographic Profiling:** Correlates stakeholder age and geographical tenure against portfolio profitability.

---

## 🛠️ Dashboard Architecture & Structure

The underlying workbook connects to a unified relational model (`Finance Sheet (Finance record)`) and spans the following highly tailored analytical worksheets, combined into a centralized executive dashboard:

### 1. Portfolio & Asset Allocation
* **Assets Under Management by Stakeholder:** Evaluates total equity held across diverse strategic investors.
* **Equity Value Created:** Quantifies capital appreciation and performance output over time.
* **Share Holding Distribution:** Provides a precise visual breakdown of ownership weights and corporate equity stakes.

### 2. Operational Metrics & Efficiency
* **Cost Ratio vs Profitability:** A scatter/trend vector plot that highlights structural efficiency by contrasting asset costs against bottom-line revenue.
* **Highest Value Created by Insurer:** Benchmarks institutional underwriting partners to identify top-performing carriers.
* **Premium Over Time & Total Premium:** Gauges long-term revenue velocity and premium renewal trends across standard intervals.

### 3. Stakeholder Demographics & Geographies
* **Average Age of Stakeholders:** Identifies demographic concentrations and aging patterns across premium tranches.
* **Profitability by City and Tenure:** A multi-dimensional cross-tab/map plotting localized financial performance against client loyalty years.

---

## 🚀 Key Technical Tableau Features Implemented

* **Dynamic Filtering Panels:** Context-aware `Filter` modules allow seamless slicing across locations, tenure bands, and insurer cohorts.
* **Aggregated Calculations:** Optimized calculations for portfolio-wide fields, including `Avg age`, `Assets(Equity)`, and `Highest Value Created`.
* **Clean UI Layout:** Designed using structured vertical/horizontal containers, explicit alignment padding, and a desaturated palette fit for corporate reporting.

---

## 📁 Repository Configuration

```text
├── Tableau Project.twb         # Primary Tableau Workbook file (XML configuration)
├── data/                       # Source files / Finance Sheet Extracts (Optional)
└── README.md                   # Project documentation & insight summary (This file)
