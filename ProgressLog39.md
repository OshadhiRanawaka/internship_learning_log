# Progress Log 39

## Overview
Continuing my internship at ProLab R, I finished **Chapter 6, Clean Your Data**, of the **Google Data Analysis with Python Specialisation** by completing **label encoding in Python** and **Input Validation**.

## Resource
- **Course:** Google Data Analysis with Python Specialisation
- **Chapter:** Chapter 6, Clean Your Data

## Daily Progress Log

**Thursday - 17.12.2026**
- Completed **label encoding in Python**, using lightning strike data:
  - Grouped strike counts by year and month, and created labels (**Mild, Scattered, Heavy, Severe**) with `qcut`
  - Assigned numerical codes with `.cat.codes` and created **dummy variables** with `get_dummies`
  - Reshaped the data with `pivot` and used a seaborn **heatmap** to show strike concentration by month and year
- Started **Input Validation** with **the value of input validation**:
  - Validation checks that data is complete, error-free, and high quality, and is repeated throughout EDA
  - It improves business decisions and model performance, and reduces errors and wrong predictions
  - Key checks include consistent formats, units, and data types, and joining works only on validated, aligned data

**Friday - 18.12.2026**
- Completed **input validation with Python**, using NOAA lightning strike data:
  - Imported matplotlib, pandas, Plotly Express, and seaborn, checked the structure and data types, and converted date columns from strings to datetime
  - Checked for missing data with `isnull().sum()`, and reviewed ranges and distributions with `describe()`
  - Built a **calendar index** to check that all expected dates were present, and noted missing consecutive days for further investigation
  - Used **box plots** to see a skewed distribution with extreme outliers that can be excluded for clearer interpretation
  - Checked latitude and longitude for duplicates and plotted them on a map with Plotly Express to confirm all points fall within the United States
- Finished **Chapter 6** of the course

## Key Takeaways
- Completed all the Chapter 6 lessons on cleaning data: missing data, outliers, categorical encoding, and input validation
- `qcut`, `.cat.codes`, and `get_dummies` turn categories into numbers for use in models
- Input validation is repeated throughout EDA to keep data accurate and reliable
- `isnull().sum()`, `describe()`, calendar indexes, box plots, and map plots are practical validation checks

## Next Steps
- Complete the **Chapter 6 lab test and quiz**
- Move on to the **final course assignment and assessment**
- Complete the **Google Data Analysis with Python Specialisation**
