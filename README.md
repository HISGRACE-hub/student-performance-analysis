# 🎓 Student Performance Analysis — Excel Project

## Project Overview

This project involves cleaning and analysing a secondary school student performance dataset. The goal was to identify data quality issues, clean the data, and generate insights about academic performance across subjects, gender, and class groups.

-----

## Dataset

- **Source:** Simulated school dataset (Greenfield Secondary School)
- **Academic Year:** 2024/2025
- **Fields include:** Student Name, Gender, Date of Enrollment, Subject Scores (Mathematics, English, Biology, Chemistry, Economics), Class

-----

## Workbook Structure (5 Sheets)

|Sheet                        |Description                                                |
|-----------------------------|-----------------------------------------------------------|
|**Dirty Data**               |Original raw dataset with all data quality issues intact   |
|**Issues_To_Fix**            |Log of every issue identified and the method used to fix it|
|**Cleaned Data**             |Fully corrected and standardized dataset                   |
|**Analysis**                 |Subject-level and gender-based performance analysis        |
|**Findings & Recommendation**|Key insights and recommendations for school management     |

-----

## Data Quality Issues Found & Fixed

|# |Issue                                                |Fix Applied                       |
|--|-----------------------------------------------------|----------------------------------|
|1 |Inconsistent gender labels (M, male, MALE, Female)   |Standardized all to Male / Female |
|2 |Invalid score — Mathematics score of 150 (max is 100)|Flagged and documented as an error|
|3 |Score entered as text — “seventy” in English column  |Converted to numeric value (70)   |
|4 |Negative score — Economics score of -10              |Flagged as invalid entry          |
|5 |Score entered as percentage — “53%” in Mathematics   |Converted to plain number (53)    |
|6 |Missing values in Biology and Chemistry columns      |Identified and documented         |
|7 |Mixed date formats (DD/MM/YYYY, text, YYYY-MM-DD)    |Standardized to DD/MM/YYYY        |
|8 |Completely blank row in the middle of the dataset    |Removed                           |
|9 |Duplicate student record (Emeka Nwachukwu)           |Identified and removed duplicate  |
|10|Inconsistent class label (“ss2” vs “SS2”)            |Standardized to SS2               |

-----

## Analysis Performed

- Average score per subject across all students
- Highest and lowest performing students
- Gender-based performance comparison
- Subject with the highest failure rate
- Overall class performance summary

-----

## Key Findings

- 📚 **Mathematics** had the highest number of invalid/missing entries — suggesting data collection issues
- 👩 Female students performed slightly higher on average in English
- 📉 Economics recorded the lowest average score across the class
- ✅ After cleaning, the dataset was reduced from 34 to 33 valid records (1 duplicate removed)

-----

## Tools Used

- Microsoft Excel (AVERAGE, MAX, MIN, COUNTIF, IF, Data Filters, Conditional Formatting)

-----

## Skills Demonstrated

- Data quality assessment
- Data cleaning and standardization
- Educational data analysis
- Documentation of data issues
- Insight generation from structured datasets

-----

*Project by Alimi Idowu Grace | alimiidowugrace@gmail.com*
