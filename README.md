Data Science Tools & Skills Analysis (Kaggle Survey)

Project Overview

This project analyzes responses from the Kaggle Machine Learning & Data Science Survey to identify the most commonly used tools in the data industry and how tool usage varies across different roles.

The goal is to extract actionable insights that can guide individuals entering the data field on which tools and skills to prioritise.

---

Dataset

* Source: Kaggle Machine Learning & Data Science Survey
* Size: 16,716 responses, 228 columns
* Type: Survey data (categorical, multi-response, high missingness)

---

Objectives

* Identify the most widely used tools in data science
* Compare tool usage across roles (Data Scientist, Data Analyst, Data Engineer)
* Understand how skill requirements differ by role
* Provide guidance for beginners entering the field

---

Tools & Technologies

* Python
* pandas
* matplotlib

---

Data Cleaning & Preparation

* Selected a subset of relevant columns from a high-dimensional dataset
* Handled missing values appropriately (survey-based sparsity)
* Standardised categorical variables (job titles, country)
* Converted tool usage into binary indicators (used vs not used)

---

Analysis Performed

1. Overall Tool Usage

* Calculated frequency of key tools:

  * Python
  * R
  * SQL
  * Excel
  * Tableau

2. Role-Based Analysis

* Grouped job titles into:

  * Data Scientist
  * Data Analyst
  * Data Engineer
  * Other
* Compared tool usage across roles using percentage-based metrics

---

Key Visualisations

* Bar chart of overall tool usage
* Grouped bar chart comparing tool usage by role

---

Key Insights

* **Python** is the most widely used tool across all roles
* **R and SQL** remain highly relevant, especially in data science and analytics
* **Data Scientists** rely heavily on Python, R, and SQL
* **Data Analysts** use a more balanced toolset, including SQL and Tableau
* **Data Engineers** focus primarily on Python and SQL, with minimal use of visualisation tools
* Lower usage of Excel and Tableau likely reflects the dataset’s focus on technical roles

---

Conclusion

The analysis highlights that while Python is the most important foundational skill, the optimal toolset varies by role.

* Aspiring **Data Scientists** should prioritise Python, R, and machine learning tools
* Aspiring **Data Analysts** should focus on SQL, Excel, and visualisation tools
* Aspiring **Data Engineers** should develop strong Python and SQL skills

---

Key Takeaway

For someone starting in data science today, the data strongly suggests focusing on:

1. Python
2. SQL
3. Data visualisation tools (depending on role)

---

Project Structure

* `multipleChoiceResponses.csv` → Raw dataset
* `analysis.ipynb` → Jupyter Notebook with full analysis
* `README.md` → Project documentation

---

Skills Demonstrated

* Data cleaning and preprocessing
* Exploratory Data Analysis (EDA)
* Feature engineering
* Data aggregation and grouping
* Data visualisation
* Insight communication

---

Future Improvements

* Include experience-level segmentation
* Weight tool usage by frequency (Often vs Rarely)
* Expand analysis to include learning platforms and career paths

---

Author

Steven Tapscott
---
