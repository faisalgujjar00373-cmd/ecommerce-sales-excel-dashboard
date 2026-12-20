# E-Commerce Sales & Customer Performance Dashboard (Excel)

An interactive Business Intelligence dashboard built in **Microsoft Excel** to analyze **250,000 e-commerce orders** across **49,673 unique customers** (2020–Sep 2023). The report tracks revenue performance, return losses, customer churn, and high-value segments to support practical business decisions.

## Dashboard Preview

![E-Commerce Sales & Customer Performance Dashboard](dashboard.png)

## Project Overview

- **Dataset Scope:** 250,000 orders | 49,673 unique customers | 4 product categories (Clothing, Books, Electronics, Home)
- **Time Period:** January 2020 – September 2023 *(September 2023 is a partial month)*
- **Goal:** Monitor sales trends, quantify the financial impact of returns, identify top revenue drivers, and measure customer churn across segments.

## Key KPIs

| Metric | Value | Note |
| :--- | ---: | :--- |
| **Gross Revenue** | $190.91M | Total order value before returns |
| **Net Revenue** | $114.07M | Revenue retained after returns |
| **Average Order Value (AOV)** | $763.64 | Gross revenue per order |
| **Avg Spend per Customer** | $3,843.31 | Historical gross spend per unique customer |
| **Return Rate** | 40.31% | Share of orders returned |
| **Customer Churn Rate** | 20.01% | Churned customer share |

## Key Business Insights

- **$76.84M Lost to Returns:** Return rates remain near 40% across every product category. Measured in dollars, **Books ($23.02M)** and **Clothing ($22.99M)** drive **~60%** of total return losses, followed by **Electronics ($15.51M)** and **Home ($15.32M)**.
- **Recovery Opportunity (~$10.1M):** Reducing the overall return rate from **40.3% to 35%** can recover **~$10.1M** in net revenue (~$1.9M for every 1 percentage point reduction).
- **Top Revenue Drivers:** **Clothing ($57.28M)** and **Books ($57.00M)** contribute **~60%** of gross revenue. By age group, **46+ buyers ($89.8M)** lead with **47%** of total sales, followed by **26–45 ($71.7M)** and **18–25 ($29.4M)**.
- **Steady Monthly Performance:** Plotting a continuous timeline (2020–Sep 2023) shows sales holding steady around **~$4.3M/month**. The lower **Sep 2023** point reflects incomplete month data rather than a real seasonal drop.
- **Uniform Churn Across Segments:** Customer churn sits close to **20%** across all age groups (`18–25`: 20.92%, `26–45`: 19.76%, `46+`: 19.92%) and payment methods.
- **Top Customers:** The highest-spending customer ID (`35424`) generated **$16.86K** in lifetime gross spend, with the top 10 ranging down to **$14.16K** (`28852`).

## Recommendations

1. **Prioritize Returns in Books & Clothing:** Audit product quality, sizing guides, descriptions, and packaging in these two categories first—since they represent ~60% of the $76.84M loss.
2. **Track a 35% Return-Rate Target:** Even a 5-point reduction (~1% drop at a time) delivers meaningful revenue recovery without increasing ad spend.
3. **Retain 46+ Buyers & Run Broad Win-Back Tests:** Protect the core 46+ segment (47% of revenue) with loyalty offers, while testing general retention campaigns since churn is evenly spread across demographics.

## Dashboard Features

- **6 Executive KPI Cards** for instant business health tracking
- **Interactive Slicers:** Filter by **Year** (2020–2023), **Gender**, **Age Group** (18–25, 26–45, 46+), and **Payment Method** (Cash, Credit Card, Crypto, PayPal)
- **Visual Breakdowns:** Continuous monthly revenue trend, revenue by category, revenue by age group, return loss (`$`) by category, churn by age group, and top 10 customers by lifetime spend

## Tools & Approach

- **Microsoft Excel** — Interactive dashboard design, KPI layout, and executive insights
- **Power Query** — Data cleaning, formatting, and preparation
- **Data Model & Power Pivot** — Handling 250,000 rows efficiently and building PivotTable calculations
- **Data Quality Check (Partial-Year Bias Fix):** Replaced an aggregated Jan–Dec line chart (which made Oct–Dec look artificially low because 2023 ends in September) with a continuous 2020–Sep 2023 monthly timeline for accurate trend reading

## Repository Contents

- `dashboard.png` — Final high-resolution screenshot of the dashboard
- `README.md` — Project documentation, KPIs, insights, and recommendations

## Author

**Muhammad Faisal** — Data Analyst (Excel, Power BI & SQL)
- GitHub: [github.com/faisalgujjar00373-cmd](https://github.com/faisalgujjar00373-cmd)
- LinkedIn: [linkedin.com/in/muhammad-faisal-analytics](https://www.linkedin.com/in/muhammad-faisal-analytics)
