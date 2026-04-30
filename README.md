# Sales Data Cleaning Project

## Overview

This project focuses on cleaning a sales dataset obtained from Kaggle using Microsoft Excel.
The goal is to transform raw data into a clean, structured format ready for analysis.

---

## Tools Used

* Microsoft Excel

---

## Dataset

* Raw dataset: `sales_data_sample.csv`
* Cleaned dataset: `CLEAN_sales_data_sample.xlsx`

---

## Data Cleaning Process

The following steps were performed:

* Converted `ORDERDATE` to a proper date format
* Fixed mixed date formats (text vs date)
* Removed unnecessary columns:

  * ADDRESSLINE1
  * ADDRESSLINE2
* Handled missing values:

  * STATE → replaced with "N/A"
  * POSTALCODE → replaced with "Unknown"
* Verified `TERRITORY` values (no missing data)
* Removed empty rows
* Standardized data types:

  * SALES → Number
  * QUANTITYORDERED → Number
  * PRICEEACH → Number
  * POSTALCODE → Text

---

## Result

The dataset is now clean, consistent, and ready for further analysis using tools like Excel Pivot Tables or Power BI.

---

## Next Steps

* Perform data analysis using Pivot Tables
* Build an interactive dashboard using Power BI
