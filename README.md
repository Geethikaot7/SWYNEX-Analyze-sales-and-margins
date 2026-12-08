# Retail Sales and Margin Analysis

## Project Overview

This project focuses on analyzing retail sales and profitability to understand business performance across different months, regions, and product categories.

Using Python and Pandas, the cleaned retail transaction dataset is analyzed to calculate net sales, costs, gross profit, profit margins, and return rates. The results are organized into analytical summaries and exported into an Excel workbook for reporting and business insights.

## Objectives

- Analyze overall retail sales performance.
- Calculate net sales and gross profit.
- Evaluate gross profit margins across categories and regions.
- Identify monthly sales and profitability trends.
- Analyze product return rates.
- Generate meaningful business insights from the data.

## Tools and Technologies

- **Python** – Data analysis and calculations
- **Pandas** – Data manipulation and aggregation
- **NumPy** – Numerical calculations and conditional operations
- **Matplotlib / Seaborn** – Data visualization
- **Jupyter Notebook** – Analysis environment
- **Microsoft Excel** – Reporting and result presentation
- **GitHub** – Project documentation and version control

## Dataset Description

The project uses a fictional retail transaction dataset containing the following columns:

| Column | Description |
|---|---|
| order_id | Unique transaction identifier |
| date | Transaction date |
| region | Sales region |
| category | Product category |
| quantity | Number of units sold |
| unit_price | Selling price per unit |
| unit_cost | Cost per unit |
| returned | Return indicator (0 or 1) |

The cleaned dataset from the previous task is used as the input for this analysis.

## Business Metrics and Formulas

The following metrics are calculated:

**1. Net Sales**

Net Sales = Quantity × Unit Price

Returned transactions are excluded from net sales.

**2. Cost**

Cost = Quantity × Unit Cost

Cost associated with returned transactions is excluded.

**3. Gross Profit**

Gross Profit = Net Sales − Cost

**4. Gross Margin Percentage**

Gross Margin % = (Gross Profit / Net Sales) × 100

When net sales are zero, the margin is reported as N/A.

**5. Return Rate**

Return Rate = (Number of Returned Valid Transactions / Total Valid Transactions) × 100

## Analysis Performed

- Overall sales and profitability analysis.
- Monthly sales and gross profit analysis.
- Region-wise sales performance.
- Category-wise profitability analysis.
- Month, region, and category-level combined analysis.
- Return rate analysis.
- Validation and reconciliation checks.

## Validation and Testing

The analysis includes the following validation scenarios:

- **Normal case:** Verify calculations using valid input data.
- **Empty input case:** Check the behavior when no records are available.
- **Invalid input case:** Check that invalid return indicators outside 0 and 1 are detected.
- **Reconciliation:** Compare transaction-level totals against aggregated analysis results.

## Key Business Insights

The analysis is intended to identify:

- The month with the highest net sales.
- The best-performing product category.
- The region contributing the highest revenue.
- Categories with stronger gross profit margins.
- Periods or categories with higher return rates.

Actual numerical findings are documented after analyzing the dataset.

## Project Structure

```text
Retail-Sales-Margin-Analysis/
│
├── retail-sales-clean.csv
├── retail-sales-raw.csv
├── Retail Sales Margin Analysis.ipynb
├── Analysis-template.xlsx
├── README.md
│
└── evidence/
    ├── Dataset_preview.png
    ├── Dataset_overview.png
    ├── sales_calculations.png
    ├── cost_calculations.png
    ├── gross_profit_calculations.png
    ├── margin_pct_calculations.png
    ├── monthly_analysis.png
    ├── category_analysis.png
    ├── region_analysis.png
    ├── final_analysis.png
    ├── findings_01.png
    └── findings_02.png
     
```

## Deliverables

- Jupyter Notebook containing the complete analysis.
- Excel workbook containing analytical summaries.
- Cleaned retail dataset used as input.
- Evidence screenshots of the analysis and validation.
- Project documentation.

## Assumptions and Limitations

- The dataset is fictional and intended for practice purposes.
- Returned transactions are excluded from net sales and cost calculations.
- Return rate is calculated using transaction counts.
- The analysis is based on the supplied dataset and its documented business rules.
- Findings should not be interpreted as actual business performance.

## Conclusion

This project demonstrates the application of Python-based data analysis techniques to evaluate retail sales, profitability, and return patterns. The analysis transforms transaction-level data into structured business metrics that can support data-driven decision-making.

---

**Project Category:** Data Analytics  
**Author:** Geetika Dasari
