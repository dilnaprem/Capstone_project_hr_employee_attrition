
# HR Attrition Data Analytics – Capstone Project

## 1. Project Overview

This capstone project focuses on analyzing employee attrition using Python. The main objective is to understand employee data, identify patterns related to employees leaving the organization, and provide useful insights that may help improve employee retention.

The project was completed using Python in Google Colab.
https://colab.research.google.com/drive/1zvGDNG34MpqryBitLtjHTe-ZDQAHwucY?usp=sharing

## 2. Project Objectives

- Understand the HR dataset.
- Clean and preprocess the data.
- Handle missing values and duplicate records.
- Perform Exploratory Data Analysis (EDA).
- Analyze employee attrition patterns.
- Create meaningful data visualizations.
- Identify important insights.
- Provide recommendations based on the analysis.

## 3. Dataset Information

- Dataset Name: HR Attrition Dataset
- Original File: `hr_attrition_messy.csv`
- Number of Records: 13,000
- Domain: Human Resources

### Important Columns

- Age
- Gender
- Department
- Job_Title
- Education
- Hire_Date
- Salary
- Years_At_Company
- Job_Satisfaction
- Performance_Rating
- Monthly_Hours
- Attrition
- Region

## 4. Tools and Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn

## 5. Project Workflow

### Step 1: Data Loading and Overview

Loaded the HR dataset using Pandas and examined its structure, rows, columns, data types, and statistical summaries.

### Step 2: Data Cleaning and Preprocessing

Performed the following cleaning operations:

- Removed unnecessary columns.
- Identified and handled missing values.
- Checked duplicate records.
- Corrected inconsistent values.
- Converted columns into appropriate data types.
- Standardized categorical values.
- Handled missing numerical values using median.
- Handled missing categorical values using mode.
- Cleaned and converted date columns.
- Created a calculated years-at-company column.

### Step 3: Exploratory Data Analysis (EDA)

Performed different types of analysis:

- Univariate Analysis
- Bivariate Analysis
- Multivariate Analysis

Used descriptive statistics, value counts, groupby operations, pivot tables, and correlation analysis to understand employee data.

### Step 4: Data Visualization

Created visualizations using Matplotlib and Seaborn.

The visualizations included:

- Bar Charts
- Pie Charts
- Histograms
- Box Plots
- Scatter Plots
- Count Plots
- Heatmaps
- Comparative Charts

### Step 5: Statistical Analysis

Applied statistical methods to understand relationships and differences in employee data.

- Chi-Square Test
- Independent T-Test

A p-value below 0.05 was considered statistically significant.

### Step 6: Insights and Recommendations

Identified important patterns from the analysis and provided recommendations to improve employee engagement and retention.

## 6. Key Findings

- Out of 13,000 employees, 6,247 employees (48.1%) were labelled as having left the organization.
- 6,753 employees (51.9%) were labelled as having stayed.
- Attrition percentages were relatively similar across several departments, regions, and gender groups.
- The Chi-Square test for Department and Attrition returned a p-value of 0.692, indicating no statistically significant association at the 0.05 level.

## 7. Recommendations

- Monitor employee attrition regularly.
- Improve employee engagement and satisfaction.
- Provide career development opportunities.
- Review employee workload and working conditions.
- Collect employee feedback regularly.
- Conduct exit interviews to understand reasons for leaving.

## 8. How to Run the Project

1. Open the Google Colab notebook.
2. Upload the `hr_attrition_messy.csv` dataset.
3. Run the notebook cells in sequence.
4. Review the data cleaning steps, EDA, visualizations, and findings.


## 9. Conclusion

This project demonstrates how Python can be used to clean, analyze, and visualize HR data.

The analysis helped identify employee attrition patterns and understand differences across employee groups. The findings and recommendations may help HR teams investigate employee retention and improve workplace practices.

## 10. Limitations

- The analysis is based on the available dataset.
- Missing or inconsistent source data may affect the results.
- The analysis identifies patterns but does not establish the causes of attrition.
- Further employee feedback and exit interview data would help understand the reasons for attrition.

