# madhusmitabarik_2511622_part1_data_cleaning

# Part 1 – Business Data Cleaning, Validation & Excel Reporting

## Project Overview

This project focuses on cleaning, validating, and analyzing retail order data exported from multiple internal systems. The raw dataset contained data quality issues including inconsistent text formatting, duplicate records, missing values, invalid discounts, date inconsistencies, and calculation mismatches.

The objective was to produce a clean, analysis-ready dataset and generate business-friendly reports for management review.

---

## Repository Structure

```text
part1_data_cleaning/
├── data/
│   ├── raw_orders.xlsx
│   └── cleaned_orders.xlsx
├── outputs/
│   ├── data_quality_report.xlsx
│   ├── pivot_summary.xlsx
│   └── cleaning_log.md
├── screenshots/
│   ├── raw_data_preview.png
│   ├── cleaned_data_preview.png
│   ├── pivot_summary_1.png
│   └── pivot_summary_2.png
└── README.md
```

---

## Objectives

* Preserve raw source data
* Clean and standardize text fields
* Validate and standardize dates
* Identify and handle duplicate records
* Apply business validation rules
* Create calculated business metrics
* Generate data quality reports
* Build pivot-based management summaries

---

## Data Cleaning Activities

### Text Standardization

The following fields were cleaned:

* customer_name
* segment
* region
* state
* city
* category
* sub_category
* ship_mode
* payment_status
* order_status

Cleaning actions:

* Removed leading/trailing spaces
* Removed extra internal spaces
* Standardized capitalization
* Corrected inconsistent category naming
* Removed unwanted special characters where applicable

### Date Validation

Fields validated:

* order_date
* ship_date

Checks performed:

* Missing dates
* Invalid date formats
* Non-date text values
* Ship date earlier than order date

Additional field created:

* shipping_delay_days

---

## Business Rules Applied

| Rule                         | Action Taken                           |
| ---------------------------- | -------------------------------------- |
| Missing Region               | Filled with "Unknown"                  |
| Missing Ship Mode            | Filled with "Unknown"                  |
| Missing Discount             | Replaced with 0 when valid             |
| Negative Discount            | Flagged Invalid                        |
| Discount Above Allowed Range | Flagged Invalid                        |
| Failed Payments              | Excluded from completed sales analysis |
| Cancelled Orders             | Excluded from completed sales analysis |
| Refunded Orders              | Reported separately                    |
| Ship Date Before Order Date  | Flagged Invalid                        |

---

## Calculated Columns Created

| Column              | Description                          |
| ------------------- | ------------------------------------ |
| cleaned_discount    | Standardized discount                |
| calculated_sales    | Quantity × Unit Price × (1−Discount) |
| calculated_profit   | Sales − Cost                         |
| profit_margin       | Profit ÷ Sales                       |
| shipping_delay_days | Shipping delay                       |
| order_month         | Month extracted from order date      |
| order_year          | Year extracted from order date       |
| data_quality_flag   | Clean / Warning / Invalid            |

---

## Reports Generated

### Data Quality Report

Contains:

* Missing value summary
* Duplicate summary
* Invalid discount summary
* Date issue summary
* Order status issue summary
* Sales/profit mismatch summary
* Final clean vs flagged records

### Pivot Summary Report

Includes:

* Sales by region
* Profit by region
* Sales by category
* Sales by sub-category
* Order count by ship mode
* Profit margin by customer segment
* Refunded/cancelled orders by region
* Monthly sales trend

---

## Key Findings

* Multiple text inconsistencies were identified and standardized.
* Missing values were handled using business-approved rules.
* Duplicate records were detected and documented.
* Invalid discounts and shipping anomalies were flagged.
* Data quality indicators were added for future monitoring.

---

## Assumptions

* Discount values are stored as decimal percentages.
* Missing discounts can be treated as zero when other sales fields are valid.
* Invalid records remain in the dataset but are flagged for review.
* Business rules provided by management take precedence over source-system values.

---

## Limitations

* Some conflicting duplicate Order IDs require manual business review.
* Historical source-system errors cannot be fully resolved without additional reference data.
* Assumptions were applied where business documentation was unavailable.

---

## Deliverables

* cleaned_orders.xlsx
* data_quality_report.xlsx
* pivot_summary.xlsx
* cleaning_log.md

