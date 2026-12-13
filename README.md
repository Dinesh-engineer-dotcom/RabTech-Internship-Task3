# RabTech-Internship-Task3
Data ingestion, cleaning, missing-value analysis, outlier detection, and feature engineering using Python and Pandas on a 20K+ student health survey dataset.
# Task 3: Data Ingestion, Cleaning & Preprocessing with Pandas

## Project Overview
This project focuses on data ingestion, cleaning, and preprocessing using Python and Pandas. The dataset contains student health survey responses, and the objective is to identify data-quality issues, handle missing values, inspect potential outliers, and create meaningful features.

## Dataset Information
- **Dataset:** Student Health Survey (YRBS 2023)
- **Records:** 20,103
- **Original Columns:** 35
- **Final Columns:** 37
- **Format:** CSV

## Tools & Technologies
- Python
- Pandas
- NumPy
- Jupyter Notebook

## Project Workflow

### 1. Data Ingestion
- Loaded the raw CSV dataset using Pandas.
- Inspected the dataset structure and sample records.

### 2. Data Inspection
- Examined data types and statistical summaries.
- Identified missing values.
- Checked duplicate records.
- Inspected unique categorical and numerical values.

### 3. Data Cleaning
- Checked categorical values for inconsistent formatting.
- Verified duplicate rows and record numbers.
- Preserved unanswered survey responses rather than introducing artificial values.
- Inspected numerical values for potential data-quality issues.

### 4. Missing Value Analysis
- Identified 110,556 missing cells.
- Calculated missing-value percentages.
- Preserved missing survey responses because unanswered questions should not be treated as actual answers.

### 5. Outlier Detection
- Applied the Interquartile Range (IQR) method.
- Identified potential outliers in survey weights.
- Preserved survey weights without arbitrary removal or modification.

### 6. Feature Engineering
Created two additional features:
- `survey_response_count`: Counts the non-missing survey fields for each record.
- `survey_completion_percentage`: Calculates the percentage of available survey fields.

Date-based and profit-margin features were not applicable because the dataset does not contain date, revenue, or cost columns.

### 7. Final Validation
- Verified dataset dimensions.
- Checked duplicate records.
- Reviewed missing values.
- Validated newly engineered features.

## Final Results

| Metric | Result |
|---|---:|
| Total Records | 20,103 |
| Original Columns | 35 |
| Final Columns | 37 |
| New Features | 2 |
| Duplicate Rows | 0 |
| Duplicate Record Numbers | 0 |
| Missing Cells Preserved | 110,556 |

## Project Deliverables
- `Task3_Student_Health_Cleaning.ipynb` – Complete data cleaning and preprocessing notebook.
- `clean_dataset.csv` – Final cleaned and standardized dataset.

## Key Learning Outcomes
- Data ingestion using Pandas.
- Missing-value analysis and handling.
- Duplicate detection.
- Data type and categorical consistency checks.
- Outlier detection using IQR.
- Feature engineering.
- Exporting processed datasets to CSV.

## Conclusion
Successfully completed data ingestion, cleaning, preprocessing, feature engineering, and final validation on a student health survey dataset containing over 20,000 records.

**Internship:** RabTech Academy – Data Analytics Internship  
**Task:** Task 3 – Data Ingestion, Cleaning & Preprocessing with Pandas
