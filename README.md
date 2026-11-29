# Customer Transaction Risk Monitoring
### Fraud Analytics | Data Quality | Portfolio Monitoring

## 1. Project Overview

An end-to-end fraud analytics and transaction monitoring project developed using Microsoft Excel, Power Query, PivotTables, PivotCharts, and VBA.

The project analyses customer transactions to identify fraud patterns, evaluate merchant and category risk, monitor transaction behaviour, and generate actionable management insights.

## 2. Business Objectives

- Analyse fraudulent and legitimate transactions.
- Monitor fraud rate and financial exposure.
- Identify high-risk merchants and transaction categories.
- Analyse fraud patterns across transaction hours.
- Evaluate customer and geographical risk.
- Implement data quality checks and feature engineering.
- Build an automated management dashboard.

## 3. Dataset

Source files:
- `fraudTrain.csv`
- `fraudTest.csv`

The dataset contains transaction details, customer information, merchant details, transaction amounts, timestamps, geographical attributes, and fraud indicators.

## 4. Technology Stack

| Tool | Application |
|---|---|
| Excel | Analysis and dashboard |
| Power Query | Data transformation |
| PivotTables | Data aggregation |
| PivotCharts | Visualisation |
| Excel Formulas | KPI calculations |
| VBA | Refresh automation |

## 5. Project Components

| Component | Analysis |
|---|---|
| PT01 | Fraud Overview |
| PT02 | Merchant Risk |
| PT03 | Category Risk |
| PT04 | Time Risk |
| PT05 | Customer Risk |
| PT06 | Geographic Risk |
| DQ | Data Quality & Feature Engineering |

## 6. Dashboard KPIs

| Metric | Result |
|---|---:|
| Total Transactions | 555,719 |
| Fraud Transactions | 2,145 |
| Fraud Rate | 0.39% |
| Fraud Amount | 1,133,324.68 |

## 7. Key Insights

- Fraudulent transactions represent approximately 0.39% of total transactions.
- Transaction hours 22 and 23 recorded 550 and 538 fraudulent transactions respectively.
- `shopping_net` and `misc_net` show substantial fraudulent transaction amounts.
- Merchant-level analysis helps identify areas of higher fraud exposure.

## 8. Automation

Implemented a VBA macro named `Refresh_Dashboard` to support workbook refresh operations and streamline dashboard maintenance.

## 9. Repository Structure

```text
Customer-Transaction-Risk-Monitoring/
│
├── 01_Dataset/
├── 02_Workbook/
├── 03_Outputs/
├── 04_Screenshots/
├── 05_Documentation/
└── README.md
```

## 10. Future Enhancements

- SQL-based analytical reporting.
- Python-based exploratory analysis.
- Advanced fraud detection and anomaly analysis.
- Power BI dashboard integration.
- Automated risk monitoring and reporting.

## Disclaimer

This project is developed for educational and portfolio demonstration purposes. The findings are based on historical dataset analysis and do not represent actual financial institution fraud statistics or a production fraud detection system.

---

**Domain:** Financial Services | Fraud Analytics | Risk Monitoring  
**Primary Technology:** Microsoft Excel  
**Automation:** VBA

## Dataset Access

Dataset: Credit Card Transactions Fraud Detection

Source: Kaggle – kartik2112

Download:
https://www.kaggle.com/datasets/kartik2112/fraud-detection

Files required:
- fraudTrain.csv
- fraudTest.csv

Note: Raw dataset files and the Excel workbook are excluded
from this repository because of their large file sizes.

## Project Screenshots

### Management Dashboard
![Customer Transaction Risk Monitoring Dashboard](01_main_dashboard.png)

### Fraud Overview
![Fraud Overview](02_fraud_overview.png)

### Merchant Risk Analysis
![Merchant Risk Analysis](03_merchant_risk.png)

### Category Risk Analysis
![Category Risk Analysis](04_category_risk.png)

### Transaction Time Analysis
![Transaction Time Analysis](05_time_risk.png)

### Data Quality Assessment
![Data Quality Assessment](06_data_quality.png)
