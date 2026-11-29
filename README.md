# Lending Case Study: Loan Default Risk (EDA)

Exploratory data analysis of past consumer loans to find the applicant and loan attributes that signal a higher risk of default. Group project from the IIIT Bangalore Executive PG Programme in ML & AI, by Abhishek Raj P and Praharika Reddy.

**Notebook:** [Group_Facilitator_AbhishekRaj P.ipynb](Group_Facilitator_AbhishekRaj%20P.ipynb) · **Data dictionary:** [Data_Dictionary.xlsx](Data_Dictionary.xlsx) · **Write-up:** [Lending case study.pdf](Lending%20case%20study.pdf)

## Problem

A consumer finance company has to decide whether to approve each loan application. Two risks pull in opposite directions:

- Rejecting an applicant who would have repaid loses business.
- Approving an applicant who defaults loses money.

The goal is to find patterns in past applications that predict default, so the lender can deny the loan, reduce the amount, or price the risk with a higher interest rate.

## Approach

- Data cleaning: dropped empty, single-value and post-loan columns, imputed missing employment length, converted interest rate and employment length to numbers
- Univariate, segmented univariate and bivariate analysis of charged-off vs fully paid loans
- Derived bins for income, loan amount and interest rate to compare default rates across segments

## Key findings

Default rates are noticeably higher when:

- The loan is for home improvement and annual income is 60k to 70k
- Home ownership is MORTGAGE and income is 60k to 70k, or the loan is 14k to 16k
- The interest rate is 21% to 24% and income is 70k to 80k
- The loan is 30k to 35k at an interest rate of 15% to 17.5%
- The loan is for a small business and above 14k
- The grade is F with a loan of 15k to 20k, or the grade is G with an interest rate above 20%
- Employment length is 10+ years and the loan is 12k to 14k
- Income is verified and the loan is above 16k

## Tech

Python · Pandas · NumPy · Matplotlib · Seaborn · Jupyter

## References

- [An extensive guide to exploratory data analysis](https://towardsdatascience.com/an-extensive-guide-to-exploratory-data-analysis-ddd99a03199e)
- [What is exploratory data analysis](https://www.geeksforgeeks.org/what-is-exploratory-data-analysis/)
