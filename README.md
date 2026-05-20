# Financial Data Analysis & Expense Tracking System

> Analyze realistic monthly income and expenses, track category-wise spending, compare budget vs actual, forecast future expenses, and test salary-change scenarios.

---

## Project Overview

This project is a complete end-to-end **Financial Data Analysis & Expense Tracking System** for college submission. It uses a realistic synthetic personal finance dataset from **January 2023 to December 2025** and covers data cleaning, exploratory data analysis, Excel reporting, trend forecasting, scenario analysis, and Power BI-style dashboard images.

| Metric | Value |
|---|---:|
| Total Records | 1,446 transactions |
| Date Range | Jan 2023 - Dec 2025 |
| Total Income | ₹3.06M |
| Total Expenses | ₹2.19M |
| Total Savings / Investments | ₹3.39L |
| Savings Rate | 11.1% |
| Highest Spending Category | Housing |
| 6-Month Expense Forecast | ₹3.83L |
| Salary +10% Surplus Impact | ₹9.1K per month |

---

## Technologies Used

| Tool | Purpose |
|---|---|
| Python 3.11 | Data processing, cleaning, analysis, forecasting |
| pandas / numpy | Data manipulation |
| matplotlib / seaborn | Chart generation |
| statsmodels | Expense trend forecasting |
| openpyxl | Excel workbook generation |
| pillow | Dashboard image rendering |
| Jupyter Notebooks | Interactive analysis |
| Excel | Expense tracking, budget tables, scenario analysis |
| HTML/CSS/SVG | Dashboard pages used as Power BI replacement |

---

## Project Structure

```text
Financial-Expense-Tracking-System/
├── data/
│   ├── financial_expenses_raw.csv
│   ├── financial_expenses_cleaned.csv
│   ├── expense_forecast_6months.csv
│   └── Financial_Expense_Analysis.xlsx
├── notebooks/
│   ├── 01_data_cleaning_eda.ipynb
│   └── 02_expense_trend_analysis.ipynb
├── outputs/
│   ├── 01_monthly_spending_trend.png
│   ├── 02_category_wise_expenses.png
│   ├── 03_budget_vs_actual.png
│   ├── 04_income_expense_savings.png
│   ├── 05_payment_method_analysis.png
│   ├── 06_yoy_expense_comparison.png
│   ├── 07_correlation_heatmap.png
│   ├── 08_need_want_split.png
│   ├── 09_raw_monthly_expenses.png
│   ├── 10_expense_moving_average.png
│   ├── 11_trend_diagnostics.png
│   ├── 12_expense_forecast.png
│   ├── 13_forecast_bar.png
│   ├── 14_salary_scenario_analysis.png
│   └── dashboard_images/
│       ├── 01_executive_finance_dashboard.png
│       ├── 01_executive_finance_dashboard.html
│       ├── 02_expense_category_dashboard.png
│       ├── 02_expense_category_dashboard.html
│       ├── 03_budget_scenario_dashboard.png
│       ├── 03_budget_scenario_dashboard.html
│       ├── 04_trend_forecast_dashboard.png
│       ├── 04_trend_forecast_dashboard.html
│       └── dashboard_metrics.json
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Excel Workbook

`data/Financial_Expense_Analysis.xlsx` contains:

| Sheet | Description |
|---|---|
| Summary | High-level KPI summary |
| Raw Data | Full cleaned transaction dataset |
| Monthly Summary | Income, expenses, savings, variance by month |
| Category Summary | Category-wise actual, budget, variance |
| Budget vs Actual | Monthly category budget comparison |
| Scenario Analysis | Salary-change and expense-cut what-if cases |

---

## Dashboard Images

The project uses generated dashboard images and HTML pages instead of a Power BI `.pbix` file.

| Dashboard | Content |
|---|---|
| `01_executive_finance_dashboard` | KPIs, monthly trend, top category spend, core insights |
| `02_expense_category_dashboard` | Category mix, need/want split, payment methods, budget table |
| `03_budget_scenario_dashboard` | Budget variance and salary-change scenario analysis |
| `04_trend_forecast_dashboard` | Historical spending and next 6-month forecast |

Open any `.html` file in `outputs/dashboard_images/` to view the dashboard page, or use the `.png` files for submission screenshots.

---

## Key Insights

1. **Housing** is the highest spending category across the full period.
2. The current savings rate is **11.1%**, supported by regular investments and emergency-fund transfers.
3. Budget variance is **₹-12.2K**, showing the difference between planned budgets and actual spending.
4. Next 6-month forecasted expenses total **₹3.83L**.
5. The salary scenario shows that a **10% salary increase** improves monthly surplus by about **₹9.1K**.

---

## Dataset

The dataset is synthetic but realistic, designed for academic demonstration. It includes monthly income, expenses, savings/investments, category budgets, payment methods, merchants, and scenario-ready fields.

---

## Author

**Financial Data Analysis & Expense Tracking System**  
*A complete analytics project covering Python, Excel, forecasting, scenario analysis, and dashboard design.*
