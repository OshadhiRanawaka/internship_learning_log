# Progress Log 38

## Overview
Continuing my internship at ProLab R, I carried on with **Chapter 6, Clean Your Data**, of the **Google Data Analysis with Python Specialisation**, covering **data outliers** and the start of **changing categorical data to numerical data**, and **Sort numbers versus names** lesson.

## Resource
- **Course:** Google Data Analysis with Python Specialisation
- **Chapter:** Chapter 6, Clean Your Data

## Daily Progress Log

**Monday - 14.12.2026**
- Started **The ins and outs of data outliers**
- Completed **account for outliers**:
  - **Global outliers** are points distinctly different from the rest of the data and usually should be removed
  - **Contextual outliers** are normal under some conditions but abnormal in others, often seen in time-series or category-specific data
  - **Collective outliers** are groups of abnormal points that follow a pattern and are isolated from the main data
  - Outliers can skew analysis results and predictive models, so recognising them is crucial
  - Line graphs and bar charts help detect outliers
  - Handling them depends on the dataset context, business goals, and ethics, to avoid misrepresenting the data story

**Tuesday - 15.12.2026**
- Completed **identifying and dealing with outliers in Python**, using 33 years of lightning strike counts in the United States:
  - Used pandas, NumPy, seaborn, and matplotlib, and wrote a **readable numbers function** to simplify large values for visualisation
  - Calculated the **mean and median** to check the data distribution and possible skew
  - Used **boxplots** and the **IQR** with the **1.5*IQR rule** to detect outliers
  - Found the outlier years (**1987** and **2019**) with colour-coded scatter plots
  - Investigated the causes by checking monthly data completeness, and decided whether to exclude or include them based on data quality
  - Recalculated the mean and median after excluding the outliers to confirm a more balanced distribution

**Wednesday - 16.12.2026**
- Started **Change categorical data to numerical data**
- Completed **sort numbers versus names**:
  - **Categorical data** is made of qualitative groups, often words, such as occupation or ethnicity
  - Many models and algorithms work better with numerical data than with categories in word form
  - **Dummy variables** represent categories with binary values (0 or 1) for absence or presence, useful in statistical models
  - **Label encoding** gives each category a unique number, which simplifies cleaning, joining, and grouping, and reduces storage space
  - Converting categorical data to numerical is essential for prediction, classification, and forecasting models
  - The choice of encoding depends on the business need and the type of model or algorithm

## Key Takeaways
- Global, contextual, and collective outliers are different types, and each needs a decision based on context and ethics
- Boxplots and the 1.5*IQR rule are practical tools for finding outliers, and comparing the mean and median shows their effect
- Dummy variables and label encoding turn categories into numbers for use in models

## Next Steps
- Continue with **Label encoding in Python**
- Move on to **Input Validation**
- Practise outlier detection with boxplots in Jupyter Notebook
