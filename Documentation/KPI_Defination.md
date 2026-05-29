# 📊 HR Analytics - KPI Definitions


## 👥 Total Employees
Total number of employees in the organization.
COUNT(hr_clean_view[EmpID])

## 🚪 Attrition Count

Number of employees who have left the organization.
SUM(hr_clean_view[Termd])

## 📉 Attrition Rate

Percentage of employees who left.
DIVIDE([Attrition Count], [Total Employees])

## 💰 Average Salary

Average salary of all employees.
AVERAGE(hr_clean_view[Salary])

## 📅 Tenure

Number of years an employee has worked in the company.
DATEDIFF(DateofHire, DateofTermination or TODAY(), YEAR)

Purpose of KPIs

## These KPIs are used to:

Track workforce size
Measure employee attrition
Analyze salary structure
Understand employee retention patterns