# 📊 HR Analytics - DAX Measures

This file contains all DAX measures used in the HR Analytics Power BI dashboard.

---

## 🧠 KPI Measures

### 👥 Total Employees
```DAX
Total Employees = COUNT(hr_clean_view[EmpID])

## 🚪 Attrition Count
Attrition Count = SUM(hr_clean_view[Termd])

## 📉 Attrition Rate
Attrition Rate =
DIVIDE(
    [Attrition Count],
    [Total Employees]
)

## 💰 Average Salary
Avg Salary = AVERAGE(hr_clean_view[Salary])

## 🧠 Time Intelligence
## 📅 Tenure (in years)
Tenure =
DATEDIFF(
    hr_clean_view[DateofHire],
    COALESCE(hr_clean_view[DateofTermination], TODAY()),
    YEAR
)

## 🧠 Attrition Analysis
## 🚪 Attrition Flag (optional)

Attrition Flag =
IF(hr_clean_view[Termd] = 1, 1, 0)