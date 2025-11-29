<div align="center"> <h1>BANK LOAN ANALYSIS </h1> </div>

<div align="center"><h5>Summary Dashboard</h5><img src="https://github.com/Batchaaaaan/Excel_Projects/blob/main/bank-loan-analysis-dashboard/images/summary_dashboard.png"></div>

<div align="center"><h5>Overview Dashboard</h5><img src="https://github.com/Batchaaaaan/Excel_Projects/blob/main/bank-loan-analysis-dashboard/images/overview_dashboard.png"></div>


### PROJECT OVERVIEW

The primary objective of this project is to analyze historical loan application data to uncover meaningful patterns, trends, and risk factors that influence loan approvals and defaults. By leveraging data-driven insights, we aim to provide a comprehensive understanding of borrower behavior, loan performance, and key financial indicators.

Additionally, this project includes the development of an interactive dashboard that enables users to visualize loan trends and explore borrower demographics dynamically. The project will also deliver actionable insights, helping financial institutions refine their lending strategies, optimize risk management, and improve decision-making processes to minimize defaults and maximize profitability.

<hr>

### DATA INFORMATION

The table below shows the structure of the dataset

| Feature | Description |
| --- | --- |
| loan_id | Unique identifier assigned to each loan application |
| address_state | US state where the borrower resides |
| emp_length | Provides insights into the borrower's employment stability |
| emp_title | Specifies the borrower's occupation or job title |
| grade | Represents a risk classification assigned to the loan based on creditworthiness |
| home_ownership | Indicates the borrower's housing status |
| issue_date | Marks the loan's origination date |
| last_credit_pull_date | Records when the borrower's credit report was last accessed |
| last_payment_date | Marks the most recent loan payment received |
| loan_status | Indicates the current state of the loan (e.g., fully paid, current, default) |
| next_payment_date | Estimates the date of the next loan payment. |
| purpose | Specifies the reason for the loan (e.g., debt consolidation, education). |
| sub_grade | Refines the risk assessment within a grade, providing additional risk differentiation |
| term | Loan duration (e.g., 36 or 60 months) |
| verification_status | Whether income was verified (Verified, Not Verified) |
| annual_income | Reported annual income of the borrower |
| dti | Debt-to-income ratio |
| Installment | Fixed monthly payment amount for loan repayment, including principal and interest |
| int_rate | Interest rate assigned to the loan |
| loan_amount | Total loan amount requested by the borrower |
| total_acc | Total number of credit accounts |
| total_payment | Total amount paid by borrower (Principal + Interest) |

<hr>

### EXPLORATORY DATA ANALYSIS
#### Sample Statistics and Visualization

- **Provide the total number of loan applications, the total funded amount, the total amount received, the average interest rate, and the average debt-to-income (DTI) ratio.**
<div align="center"><img src="https://github.com/Batchaaaaan/Excel_Projects/blob/main/bank-loan-analysis-dashboard/images/visual1.png"></div>

  The business has a total of 38,576 loan applications, representing a diverse range of borrowers and loan types. Out of these applications, the total funded amount—the actual amount disbursed by lenders—amounts to approximately $435.8 million.
  
  In terms of loan repayments, the total amount received, which includes principal and interest payments, stands at approximately $473.1 million, reflecting the overall performance of issued loans.
  
  Additionally, the business reveals an average interest rate of 12.05%, highlighting the general cost of borrowing across different loan grades. 
  
  The financial well-being of borrowers is further reflected in the average debt-to-income (DTI) ratio, which stands at 13.33%. The DTI ratio is a key financial indicator that evaluates the proportion of a borrower’s monthly debt obligations relative to their gross monthly income. Expressed as a percentage, this metric helps lenders determine a borrower's capacity to handle and repay additional debt.
  A lower DTI suggests that a borrower has a well-balanced debt load in relation to their income, increasing their likelihood of loan approval. Conversely, a higher DTI may indicate financial strain, making lenders more cautious in extending credit.

- **What percentage of loans are classified as good vs. bad?**
<div align="center"><img src="https://github.com/Batchaaaaan/Excel_Projects/blob/main/bank-loan-analysis-dashboard/images/visual2.png"></div>

  The business reveals a clear distinction between good and bad loan applications. Out of the total 38,576 applications, 33,243 were classified as good loans, indicating borrowers who successfully met their repayment obligations. In contrast, 5,333 applications were categorized as bad loans, representing cases where borrowers either defaulted or struggled with repayments.

  When expressed as percentages, good loans account for approximately 86.1% of all applications, demonstrating a strong majority of successful repayments. Meanwhile, bad loans make up around 13.82%, highlighting a portion of borrowers who faced financial challenges.

-	**What is the trend in loan application by month?**
<div align="center"> <img src="https://github.com/Batchaaaaan/Excel_Projects/blob/main/bank-loan-analysis-dashboard/images/visual3.png"> </div>

The loan application data reveals a steady increase in the number of applications throughout the year, with the highest recorded in December (4,314) and the lowest in February (2,279). The early months of the year, particularly January and February.

As the year progresses, there is a gradual increase in loan applications. From August onward, there is a noticeable upward trend, with applications increasing from August to October. This rise may be linked to seasonal expenses.

Overall, the data suggests a seasonal pattern in loan applications, where demand is lowest in the first quarter, stable in the middle of the year, and highest in the last quarter.

