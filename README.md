# TDI Loan Data Analysis Dashboard | Microsoft Excel

## Project Overview

This project analyzes a financial loan dataset for **The Data Immersed (TDI)** and presents the analysis through an interactive Microsoft Excel dashboard.

The objective is to explore loan performance and borrower risk profiles, identify patterns associated with loan defaults, and provide management with information that can support loan approval criteria, risk mitigation, and portfolio decisions.

## Business Problem

TDI wants to better understand challenges such as:
- Loan default risk across borrower and loan segments
- Borrower risk profiles and the relationship between risk indicators and loan performance
- Interest-rate patterns across risk grades
- Loan amounts across customer segments and loan purposes

## Tools and Techniques

- **Microsoft Excel**
- Excel formulas for data checks and calculated fields
- Data cleaning and formatting
- PivotTables and PivotCharts
- KPI analysis
- Interactive dashboard filters / slicers

## Project Workflow

1. **Data review and cleaning**
   - Reviewed the financial loan dataset.
   - Used `COUNTBLANK` to identify blank cells.
   - Checked for and removed duplicate records.
   - Formatted date and amount fields.
   - Standardized irregular text using `PROPER`.
   - Added calculated columns to support analysis.

2. **Data analysis**
   - Used Excel formulas, PivotTables, and charts.
   - Examined loan default patterns across borrower demographics and employment segments.
   - Explored interest rates and loan performance.
   - Compared loan amounts across customer segments and loan purposes.
   - Considered regional and borrower-risk patterns.

3. **Dashboard development**
   - Created an interactive Excel dashboard to make the analysis easier to explore.
   - Organized supporting calculations and analysis in separate workbook sheets.

## Key Insights and Recommendations

The presentation highlights the following recommendations for lenders:

- Strengthen monitoring of higher-risk grades, particularly **E–G**.
- Consider debt-to-income (DTI) alongside credit grade when assessing borrower risk.
- Review whether risk-based pricing adequately compensates for higher default exposure in lower grades.
- Monitor loan-purpose and income-segment concentration to avoid excessive exposure to particular segments.
- Use verification and borrower-profile information as additional inputs in credit-risk assessment.

These are analytical recommendations based on the patterns explored in this project; they should not be interpreted as proof of causation.

## Repository Contents

| File | Description |
|---|---|
| `Loan_Data_Analysis.xlsx` | Excel workbook containing the dataset, data dictionary, working/cleaned analysis sheets, KPI calculations, and interactive dashboard |
| `Loan_Analysis_Presentation.pptx` | Project presentation covering the objective, problem statement, data preparation, analysis approach, and recommendations |

## How to Explore the Project

1. Download `Loan_Data_Analysis.xlsx` and open it in **Microsoft Excel**.
2. Open the **Dashboard** sheet to explore the dashboard.
3. Use the workbook's slicers to interact with the dashboard where supported.
4. Refer to `Loan_Analysis_Presentation.pptx` for the project narrative and recommendations.

> **Compatibility note:** Interactive Excel features such as PivotTables, PivotCharts, and slicers are best experienced in the desktop version of Microsoft Excel. Some features may not work as expected in other spreadsheet applications or browser previews.

## Project Author

**Musarrat Jahan Khan**

- [LinkedIn](https://www.linkedin.com/in/blessthekhan/)
- [HackerRank](https://www.hackerrank.com/profile/blessthekhan)

---
*This is a portfolio project created for learning and demonstrating data analysis skills using Microsoft Excel.*
