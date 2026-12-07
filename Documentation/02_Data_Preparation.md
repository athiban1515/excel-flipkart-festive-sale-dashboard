# Data Preparation

## 1. Overview

Data preparation involved understanding the transaction dataset and creating additional calculated fields required for business analysis.

Excel calculated columns were used to derive sales metrics, discounts, customer membership indicators, and date-related information.

## 2. Calculated Columns

The following eight calculated columns were created in the dataset.

| Calculated Column | Purpose |
|---|---|
| Gross Item Value | Calculates the original product value using Quantity × Unit List Price. |
| Total Discount | Combines product, coupon, bank, and SuperCoins discounts. |
| Net Sales Amount | Calculates the final sales amount after deducting total discounts from Gross Item Value. |
| GMV | Calculates Gross Merchandise Value using Selling Price × Quantity. |
| Festival Savings | Captures total discounts applicable during the sale period. |
| Transaction Flag | Assigns a value of 1 to each transaction record for transaction counting. |
| Plus/VIP Flag | Identifies transactions associated with Plus or VIP membership customers. |
| Month Number | Extracts the month number from the transaction date for chronological sorting and analysis. |

## 3. Business Logic

The calculated fields use the following logic:

- **Gross Item Value:** Quantity multiplied by Unit List Price.
- **Total Discount:** Sum of all applicable discount components.
- **Net Sales Amount:** Gross Item Value minus Total Discount.
- **GMV:** Selling Price multiplied by Quantity.
- **Festival Savings:** Total Discount when the record belongs to the sale period; otherwise, zero.
- **Transaction Flag:** A constant value of 1 for each transaction record.
- **Plus/VIP Flag:** A value of 1 for Plus or VIP membership customers and 0 for others.
- **Month Number:** Extracted using the transaction date to support month-wise sorting.

## 4. Outcome

These calculated columns provided additional measures and indicators for the subsequent analysis.

They were used in Pivot Tables, KPI summaries, and dashboard charts to explore sales performance, discounts, transactions, and customer behavior.