- **What are the most common loan purposes?**
  <div align="center"> <img src="https://github.com/Batchaaaaan/Excel_Projects/blob/main/bank-loan-analysis-dashboard/images/visual4.png"> </div>

  The most common loan purpose is debt consolidation, with 18,214 applications, indicating that many borrowers seek to manage existing debts by merging multiple liabilities into a single loan. This suggests that a significant portion of loan applicants are looking for financial relief and better repayment structures.

  The second most common loan purpose is for credit card payments (4,998 applications). This aligns with the debt consolidation trend, as borrowers may be seeking to reduce high-interest credit card debt through lower-interest personal loans. Similarly, home improvement (2,876), major purchases (2,110), and small business financing (1,776) represent notable reasons for borrowing, showcasing a mix of necessary spending and investment in assets or businesses.

  Loans for cars (1,497), weddings (928), and medical expenses (667) are also prominent, reflecting essential and life-event-driven financial needs. Meanwhile, vacation (352), educational expenses (315), and renewable energy projects (94) are among the least common reasons for borrowing, possibly because these expenses are either discretionary or funded through alternative means like scholarships or government incentives.

  Overall, the data highlights that most borrowers use loans for financial restructuring (debt consolidation and credit card payments) or major life expenses (home improvement, business, and car purchases).

- **Which state have the highest/lowest loan applications?**
  <div align="center"> <img src="https://github.com/Batchaaaaan/Excel_Projects/blob/main/bank-loan-analysis-dashboard/images/visual5.png"> </div>

  The distribution of loan applications across U.S. states reveals significant variations in borrowing demand, likely influenced by population size, economic activity, and cost of living. California (6,894 applications) leads by a substantial margin, followed by New York (3,701), Florida (2,773), Texas (2,664), and New Jersey (1,822). These states are known for their large populations, higher cost of living, and dynamic economies, which could drive a greater need for financial assistance through loans.

  On the other hand, the states with the lowest number of loan applications include Maine (3), Iowa (5), Nebraska (5), Idaho (6), and Indiana (9). These states generally have smaller populations and lower costs of living, which may reduce the necessity for borrowing. In rural areas, individuals may rely more on savings, local financial aid, or have fewer opportunities to take on loans compared to urban centers.

  <hr>

  ### CONCLUSIONS

  - The business has a total of 38,576 loan applications, indicating a diverse range of borrowers and loan purposes. Among these, the total funded amount is approximately $435.8 million, while the total amount received from repayments is around $473.1 million, demonstrating the overall performance of issued loans.
  - The average interest rate is 12.05%, reflecting the cost of borrowing across various loan grades. Additionally, the average debt-to-income (DTI) ratio stands at 13.33%, a key indicator used by lenders to assess a borrower's financial capacity to handle additional debt. A lower DTI suggests better financial health, while a higher DTI indicates potential financial strain.
  - Loan performance data reveals a clear distinction between good and bad loan applications. Out of the total applications, 33,243 (86.1%) were classified as good loans, indicating successful repayment, while 5,333 (13.82%) were bad loans, representing cases of default or repayment struggles.
  -	The loan application trend follows a seasonal pattern, with the lowest number of applications recorded in February (2,279) and the highest in December (4,314). The first quarter of the year sees low borrowing activity, followed by steady growth in applications mid-year and a significant increase toward the last quarter. This trend suggests that loan demand rises due to seasonal expenses, financial planning, and year-end obligations.
  - Debt consolidation is the most common reason for borrowing, accounting for 18,214 applications, suggesting that many borrowers aim to merge multiple debts into a single, manageable loan. Credit card repayment (4,998 applications) is the second most common loan purpose, further highlighting financial restructuring as a key driver for borrowing. Home improvement (2,876), major purchases (2,110), and small business financing (1,776) also represent significant borrowing needs, reflecting both personal and investment-driven expenses.
  - The distribution of loan applications across U.S. states shows significant variations. California leads with 6,894 applications, followed by New York (3,701), Florida (2,773), Texas (2,664), and New Jersey (1,822). These states generally have higher populations and cost of living, increasing the demand for loans. In contrast, states with the lowest applications include Maine (3), Iowa (5), Nebraska (5), Idaho (6), and Indiana (9), where lower populations and cost of living likely reduce borrowing needs.
  - Loan term preferences indicate that most borrowers opt for shorter repayment periods. 36-month loans (28.2K applications) are more popular than 60-month loans (10.3K applications), suggesting a preference for faster debt repayment to minimize interest costs. However, those choosing longer-term loans may prioritize lower monthly payments for financial flexibility.
  - Employment tenure plays a role in borrowing patterns. The largest group of applicants has 10+ years of experience (8,900 applications), indicating that financial stability increases loan eligibility. However, a significant number of applications come from borrowers with less than one year of employment (4,600 applications), showing that even early-career individuals seek loans despite having a higher perceived risk by lenders. Borrowers with 2-6 years of work experience remain stable, while applications gradually decrease for those with 7-9 years of experience, possibly due to increased financial security.

<hr>

### RECOMMENDATIONS

- Enhance risk assessment measures to reduce bad loans by improving borrower screening criteria, particularly for applicants with high DTI ratios or short employment histories.
- Optimize loan offerings based on seasonal demand by providing tailored loan promotions during high-application periods (Q4) and incentives to boost applications during low-demand months (Q1).
- Expand financial education programs for borrowers, particularly those seeking debt consolidation and credit card repayment loans, to help them better manage finances and avoid repeated borrowing cycles.
- Consider offering flexible repayment options, such as lower interest rates for shorter-term loans to attract borrowers who prefer quick repayment, while ensuring affordable monthly plans for long-term loans.
- Target state-specific loan strategies by focusing on high-demand states such as California, New York, and Florida, while exploring opportunities to increase lending in low-application states through awareness campaigns or customized loan products.
- Develop loan products catering to new employees and self-employed individuals, as a significant portion of applicants have less than one year of work experience, indicating a need for financial assistance early in their careers.
