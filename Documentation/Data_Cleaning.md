# Data Cleaning Process

## Objective

The objective of the data cleaning process was to improve data quality, remove inconsistencies, and prepare the dataset for analysis and visualization.

---

## Data Type Validation

Assigned appropriate data types to all columns based on the nature of the data:

- Text
- Date
- Numeric

---

## Amount Column Standardization

The Amount column contained a mixture of currency and numeric formats.

Actions Taken:

- Removed formatting inconsistencies.
- Converted all records into a consistent numeric format.
- Validated calculations after conversion.

---

## Handling Missing Order Dates

Identified 1,203 missing values in the Order_Date column.

Actions Taken:

- Determined the available date range using MIN() and MAX().
- Generated a date series within the identified range.
- Populated missing Order_Date records using the generated date sequence.

---

## Missing Value Treatment

Numeric columns with missing values were completed using Median imputation.

| Column | Value Used |
|----------|----------|
| Discount_Pct | 12.6 |
| Price_per_Box | 3.28 |
| Marketing_Spend | 78.85 |
| Boxes_Shipped | 114 |

Median was selected because it is less sensitive to outliers than the mean.

---

## Text Standardization

Cleaned text fields using:

- TRIM()
- PROPER()
- CLEAN()

This ensured consistent formatting and removed unwanted spaces and characters.

---

## Data Validation

Data quality was verified using:

- COUNTBLANK()
- Power Query Column Quality
- Power Query Column Distribution
- Power Query Column Profile

### Final Result

- Valid Values: 100%
- Error Values: 0%
- Empty Values: 0%
