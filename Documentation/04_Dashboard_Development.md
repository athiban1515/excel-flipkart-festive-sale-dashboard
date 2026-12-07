# Dashboard Development

## 1. Overview

An interactive Excel dashboard was developed to present key business metrics and analytical findings in a single view.

The dashboard combines KPI cards, Pivot Charts, and slicers to make business performance easier to understand and explore.

## 2. Dashboard Layout

A dedicated Dashboard worksheet was created with the following design elements:

- Custom dashboard background and layout.
- Header section with project title.
- Dedicated area for KPI cards.
- Organized sections for charts and visual analysis.
- Separate panel for interactive slicers.
- Hidden worksheet gridlines and headings for a cleaner presentation.

## 3. KPI Cards

Five KPI cards were created to display key business metrics:

1. Total GMV
2. Festival Savings
3. Plus/VIP Share
4. Total Customers
5. Return Rate

The KPI values are linked to the KPI Summary Pivot Table, allowing them to update when the underlying analysis is filtered.

## 4. Dashboard Charts

Nine charts were added to visualize different aspects of business performance:

- Net Sales Trend
- Category-wise Sales
- Transactions by Payment Mode
- Top Five Transaction Banks
- Top Five Merchants by Amount
- GMV by Zone
- Top Cities by GMV
- Customer Gender Distribution
- Top Five Products by Sales

Chart formatting, titles, labels, legends, and positioning were adjusted to improve readability and presentation.

## 5. Interactive Slicers

Two slicers were added to the dashboard:

- State
- Zone

Both slicers were connected to the relevant Pivot Tables.

This allows users to filter the analysis dynamically and explore business performance across different geographical segments.

## 6. Testing and Validation

The dashboard was tested to confirm that:

- Both slicers filter the relevant Pivot Tables.
- KPI cards update based on the selected filters.
- Connected charts respond to slicer selections.
- The dashboard displays the filtered results correctly.

## 7. Implementation Scope

The dashboard was developed using Excel features without VBA automation.

The following optional features were not implemented:

- Automated refresh button.
- Last refreshed date and time display.
- Full-screen and editable-mode toggle buttons.

## 8. Outcome

The completed dashboard provides an interactive view of sales, transactions, customers, products, and regional performance.

Users can explore the data through KPI cards, charts, and slicers without manually modifying the underlying Pivot Tables.
