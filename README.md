# Financial Health Dashboard (Power BI)

## 📌 Project Overview
An interactive financial health dashboard built in Power BI to analyze revenue streams, operating expenses, and net profit performance.

## 📊 Key Highlights & Metrics
- **Total Revenue:** ₹544K
- **Operating Expenses:** ₹133K
- **Net Profit:** ₹411K

## 🏗️ Data Architecture & Modeling
- **Schema:** Star Schema connecting `Fact_Financials` to `Dim_Account` and `Dim_Date`.
- **DAX Measures:**
  - `Total Revenue` = `CALCULATE(SUM(Fact_Financials[Amount]), Dim_Account[Category] = "Revenue")`
  - `Operating Expenses` = `CALCULATE(SUM(Fact_Financials[Amount]), Dim_Account[Category] = "Operating Expenses")`
  - `Net Profit` = `[Total Revenue] - [Operating Expenses]`

## 🖼️ Dashboard Preview
![Dashboard Screenshot](Screenshot%20\(181\).png)

## 🛠️ Tools Used
- Power BI Desktop (Data Modeling, DAX, Data Visualization)
- Excel (Data Sources)
