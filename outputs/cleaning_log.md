# Cleaning Log

## Project

Business Data Cleaning, Validation & Excel Reporting

---

# 1. Issues Identified

## Text Quality Issues

* Leading spaces
* Trailing spaces
* Multiple consecutive spaces
* Mixed capitalization
* Inconsistent category names
* Inconsistent ship mode values
* Inconsistent order status values

---

## Date Quality Issues

* Missing order dates
* Missing ship dates
* Invalid date formats
* Text values stored as dates
* Ship dates occurring before order dates

---

## Missing Value Issues

* Missing region values
* Missing ship mode values
* Missing discount values

---

## Duplicate Issues

### Exact Duplicates

Rows containing identical values across all fields.

### Duplicate Order IDs

Order IDs appearing multiple times with conflicting information such as:

* Different sales values
* Different discounts
* Different statuses
* Different shipping information

---

## Financial Data Issues

* Missing discount values
* Negative discounts
* Discounts exceeding business limits
* Sales calculation mismatches
* Profit calculation inconsistencies

---

# 2. Cleaning Actions Performed

## Text Cleaning

Applied:

* TRIM
* Find & Replace
* Standardized capitalization
* Removed extra spaces
* Removed unwanted characters

---

## Date Cleaning

Applied:

* Date conversion
* Date validation checks
* Date format standardization

Standard format used:

```text
YYYY-MM-DD
```

---

## Missing Value Handling

### Region

Action:

```text
Missing Region → Unknown
```

### Ship Mode

Action:

```text
Missing Ship Mode → Unknown
```

### Discount

Action:

```text
Missing Discount → 0
```

Only applied when other sales fields were valid.

---

# 3. Business Rules Applied

## Rule 1

Missing Region

Action:

```text
Filled as Unknown
Flagged in quality report
```

---

## Rule 2

Missing Ship Mode

Action:

```text
Filled as Unknown
Flagged in quality report
```

---

## Rule 3

Negative Discount

Action:

```text
Marked Invalid
```

---

## Rule 4

Discount Above Allowed Range

Action:

```text
Marked Invalid
```

---

## Rule 5

Cancelled Orders

Action:

```text
Excluded from completed sales summary
```

---

## Rule 6

Failed Payments

Action:

```text
Excluded from completed sales summary
```

---

## Rule 7

Refunded Orders

Action:

```text
Included in refund analysis
Reported separately
```

---

## Rule 8

Ship Date Before Order Date

Action:

```text
Flagged Invalid Shipping Record
```

---

# 4. Calculated Fields Created

* cleaned_discount
* calculated_sales
* calculated_profit
* profit_margin
* shipping_delay_days
* order_month
* order_year
* data_quality_flag

---

# 5. Duplicate Handling Logic

## Exact Duplicate Rows

Action:

```text
Reviewed and removed after verification
```

Summary recorded in Data Quality Report.

---

## Duplicate Order IDs With Conflicts

Action:

```text
Retained
Flagged for manual review
```

Reason:

Potential business transactions may require investigation.

---

# 6. Records Removed

Document:

* Number of exact duplicates removed
* Reason for removal

---

# 7. Records Flagged

Flag categories:

* Invalid Discount
* Invalid Date
* Shipping Error
* Duplicate Order ID
* Missing Critical Data

---

# 8. Assumptions

1. Discount values represent percentages.
2. Missing discounts can be replaced with zero when supported by other fields.
3. Business rules override inconsistent source-system values.
4. Flagged records should remain available for audit purposes.

---

# 9. Limitations

* Some duplicate conflicts require business review.
* Source-system validation rules were not available.
* Historical corrections could not be verified externally.
* Automated cleaning cannot resolve all business exceptions.

---

# 10. Conclusion

The dataset was successfully standardized, validated, and prepared for business reporting. All significant data quality issues were documented, and potentially risky records were retained with appropriate flags for future review.
