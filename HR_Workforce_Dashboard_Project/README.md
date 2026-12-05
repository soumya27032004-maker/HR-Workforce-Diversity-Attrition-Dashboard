# HR Workforce Diversity & Attrition Dashboard

Open Dashboard.html in Chrome or Edge for the working offline interactive dashboard. No installation needed. The HTML is a browser implementation, not a native Tableau workbook.

## Recreate in Tableau Public
1. Install Tableau Public from https://public.tableau.com/ and connect to HR_Employees.csv using Text File. Set Hire_Date and Exit_Date to Date, Salary and Tenure to Number.
2. Create calculated fields: Attrition Flag = IF [Attrition] = "Yes" THEN 1 ELSE 0 END; Attrition Rate = SUM([Attrition Flag])/COUNTD([Employee_ID]); Active Employees = COUNTD(IF [Attrition] = "No" THEN [Employee_ID] END); Female Ratio = COUNTD(IF [Gender] = "Female" THEN [Employee_ID] END)/COUNTD([Employee_ID]). Format ratios as percentages. Age Group and Tenure Group are already supplied.
3. Create KPI sheets using COUNTD(Employee_ID), Attrition Rate, AVG(Tenure (Years)), Active Employees and Female Ratio on Text.
4. Gender pie: Gender on Color, COUNTD(Employee_ID) on Angle and Label; quick table calculation Percent of Total on label. Age bars: Age Group on Rows, COUNTD(Employee_ID) on Columns. Department split: Department on Columns, COUNTD(Employee_ID) on Rows, Gender on Color.
5. Attrition bars: Department or Tenure Group on Rows, Attrition Rate on Columns. Heatmap: Department on Rows, Job_Level on Columns, Attrition Rate on Color and Label, Square marks. Monthly trend: MONTH(Exit_Date) on Columns, SUM(Attrition Flag) on Rows, filter Attrition Yes. Exit reasons: Exit_Reason on Rows, SUM(Attrition Flag) on Columns, filter Yes; percent of total for exit share.
6. Create Dashboard, size 1300 x 1000, place KPI sheets on top and charts below. Show filters for Department, Gender, Job_Level and Tenure Group; Apply to Worksheets > All Using This Data Source. On department chart choose Use as Filter. Dashboard > Actions > Add Action > Highlight for department. Use red sequential palette for heatmap.
7. Publish using File > Save to Tableau Public. Only synthetic data should be published; public filters are not security controls. Export PDF using File > Print to PDF where available.

## Interview
- Purpose: monitor representation and descriptive exit patterns.
- Data: 500 fictional employee records, one row per employee, dates and INR salary.
- Cleaning: unique IDs, standardized categories, exit dates only for leavers, nonnegative tenure.
- Attrition: cohort exits divided by cohort records; true period turnover requires average headcount.
- Diversity: browser uses Simpson gender index (1 minus sum of squared gender shares); not a measure of inclusion.
- Salary: compare descriptive rates across bands, not proof of causation or pay discrimination.
- Retention: investigate high-exit groups using employee feedback and additional evidence.

## GitHub
Create a public repository named HR-Workforce-Diversity-Attrition-Dashboard. Upload these files, commit, and add screenshots of your own Tableau workbook after building it. No actual company data is included.
