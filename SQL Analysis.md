# SQL Analysis – Customer Segmentation & RFM Analysis

## Purpose of SQL

I used SQL Server as the initial data preparation and validation layer for my Online Retail project. My objective was to combine two years of retail transaction data, standardize important fields, check data quality, and prepare a consistent dataset for further analysis using Python and Power BI.

Why SQL Instead of Python?

I chose SQL for the initial data preparation because it allowed me to work directly with a large dataset in a structured database environment. I used it to combine tables, inspect data quality, identify duplicates, and standardize data types before moving to Python.

I then used Python for more advanced data manipulation, RFM calculations, and customer segmentation.

## Operations Performed Through SQL

### 1. Data Inspection
Examined table structures, column names, data types, and sample records to understand the dataset.

### 2. Data Consolidation
Combined the two yearly retail datasets into a single table using `UNION ALL`, retaining all transaction records.

### 3. Data Type Standardization
Converted date and price fields into appropriate data types to ensure consistency during further analysis.

### 4. Data Quality Checks
Examined missing values, duplicate records, and invalid data entries to identify potential data quality issues.

### 5. Data Validation
Verified successful date and price conversions and checked the consolidated record count.

### 6. Data Export
Exported the consolidated dataset into CSV format for further processing in Python.

## Sample SQL Query – Data Consolidation

The following query combines the two yearly datasets into one consolidated table.

```sql
SELECT *
INTO RetailCombined
FROM Year1_Clean

UNION ALL

SELECT *
FROM Year2_Clean;
```

## Output

The SQL operations produced a consolidated dataset containing **1,055,238 transaction records** from both years of retail data.

The resulting dataset was exported as a CSV file and used as the input for Python-based data cleaning, customer-level RFM calculations, and segmentation.

**Output file:** `RetailCombined.csv`

Refer to [`RetailCombined.csv`](RetailCombined.csv) in the repository to view the consolidated dataset.
