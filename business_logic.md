# Business Logic & KPI Definitions

## 1. Fraud Indicator
- `is_fraud = 0`: Legitimate transaction.
- `is_fraud = 1`: Fraudulent transaction.

## 2. Key Performance Indicators

| KPI | Calculation |
|---|---|
| Total Transactions | Count of transaction IDs |
| Fraud Transactions | Sum of fraud indicators |
| Fraud Rate | Fraud Transactions / Total Transactions |
| Fraud Amount | Sum of transaction amounts where is_fraud = 1 |

## 3. Transaction Segmentation

| Feature | Business Logic |
|---|---|
| Transaction Hour | Hour extracted from transaction timestamp |
| Transaction Date | Date extracted from transaction timestamp |
| Customer Age | Age at transaction date |
| Amount Band | Low, Medium, High, Very High |
| High Value Flag | 1 when transaction amount ≥ 500 |
| Fraud Amount | Transaction amount for fraudulent records; otherwise 0 |

## 4. Analytical Dimensions
- Merchant-level fraud exposure.
- Transaction category analysis.
- Hourly fraud distribution.
- Customer-level fraud monitoring.
- Geographical fraud distribution.

## 5. Important Note

Segmentation thresholds are project-defined analytical assumptions, not approved institutional fraud policies.