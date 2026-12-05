# Data Cleaning Report: Online Retail Dataset

**Author:** Janarthanan M | **Task:** WeIntern Week 2, Task 1

## Summary
- Raw data: 541,909 rows x 8 columns
- Cleaned data: 522,483 rows x 10 columns
- Rows removed: 19,426 (3.6%)

## Decisions made
1. **Missing Description (1,454 rows): dropped.** These rows were adjustments with zero price, so they have no sales value.
2. **Missing CustomerID (135,080 rows): filled with 'Guest'.** About a quarter of the data. Dropping it would discard genuine sales.
3. **Duplicates (5,268 rows): dropped (kept first).** Exact repeats of the same transaction line.
4. **Column names:** converted to snake_case. **Data types:** invoice_date converted to datetime; IDs kept as text.
5. **Invalid records: removed.** Cancelled invoices ('C'), quantity <= 0, unit price <= 0 and non-product stock codes (postage, fees, manual entries).
6. **Outliers: capped with the IQR rule (1.5 x IQR).** Bulk orders are real sales, so rows were kept and only the extreme values were limited.
7. **Encoding:** country label-encoded as country_code (mapping saved in country_code_mapping.csv).
8. **New column:** total_sales = quantity x unit_price.

## Step-by-step row count
| step                | action                                                                        |   rows_before |   rows_after |   rows_removed |
|:--------------------|:------------------------------------------------------------------------------|--------------:|-------------:|---------------:|
| 3. Missing values   | Dropped rows with missing Description; filled missing CustomerID with 'Guest' |        541909 |       540455 |           1454 |
| 4. Duplicates       | Dropped exact duplicate rows                                                  |        540455 |       535187 |           5268 |
| 6a. Invalid records | Removed cancelled, non-positive quantity/price and non-product rows           |        535187 |       522504 |          12683 |

## Before vs After
|                                     | Before cleaning   | After cleaning   |
|:------------------------------------|:------------------|:-----------------|
| Rows                                | 541909            | 522483           |
| Columns                             | 8                 | 10               |
| Total missing values                | 136534            | 0                |
| Missing CustomerID                  | 135080            | 131352           |
| Missing Description                 | 1454              | 0                |
| Duplicate rows                      | 5268              | 0                |
| Cancelled invoices (start with 'C') | 9288              | 0                |
| Rows with Quantity <= 0             | 10624             | 0                |
| Rows with UnitPrice <= 0            | 2517              | 0                |
| Quantity outliers (IQR)             | 58619             | 0                |
| UnitPrice outliers (IQR)            | 39627             | 0                |
| InvoiceDate data type               | object            | datetime64[ns]   |

## Output files
- cleaned_online_retail.csv
- country_code_mapping.csv
- data_cleaning_report.md
