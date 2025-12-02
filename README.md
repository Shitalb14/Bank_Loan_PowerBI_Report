# Bank_Loan_PowerBI_Report
A comprehensive Power BI report designed to analyze bank loan performance using key metrics such as loan status, borrower demographics, credit grades, income, DTI, and repayment behavior. This dashboard helps identify high-risk segments, track loan defaults, monitor portfolio health, and support data-driven lending decisions.

Key Features:
1. Loan approval vs. rejection trends
2. Default rate analysis by grade, state, purpose, and employment
3. Borrower income & DTI distribution
4. Interest rate and loan amount insights
5. Interactive filters for deep-dive analysis

# 📊 Bank Loan Analysis – Power BI Project

A fully interactive **Power BI dashboard** designed to analyze bank loan performance, borrower characteristics, and overall credit risk. The project helps stakeholders identify risk patterns, monitor portfolio health, and improve lending decisions.

---

## 🚀 Project Overview

This Power BI report provides insights into:

- Loan approval vs. default trends  
- Borrower demographics: income, employment, home ownership  
- Credit grade & sub-grade risk distribution  
- Loan purpose and state-wise loan patterns  
- Payment history, delinquency tracking, and credit pull behavior  
- Overall loan portfolio performance using KPIs  

---

## 🧠 Key Insights

- Detect high-risk borrower segments using DTI, grade, income, and employment stability  
- Compare state-wise and purpose-wise default trends  
- Analyze repayment behavior using payment and delinquency timelines  
- Understand interest rate vs. loan amount distributions for pricing insights  

---

## 🛠️ Software & Tools Used

| Software | Purpose |
|---------|---------|
| **Microsoft Excel** | Initial data cleaning & basic validation |
| **MS SQL Server** | Data storage, SQL transformations & relational modeling |
| **SQL Server Management Studio (SSMS 2025)** | Running SQL queries & database management |
| **Power BI Desktop** | Data modeling, DAX, visuals & dashboard creation |

---

## 📁 Project Files

| File / Folder | Description |
|------------------------------|-------------|
| **Bank_Loan_Report.pbix** | Power BI report file |
| **Financial_Loan.csv** | Financial loan dataset in Excel/CSV format |
| **Data/** | Raw and cleaned datasets used in the project |
| **BankLoanQuery/** | SQL queries for cleaning and transforming data |
| **README.md** | Main documentation |
| **Terminologies in Data.docx** | Detailed data field definitions |

---

## 📌 Data Fields (Highlights)

- **Loan ID** – Unique identifier  
- **Annual Income** – Borrower income  
- **DTI** – Debt-to-Income ratio  
- **Loan Status** – Loan performance (Current, Default, Fully Paid)  
- **Grade/Sub-Grade** – Credit risk classification  
- **Interest Rate** – Cost of borrowing  
- **Loan Amount** – Principal amount approved  
- **Employment Length** – Job stability  

(Full details available in the documentation.)

---

## 📊 Dashboard Features

- Interactive KPIs  
- Drill-through pages  
- State-wise geographic insights  
- Payment and delinquency trends  
- Risk segmentation charts  
- Category-based visual exploration  

---

## 🧬 Data Processing Workflow

1. **Excel**  
   - Raw data formatting  
   - Missing value checks  

2. **SQL Server / SSMS 2025**  
   - Data cleaning and transformations  
   - Standardized typing & structuring  
   - Query-based data preparation  

3. **Power BI**  
   - Data import from CSV/SQL  
   - Designing star-schema data model  
   - DAX measures & calculated columns  
   - Dashboard creation  

---

## 📥 How to Use

1. Download or clone the repository  
2. Load datasets (CSV/SQL) into SQL Server or Power BI  
3. Open `Bank_Loan_Report.pbix` in Power BI Desktop  
4. Refresh data connections if needed  
5. Interact with the dashboard using filters & drill-throughs  

---

## 📌 Future Enhancements

- Machine learning-based default prediction  
- Time-series forecasting for repayment behavior  
- Cloud integration with Azure SQL  
- Power BI Service deployment with scheduled refresh  

---

## 📝 License

**All rights reserved to _shital.behere@outlook.com_.**  
Unauthorized copying, redistribution, or commercial use of this project or its contents is strictly prohibited without explicit permission from the owner.
