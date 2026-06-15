# HR Employee Attrition Analysis Dashboard

**Tools & Technologies:** Python, Pandas, NumPy, Scikit-learn, SQL Server, Power BI, DAX, Power Query

---

## Project Overview

The HR Employee Attrition Analysis Dashboard is a data analytics project designed to identify the key factors contributing to employee turnover and predict employees who may be at risk of leaving the organization. The project combines Python-based data analysis, machine learning, SQL, and Power BI to provide actionable insights for HR decision-making.

---

## Business Problem

Employee attrition results in increased recruitment costs, training expenses, and productivity loss. Organizations require a data-driven approach to understand employee turnover patterns and implement effective retention strategies.

---

## Project Objectives

* Analyze employee data to identify attrition trends.
* Discover the primary factors influencing employee turnover.
* Build a machine learning model to predict attrition risk.
* Create interactive dashboards for HR monitoring and decision-making.
* Provide recommendations to improve employee retention.

---

## Dataset Information

| Attribute       | Details                   |
| --------------- | ------------------------- |
| Dataset Name    | IBM HR Analytics Dataset  |
| Total Records   | 1,470 Employees           |
| Features        | 26 Variables              |
| Target Variable | Attrition (Yes/No)        |
| Domain          | Human Resources Analytics |

---

## Technologies Used

### Programming & Analysis

* Python
* Pandas
* NumPy

### Data Visualization

* Matplotlib
* Seaborn

### Machine Learning

* Scikit-learn
* Random Forest Classifier

### Database

* SQL Server

### Business Intelligence

* Microsoft Power BI
* DAX
* Power Query

---

## Data Analysis Process

### 1. Data Collection

Imported the IBM HR Analytics dataset containing employee demographics, job information, satisfaction scores, and attrition status.

### 2. Data Cleaning

* Checked for missing values.
* Removed inconsistencies.
* Validated data quality.

### 3. Exploratory Data Analysis (EDA)

Performed detailed analysis to understand:

* Employee distribution
* Attrition trends
* Department-wise turnover
* Salary and satisfaction impact

### 4. Machine Learning Model

Developed a Random Forest Classifier to predict employee attrition and identify important contributing factors.

### 5. Dashboard Development

Created an interactive Power BI dashboard to visualize employee attrition metrics and risk indicators.

---

## Key Findings

### Top 5 Attrition Drivers

1. Overtime
2. Low Job Satisfaction
3. Employee Tenure of Two Years or Less
4. Poor Work-Life Balance
5. Marital Status

### Machine Learning Performance

| Metric              | Value                    |
| ------------------- | ------------------------ |
| Model               | Random Forest Classifier |
| ROC-AUC Score       | 0.82                     |
| Classification Type | Binary Classification    |

---

## Power BI Dashboard Features

### Executive Summary Page

* Total Employees
* Attrition Rate
* Active Employees
* Monthly Attrition Trend

### Department Analysis Page

* Attrition by Department
* Attrition by Job Role
* Attrition by Salary Band

### Employee Risk Analysis Page

* Employee Risk Scores
* High-Risk Employee Identification
* Interactive Filters and Drill-Downs

---

## Sample DAX Measures

### Attrition Rate

Attrition Rate =
DIVIDE(
CALCULATE(
COUNTROWS(HR_Data),
HR_Data[Attrition] = "Yes"
),
COUNTROWS(HR_Data)
)

### Average Tenure of Leavers

Average Tenure of Leavers =
CALCULATE(
AVERAGE(HR_Data[YearsAtCompany]),
HR_Data[Attrition] = "Yes"
)

---

## Business Impact

* Identified major factors contributing to employee turnover.
* Enabled data-driven workforce planning.
* Improved visibility into employee retention risks.
* Supported HR decision-making through interactive reporting.

---

## Skills Demonstrated

* Data Cleaning and Preparation
* Exploratory Data Analysis (EDA)
* Statistical Analysis
* Machine Learning
* Predictive Analytics
* SQL Querying
* Dashboard Development
* Power BI Reporting
* DAX Calculations
* HR Analytics

---

## Project Outcome

Successfully developed an end-to-end HR Analytics solution that combines data analysis, predictive modeling, and business intelligence reporting. The project demonstrates the ability to transform raw employee data into meaningful insights that support organizational decision-making and employee retention strategies.

---

## Author

**Aditi Chaudhary**

Data Analyst | Power BI Developer | SQL Analyst | Business Analytics

Email: [aditichaudhary921@gmail.com](mailto:aditichaudhary921@gmail.com)

LinkedIn: https://linkedin.com/in/aditi-chaudhary-b50908339

GitHub: https://github.com/Aditi-Chaudhary
