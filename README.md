# Elevate-Labs
# Power BI Data Cleaning & Data Transformation Project

## 1. Project Overview

This project focuses on cleaning and transforming a raw E-commerce Sales dataset using **Microsoft Power BI and Power Query Editor**.

The objective was to identify data-quality issues, handle missing and invalid values, standardize inconsistent data, correct data types, and prepare a reliable dataset for further analysis and dashboard development.

I used a real-world-style dataset containing intentionally introduced data-quality issues to simulate practical Data Analyst responsibilities.

## 2. Dataset Information

| Description | Details |
|---|---|
| Domain | E-commerce |
| Total Records | 512 |
| Original Records | 500 |
| Duplicate Records Added | 12 |
| Total Columns | 13 |
| File Format | CSV |
| Cleaning Tool | Power BI |
| Transformation Tool | Power Query Editor |

### Dataset Columns

1. Order_ID
2. Order_Date
3. Customer_Name
4. Customer_Email
5. City
6. Category
7. Product
8. Quantity
9. Unit_Price
10. Discount_Percent
11. Payment_Mode
12. Order_Status
13. Delivery_Days

## 3. Data Quality Issues Identified

During data profiling, I identified the following issues:

| # | Data Quality Issue | Example |
|---|---|---|
| 1 | Duplicate Records | Repeated order records |
| 2 | Missing Values | Null customer emails |
| 3 | Inconsistent Text | Hyderabad, hyderabad |
| 4 | Spelling Errors | Vijaywada instead of Vijayawada |
| 5 | Incorrect Data Types | Quantity stored as text |
| 6 | Mixed Date Formats | 15/02/2025, 2025-02-15 |
| 7 | Currency Formatting | ₹1,499, 499 INR |
| 8 | Invalid Numeric Values | Negative quantity |
| 9 | Invalid Percentages | Discount = 150 |
| 10 | Invalid Email Formats | wrong-email |
| 11 | Inconsistent Categories | Electronics, electronics |
| 12 | Inconsistent Payment Modes | UPI, upi, COD |

## 4. Data Cleaning & Transformation Performed

I used Power Query Editor to perform the following operations:

### A. Duplicate Removal
- Identified duplicate records.
- Removed duplicate rows.
- Checked data consistency after removal.

### B. Missing Value Handling
- Identified null and blank values.
- Evaluated missing values based on business logic.
- Retained null values where replacing them with zero could misrepresent the data.

### C. Text Cleaning
- Used Trim to remove unnecessary spaces.
- Used Clean to remove unwanted characters.
- Standardized city names.
- Standardized product categories.
- Standardized payment modes and order statuses.

### D. Numeric Data Cleaning
- Corrected text values in Quantity.
- Identified negative quantities.
- Removed currency symbols and INR text from Unit_Price.
- Converted numeric columns into appropriate data types.
- Identified invalid discount percentages.
- Validated percentage values between 0 and 100.

### E. Date Transformation
- Identified inconsistent date formats.
- Handled invalid date entries.
- Converted valid dates into the appropriate Date data type.

### F. Email Validation
- Identified missing email addresses.
- Detected incorrectly formatted email addresses.
- Created an Email_Status column to classify emails as Valid, Invalid, or Missing.
- Replaced invalid email values with null instead of assuming the correct email.

## 5. Power BI Features Used

| Feature            |                Purpose |
|---|---|
| Power Query Editor |     Data cleaning and transformation |
| Remove Duplicates |      Duplicate record removal |
| Replace Values |         Correcting inconsistent values |
| Trim & Clean |           Text standardization |
| Change Data Type |       Correcting column formats |
| Conditional Column |     Creating validation categories |
| Custom Column |          Applying data-cleaning conditions |
| Replace Errors |         Handling conversion errors |
| Column Profiling |       Identifying data-quality issues |

## 6. Project Statistics

- 512 total source records.
- 13 columns analyzed.
- 12 duplicate records intentionally introduced.
- 10 categories of intentional data-quality challenges across different columns.
- Multiple numeric, text, date, and email validation rules applied.

*Note: These figures describe the source dataset and introduced challenges, not independently verified final cleaning results.*

## 7. Business Impact

This project demonstrates how raw business data can be transformed into structured and analysis-ready data.

The cleaning process helps:

- Improve data accuracy and consistency.
- Reduce duplicate records.
- Prevent incorrect numerical calculations.
- Improve customer information quality.
- Standardize reporting categories.
- Prepare reliable data for business intelligence dashboards.

## 8. Skills Demonstrated

- Microsoft Power BI
- Power Query
- Data Cleaning
- Data Transformation
- Data Profiling
- Data Validation
- Missing Value Handling
- Duplicate Detection
- Data Type Conversion
- Text Standardization
- Basic Business Logic

## 9. Project Workflow

Raw CSV Dataset  
↓  
Data Import into Power BI  
↓  
Data Profiling  
↓  
Data Cleaning  
↓  
Data Transformation  
↓  
Data Validation  
↓  
Cleaned Dataset  
↓  
Dashboard Development

## 10. Conclusion

Through this project, I gained practical experience in handling common data-quality problems using Power BI and Power Query Editor.

I learned how to identify duplicates, handle missing values, correct inconsistent text, validate numeric data, clean currency and percentage formats, and prepare structured data for further business analysis.

This project strengthened my understanding of the data-cleaning process followed by Data Analysts in real-world business environments.

---
