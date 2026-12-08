# Business Insights

## 1. Overview

This document summarizes the key findings from the Flipkart Festive Sale analysis using the Excel dashboard and its supporting Pivot Tables.

The analysis covers sales performance, product categories, payment methods, merchants, geographical regions, and customer segments.

## 2. Dataset Summary

| Metric | Value |
|---|---:|
| Transaction Records | 10,000 |
| Unique Orders | 5,899 |
| Unique Customers | 5,118 |
| Unique Products | 2,457 |
| Transaction Date Range | 23 Sep – 2 Oct 2026 |

## 3. Key Business Findings

### Sales Performance

- Total GMV was approximately **₹225.23 million**.
- Net Sales Amount was approximately **₹218.51 million**.
- Festival Savings amounted to approximately **₹41.24 million**.
- The dataset covers only ten days, so the monthly figures should not be interpreted as a complete monthly or long-term sales trend.

### Product Category Performance

- Smartphones generated approximately **₹122.41 million** in Net Sales Amount.
- Smartphones contributed around **56% of total Net Sales Amount**, making them the leading product category.
- Electronics and Home Appliances followed with approximately ₹45.87 million and ₹41.39 million respectively.
- Fashion and Beauty & Toys contributed a comparatively smaller share.

### Payment Analysis

- UPI recorded the highest number of successful transactions, with **3,847 transactions**.
- Cash on Delivery followed with 1,946 successful transactions.
- UPI accounted for approximately 42.1% of the 9,137 successful transaction records.

### Bank Analysis

- HDFC Bank recorded the highest transaction count with 2,176.
- Axis Bank followed closely with 2,156 transactions.
- These two banks accounted for a significant share of the bank-wise transaction activity.

### Merchant Analysis

- Flipkart recorded the highest Merchant Transaction Amount at approximately **₹104.86 million**.
- Amazon followed with approximately ₹38.03 million.
- Flipkart contributed around 50.3% of the total Merchant Transaction Amount represented in this analysis.

### Regional Performance

- The South zone recorded the highest GMV at approximately **₹61.26 million**, contributing around 27.2% of total GMV.
- West and North followed with approximately ₹43.39 million and ₹39.80 million respectively.
- Among the cities analyzed, Indore recorded the highest GMV at approximately ₹16.67 million.

### Customer and Membership Analysis

- Male customers accounted for approximately 34.1% of GMV.
- The Prefer not to say category contributed approximately 33.9%.
- Female customers contributed approximately 32.0%.
- Regular customers accounted for approximately 58.3% of GMV, followed by Plus Members at 30.6% and VIP Members at 11.1%.

### Top Products

The five highest-GMV products were:

1. iPhone – ₹32.59 million
2. POCO X Series – ₹31.57 million
3. Samsung Galaxy A Series – ₹31.51 million
4. Motorola Edge – ₹30.42 million
5. Laptop – ₹13.59 million

The top four products were smartphone-related categories or product lines, highlighting the strong contribution of smartphones to overall GMV.

## 4. Key Takeaways

- Smartphones were the strongest contributor to Net Sales Amount.
- UPI was the leading payment method among successful transactions.
- Flipkart recorded the highest merchant transaction amount in the dataset.
- The South zone led regional GMV performance.
- The top-performing products were dominated by smartphone product lines.

These findings help identify the major contributors to sales and transaction activity within the analyzed dataset.

## 5. Metric Interpretation Notes

- **Customer Count:** The KPI Pivot Table counts Customer ID records (10,000), not distinct customers. The dataset contains 5,118 unique customers.
- **Plus/VIP Share:** The value 4,123 represents Plus/VIP flagged transaction records. It is not a distinct-customer percentage.
- **Return Rate:** The KPI Pivot Table displays 280 return-flagged records. This is a count, not a percentage.
- **Data Source:** The workbook identifies its source as Synthetic Demo Data. The findings are for portfolio and learning purposes and should not be treated as actual Flipkart business results.
