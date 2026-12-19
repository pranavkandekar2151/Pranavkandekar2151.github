# A Beginner's Guide to Data Cleaning

Data cleaning is the process of checking and improving data before using it for analysis. Good-quality data makes results more reliable.

## Common issues

### Missing values
Some records may have blank fields. First understand why values are missing, then choose a suitable approach, such as correcting the source or clearly documenting exclusions.

### Duplicate records
Repeated rows can distort counts and summaries. Check which columns identify a unique record before removing duplicates.

### Inconsistent formats
Dates, names and units may be stored in different formats. Standardise them so that records can be compared correctly.

## A simple workflow
1. Keep an unchanged copy of the original data.
2. Inspect column names, data types and sample rows.
3. Check for missing values and duplicates.
4. Standardise formats and document changes.
5. Recheck the cleaned data before analysis.

**Remember:** never silently change data when the reason for a change is unclear. Keep a record of the decisions you make.
