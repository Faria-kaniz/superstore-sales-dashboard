# Superstore Sales Dashboard

An Excel dashboard analyzing sales, profit, and discounting patterns across a 2,000-order retail dataset. Built to practice the core workflow of a data analyst: taking raw transactional data, structuring it for analysis, and turning it into a report a business stakeholder could actually use.

![Dashboard](images/dashboard.png)

## Overview

The dataset covers three years of orders (2023–2025) across four regions, three product categories, and three customer segments, with realistic sales, profit, and discount figures. The workbook is organized into four sheets:

- **Raw Data** – the full 2,000-row dataset, filterable and formatted as a working table
- **Pivot Tables** – sales and profit broken down by region, category, segment, and month
- **Dashboard** – KPI summary cards and four charts giving an at-a-glance view of performance
- **Insights** – key takeaways and recommendations drawn from the analysis

## Key Findings

- Revenue grew year over year, with a consistent Q4 spike driven by seasonal demand.
- Discounts above 30% are strongly associated with unprofitable order lines, particularly in the Furniture category — margin erodes faster than the extra volume makes up for.
- Regions differ meaningfully in discounting behavior: some hold pricing discipline while others discount much more heavily, which shows up directly in regional profit margins.
- Technology and Office Supplies carry the healthiest margins overall, while certain Furniture sub-categories (e.g. Tables) are consistently a drag on profit.

## Tools Used

Excel (pivot-style summary tables built with SUMIFS/COUNTIFS formulas, conditional formatting, native charts), with the underlying dataset generated and structured in Python.

## Files

- `superstore_sales.csv` – raw dataset
- `Superstore_Sales_Dashboard.xlsx` – the full dashboard workbook

## Notes

This project uses a synthetic dataset built to reflect realistic retail sales patterns (seasonality, discount-driven margin erosion, regional pricing differences), so the analysis techniques and findings mirror what you'd expect from real transactional data.
