# Atteal Financial Reporting Pipeline

## Overview

This repository contains an automated financial analytics pipeline for **Atteal Inc.** that ingests monthly **PDF bank statements**, extracts and normalizes transaction data, categorizes financial activity, and generates structured financial reports.

The goal of the project is to transform raw bank statements into **actionable financial insights**, including:

* Monthly and annual Profit & Loss (P&L)
* Cash flow summaries
* Category-level expense and revenue tracking
* Revenue breakdowns by client (heuristic-based)
* Clean, auditable transaction datasets

This project is designed to be **repeatable, transparent, and extensible**, serving as the foundation for future accounting, forecasting, and operational analytics.

---

## Key Features

* Automated ingestion of monthly PDF bank statements
* Robust table extraction using `tabulizer`
* Standardized transaction schema across statements
* Rule-based transaction categorization (Revenue, COGS, OpEx, Financing)
* Expense-positive and revenue-positive accounting logic
* Generation of CSV-based financial reports
* Clear separation between raw data, processed data, and outputs

---

## File Structure

The repository is structured as follows:

```
├── data/
│   ├── raw/                # Original PDF bank statements (not committed)
│   ├── processed/          # Normalized transaction-level data
│
├── outputs/
│   ├── merged_transactions.csv
│   ├── category_totals.csv
│   ├── pnl_monthly.csv
│   ├── pnl_annual.csv
│   ├── cashflow_monthly.csv
│   └── revenue_by_client_month.csv
│
├── scripts/
│   └── statement_pipeline.R   # Main ETL + reporting pipeline
│
├── README.md
└── atteal-finance.Rproj
```

> **Note:** Raw PDF statements are intentionally excluded from version control for privacy and security reasons.

---

## Data Pipeline Overview

1. **Ingestion**

   * Loads all PDF bank statements from a specified directory.
   * Infers statement month from file names.

2. **Extraction**

   * Extracts tabular transaction data using `tabulizer`.
   * Filters out non-transaction tables.

3. **Normalization**

   * Standardizes columns (date, description, debit, credit, balance).
   * Converts monetary values into numeric format.
   * Merges all months into a single transaction dataset.

4. **Categorization**

   * Applies rule-based keyword matching to assign:

     * Financial category
     * P&L group (Revenue, COGS, OpEx, Other)
     * Cash flow group (Operating, Financing)

5. **Aggregation & Reporting**

   * Produces category totals
   * Generates monthly and annual P&L
   * Builds cash flow summaries
   * Estimates revenue breakdown by client (heuristic)

---

## Outputs

All outputs are written as CSV files to the `outputs/` directory:

* `merged_transactions.csv` – fully normalized transaction-level dataset
* `category_totals.csv` – totals by transaction category
* `pnl_monthly.csv` – monthly Profit & Loss
* `pnl_annual.csv` – annual Profit & Loss
* `cashflow_monthly.csv` – operating vs financing cash flows
* `revenue_by_client_month.csv` – revenue by client (pattern-based)

These files are suitable for:

* Accounting review
* Spreadsheet analysis
* Dashboarding (Power BI, Tableau, Excel)
* Auditing and reconciliation

---

## Requirements

* R (≥ 4.2)
* Java (required for `tabulizer`)
* R packages:

  * `tidyverse`
  * `lubridate`
  * `janitor`
  * `stringr`
  * `readr`
  * `fs`
  * `tabulizer`

---

## Limitations & Assumptions

* PDF statements must contain **machine-readable tables** (not image-only scans).
* Client and service attribution is heuristic-based and depends on transaction descriptions.
* Full Balance Sheet accuracy requires external data (e.g., AR/AP, loan schedules).
* Labor efficiency and retention metrics require supplementary operational datasets.

---

## Future Extensions

Planned or possible enhancements include:

* Integration with invoicing and job-level datasets
* Automated client retention and cohort analysis
* Labor efficiency metrics (revenue per labor hour)
* Forecasting and budgeting modules
* Automated HTML/PDF financial reports via Quarto or R Markdown

---

## Statement on AI / LLM Usage

Portions of the codebase were developed with the assistance of AI tools for refactoring, optimization, and documentation clarity. All logic, structure, and financial interpretations were reviewed and validated by the project author.

No sensitive financial data was shared with external tools.

---

## Author

**Gadiel David Flores**
Founder & Operator, Atteal Inc.
B.Sc. Mathematics & Statistics (Computer Science minor)
University of Toronto

