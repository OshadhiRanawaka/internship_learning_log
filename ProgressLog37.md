# Progress Log 37

## Overview
Continuing my internship at ProLab R, I moved on to **Chapter 6, Clean Your Data**, of the **Google Data Analysis with Python Specialisation**.

## Resource
- **Course:** Google Data Analysis with Python Specialisation
- **Chapter:** Chapter 6, Clean Your Data

## Daily Progress Log

**Thursday - 10.12.2026**
- Completed the Chapter Quiz and Lab test of **Chapter 5: Explore Raw Data**
- Started **Chapter 6** and **The challenge of missing or duplicate data**
- Completed the **introduction to data cleaning**:
  - Covers common data issues such as missing values, outliers, and converting categorical data to numerical data
  - Input validation keeps data quality and reliability high
  - Includes tips for communicating data issues to stakeholders and engineers
  - Ethical handling of missing or outlier data matters, and organised analysis helps avoid "analysis paralysis"
- Completed **methods for handling missing data**:
  - Missing data means values not stored for a variable, often shown as N/A, NaN, or blank, and is different from zero
  - Causes include computer errors and human oversight, and a high proportion of missing data limits reliable conclusions
  - Missing data and its impact should be communicated to stakeholders
  - Strategies: **request the missing values** from data owners, **delete** rows or columns if the amount is small, **create a separate category** for missing categorical data, or **fill in** values with the mean, median, or forward/backward filling
  - The choice depends on the dataset, project goals, and ethics, so consult stakeholders and be transparent

**Friday - 11.12.2026**
- Completed **working with missing data in a Python notebook**, using August 2018 lightning strike data:
  - Explored two datasets with `head()`, `shape`, and `info()` to spot missing values in zip code, city, state, and state code
  - Merged them with `merge()` on date and center point geometry, which showed `NaN` values after the merge
  - Used `isnull()` to isolate rows with missing data and `shape` to measure how much was missing
  - Created a focused dataframe of latitude, longitude, and strike counts, and plotted strikes on a map with Plotly Express `scatter_geo`
  - Found that the missing data was mostly over bodies of water and border areas, which explains the missing zip and state codes
- Noted that cleaning missing data can reveal **hidden stories** in the data, not just fix errors

## Key Takeaways
- Missing data can limit conclusions, so its presence and impact should be communicated clearly
- Requesting, deleting, categorising, or filling values are the main ways to handle it, depending on the context
- `isnull()`, `shape`, and map visualisations help find and understand missing data

## Next Steps
- Continue with **The ins and outs of data outliers**
- Practise handling missing data on a sample dataset in Jupyter Notebook
