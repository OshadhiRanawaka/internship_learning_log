# Progress Log 36

## Overview
Continuing my internship at ProLab R, I finished **Chapter 5, Explore Raw Data**, of the **Google Data Analysis with Python Specialisation** by completing **Understand data format** and **Create structure from raw data** lessons.

## Resource
- **Course:** Google Data Analysis with Python Specialisation
- **Chapter:** Chapter 5, Explore Raw Data

## Daily Progress Log

**Monday - 07.12.2026**
- Started **Understand data format**
- Completed **discovering what is missing from your dataset**:
  - Initial exploration helps form a **hypothesis**, a theory based on evidence but not yet proven, which guides further testing
  - Data may need regrouping or reformatting (e.g. currency or date formats) while staying true to the dataset's story
  - The process is iterative, and breaks and reflection can bring new perspectives
- Completed **date string manipulations with Python**:
  - Converted date strings to Pandas **datetime** objects to group by week, month, quarter, and year, using `strftime` and period attributes
  - Plotted lightning strikes per week and per quarter with Matplotlib and Seaborn bar charts, and compared years using colour coding

**Tuesday - 08.12.2026**
- Started **Create structure from raw data**
- Completed the **overview of structuring methods**:
  - Structuring organises, groups, and filters data to learn more about it
  - **Sorting:** ascending or descending order to spot patterns or extremes
  - **Extraction:** retrieving specific columns or subsets
  - **Filtering:** selecting rows based on criteria
  - **Slicing:** combining extraction and filtering to view smaller parts of the data
  - **Grouping:** aggregating into categories to compare values
  - **Merging:** combining datasets with matching columns without changing the data's meaning
- Noted that accurate structuring keeps the **integrity and meaning** of the data, since improper merging can give misleading analysis

**Wednesday - 09.12.2026**
- Completed **EDA structuring with Python**:
  - Imported Pandas, NumPy, Seaborn, and Matplotlib, converted date columns to datetime, and checked the dataset's shape and duplicates
  - Sorted by number of strikes to find the days with the most lightning activity
  - Used `value_counts` to check strike frequency by geographic location
  - Grouped by weekday and visualised the results with **box plots**
  - Merged multiple years of data with `concat` after aligning columns
  - Created year, month, and month name columns, aggregated strikes by year and month, calculated percentages, and used grouped bar charts to spot patterns such as the spike in August 2018
- Finished **Chapter 5** of the course

## Key Takeaways
- Completed all the Chapter 5 lessons on exploring raw data
- Asking questions and forming hypotheses guides what to investigate next
- Datetime conversion and time-based groupings make trends easier to see
- Sorting, extraction, filtering, slicing, grouping, and merging structure data while staying true to its meaning

## Next Steps
- Complete the **Chapter 5 lab test and quiz**
- Move on to **Chapter 6** of the course
