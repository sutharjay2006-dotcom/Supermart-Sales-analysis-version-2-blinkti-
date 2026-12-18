# BlinkIT Grocery Sales Dashboard

**Student:** Jay  
**Tool used:** Microsoft Excel  
**Project type:** Grocery Retail Sales Analysis

## 1. Project Overview

This project analyzes BlinkIT grocery sales data using Excel dashboards. The dashboards help explore sales performance across product categories, outlet types, outlet locations, and item fat content, along with key sales and visibility metrics.

## 2. Dataset

- **Records:** 8,523 product/outlet records
- **Fields:** 13 populated data fields, including item fat content, item identifier, item type, outlet establishment year, outlet identifier, outlet location, outlet size, outlet type, item visibility, item weight, sales, rating, and cleaned weight.
- **Workbook:** `Supermarket Sales Analysis Dashboard (V.2)(1).xlsx`

## 3. Data Preparation

- Reviewed the dataset fields and prepared the data for analysis in Excel.
- Used the `Clean weight` field alongside the original item weight.
- Built dashboard summaries and visualizations from the sales, product, and outlet fields.

*Specific handling of missing values, duplicates, and cancelled/returned orders is not documented in the workbook screenshots.*

## 4. KPI Definitions

- **Total Sales:** Sum of sales across all records.
- **Average Sales:** Mean sales value per record.
- **Average Visibility:** Average item visibility.
- **Top 4 Product Categories Sales %:** Sales contribution of the four leading categories as a share of total sales.
- **Median Sales:** Middle sales value when records are ordered by sales.
- **Maximum / Minimum Sales:** Highest and lowest sales values in the dataset.
- **Correlation (Visibility & Sales):** Correlation coefficient between item visibility and sales.

## 5. Dashboard Preview

### Dashboard 1: Overall Sales & Category Performance

Highlights:
- Total Sales: **₹12,01,681.49**
- Average Sales: **140.99**
- Average Visibility: **6.61%**
- Top 4 product categories account for **50.60%** of sales.
- Compares category sales and sales contribution across outlet types.

### Dashboard 2: Product Visibility, Fat Content & Sales Contribution

Highlights:
- Visibility and sales correlation: **-0.00131496**, indicating virtually no linear relationship in this dataset.
- Compares Low Fat and Regular item sales across outlet identifiers.
- Shows sales contribution by product category and outlet grouping.

### Dashboard 3: Sales Distribution & Outlet Analysis

Highlights:
- Maximum Sales: **₹266.89**
- Average Sales: **₹140.99**
- Median Sales: **₹143.01**
- Minimum Sales: **₹31.29**
- Displays average sales by product category, outlet location tier, and outlet type.
- Includes sales variation limits of **₹-43.90 to ₹323.37** as displayed in the dashboard.

## 6. Key Findings

1. The four leading product categories contribute **50.60%** of total sales, so category performance is concentrated among a smaller group of categories.
2. The visibility-sales correlation is approximately **-0.0013**, suggesting item visibility alone has almost no linear association with sales in this dataset.
3. Average sales are **140.99**, while the median is **143.01**, giving a quick view of the typical sales value and overall distribution.
4. Outlet types and location tiers show different sales patterns in the dashboard charts.

## 7. Recommendations

1. Review the top-performing categories and ensure their stock levels meet demand.
2. Investigate lower-performing categories and outlets to identify opportunities for assortment or promotion improvements.
3. Avoid using item visibility as the only factor for sales decisions; consider price, product type, outlet characteristics, and promotions as well.
4. Compare outlet performance using consistent sales measures before deciding where to focus operational improvements.

## 8. How to Use the Dashboard

- Open the Excel workbook and navigate to the dashboard sheets.
- Use the available charts and summary metrics to compare product categories, outlet types, and outlet locations.
- If slicers or filters are present in the workbook, apply them to explore specific segments.

## 9. Limitations

- The dashboard summarizes the supplied dataset and does not establish cause-and-effect relationships.
- The correlation value measures linear association only.
- The workbook screenshots do not specify a date range or document the full data-cleaning process.
- Recommendations are exploratory and should be validated with additional business context before implementation.

## 10. Files

- `Supermarket Sales Analysis Dashboard (V.2)(1).xlsx` – Excel workbook and analysis dashboards.
---
**Created as an Excel data analytics project.**
