# Workforce Analytics Report
This Excel project focuses on analyzing workforce data to explore employee distribution, salary patterns, and attrition trends.
Throughout the process, I used Power Query for data cleaning and transformation, and Pivot Tables for building an interactive dashboard.

---

## A. Problem Statement
A company's success depends on how well it understands its people, their roles, compensation, and the factors influencing attrition. In this project, I explore workforce data to uncover insights into employee structure, salary distribution, and attrition trends that help organizations make informed, data-driven HR decisions.

---
## B. Objectives
1. What is the total number of employees in the company?
2. What is the average base salary?
3. What is the average total compensation?
4. How is gender distributed across departments?
5. Which department has the highest attrition?
6. How are salary levels distributed?
7. What is the average salary per department?
8. What is the overall gender composition in the company?
9. Which age group dominates the workfoce?

---
## C. Data & Tools
The dataset used in this project is secondary data sourced from Kaggle.

You can download it here: [HR Dataset for Data Visualization](https://www.kaggle.com/datasets/akelvarghese/hr-dataset-for-data-visualization)

### Tools Used
| Tool                          | Purpose                                   |
| ----------------------------- | ----------------------------------------- |
| ⚙️ **Power Query**            | Data cleaning and transformation          |
| 📊 **Pivot Table**            | Dashboard creation and data summarization |

---
## D. Workflow
### 1. Data Cleaning
Performed using ***Power Query*** to handle missing values, remove duplicates, and standardize columns
<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/da80dbd8-96d7-4f35-9b68-61cbe302b08c" />

Several columns contained missing values specifically ***Department, Gender, Salary, Attrition, and Total Compensation***. The missing values accounted for approximately ***2%*** of the dataset.

To address this:
- For ***Department, Gender, and Attrition***, blank values were replaced with ***“Unknown”***. Instead of removing the missing values, I decided to replace them to maintain data completeness and ensure consistency throughout the dataset.
- For ***Salary and Total Compensation***, missing values were imputed using the ***average salary and total compensation per department*** to maintain data consistency and accuracy.

The dataset below shows the final version after addressing missing values and standardizing inconsistent data formats.
<img width="2290" height="1258" alt="image" src="https://github.com/user-attachments/assets/530f76f2-b832-4d77-853a-63704822d03f" />

---

### 2. Data Transformation
A custom column was created in ***Power Query*** to categorize salary levels using a calculated field. The formula used was:
``` excel
if [Salary] = null then "Unknown"
else if [Salary] < 53283 then "Low"
else if [Salary] < 86565 then "Medium"
else "High"
```
This transformation helps classify employees based on their salary range, making it easier to analyze compensation distribution across departments.

The dataset below shows the final version after adding the custom column.
<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/0c15f9e6-02a4-4d5c-9a2a-8da5e40ce162" />

---

### 3. Dashboard Development
I built interactive dashboard using ***Pivot Tables, slicers, and chart*** to explore employee distribution and trends.
<img width="2040" height="816" alt="image" src="https://github.com/user-attachments/assets/acfec1ca-277a-411a-bd02-45aad27b66d8" />

---

## E. Insight 
- ***Total Employees***: 2.000 employees across all departments.
- ***Average Base Salary***: 69563,7695
- ***Average Total Compensation***: 87240,0335
- ***Highest Attrition***: The marketing department records the highest attrition, with 70 employees leaving, indicating a potential issue in workload, satisfaction, or management.
- ***Salary Levels***: Majority of employees fall into medium salary range, followed by Low and High.
- ***Average Salary by Department***: Certain department such as IT offer higher average salaries compared to others.
- ***Gender Compoaition***: The company is female-dominated (1,003 females vs. 958 males).
- ***Dominant Age Group***: Employees aged 30–34 years form the largest portion of the workforce, reflecting a mid-career, experienced employee base.
---

## F. Recommendations
Based on the insight gained from the analysis, here are several recommendations for HR and management to consider:

- ***Reduce Attrition in Marketing Department***: Improve employee retention through better workload management, fair rewards, and career development opportunities.
- ***Optimize Salary Structure***: Review compensation policies to ensure salary levels remain competitive across all departments, especially for those in the Low range. This can help improve job satisfaction and reduce turnover.
- ***Ehance Career Development for Mid-Career Employees***:Since the majority of the workforce is aged between 30–34, offering training, leadership pathways, and growth opportunities can help maintain engagement and loyalty among this key demographic.
- ***Promote Gender Balance in Leadership Roles***: While females make up the majority of employees, ensure there is equal access to advancement opportunities and leadership training to promote inclusivity at all levels.

- ---

## Project Files
You can explore the project files to review the dataset, queries, and dashboard used in this analysis.

***Download Workforce Analytics Project File***: [Workforce Analytics Report.xlsx](https://github.com/user-attachments/files/23207041/Workforce.Analytics.Report.xlsx)
