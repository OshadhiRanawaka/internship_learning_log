# Progress Log 34

## Overview
Continuing my internship at ProLab R, I finished **Chapter 4** of the **Google Data Analysis with Python Specialisation** by completing **DataFrames with pandas** lesson.

## Resource
- **Course:** Google Data Analysis with Python Specialisation
- **Chapter:** Chapter 4, Data Structures in Python

## Daily Progress Log

**Monday - 30.11.2026**
- Started **DataFrames with pandas**
- Completed the **introduction to pandas**: a library for analysing **tabular data**, built around the **DataFrame**, with easy statistics and support for loading CSV, Excel, and database data
- Completed **pandas basics**:
  - A **DataFrame** is a two-dimensional labelled table and a **Series** is a single labelled column
  - DataFrames can be created from dictionaries, NumPy arrays, or CSV files with `read_csv`
  - Null values appear as `NaN`, and columns are selected with brackets or dot notation, and rows with `iloc` or `loc`
  - New columns are added by simple assignment

**Tuesday - 01.12.2026**
- Completed **Boolean masking**:
  - A Boolean series (True/False) filters the rows that meet a condition, such as planets with fewer than 20 moons
  - Applying the mask inside selector brackets returns a filtered view without changing the original DataFrame, and the result can be saved to a new variable
  - Multiple conditions combine with `&` (and), `|` (or), and `~` (not), with each condition in parentheses
  - Complex filters can mix `and` and `not` to refine the selection

**Wednesday - 02.12.2026**
- Completed **grouping and aggregation**:
  - `groupby` groups rows by one or more column values
  - Aggregations like sum, min, max, mean, median, and count summarise each group
  - `agg` applies multiple aggregation functions at once, and custom functions (such as percentiles) can be used too
- Completed **merging and joining data**:
  - `concat` combines DataFrames vertically (`axis=0`, adding rows) or horizontally (`axis=1`, adding columns), with an optional index reset
  - `merge` joins DataFrames horizontally on shared keys
  - Join types: **inner** (keys in both), **outer** (all keys from both), **left** (all keys from the left), and **right** (all keys from the right)
- Finished **Chapter 4** of the course

## Key Takeaways
- Completed all the Chapter 4 lessons, covering lists, tuples, dictionaries, sets, NumPy, and pandas
- DataFrames and Series are the core pandas structures for working with tabular data
- Boolean masking filters rows by conditions, and `groupby` with `agg` summarises data by category
- `concat` and `merge` combine and enrich DataFrames from different sources

## Next Steps
- Complete the **Chapter 4 lab test and quiz**
- Move on to **Chapter 5** of the course
