Loan Prediction --A Statistical Analysis

AUTHOR : PRESTIGE

Date:March 2026

*Project Overview*

This project focuses on statistical analysis and hypothesis testing using a Loan Prediction dataset from Kaggle. The objective of the analysis is to understand the characteristics of loan applicants and identify relationships between income, education, and loan approval status.

The notebook demonstrates important statistical concepts including:

Descriptive statistics
Data cleaning
Distribution analysis
Central Limit Theorem (CLT)
Two-sample t-test
Chi-square test of independence

The project was completed as part of the Week 04 Statistics Assignment Under my Data Science Learning Track.

*Dataset Information*

Dataset Used : Loan Prediction Dataset from Kaggle

The dataset contains demographic and financial information about loan applicants.

* Numeric Columns Used

ApplicantIncome
LoanAmount
Loan_Amount_Term

* Categorical Columns Used

Gender
Education
Married
Loan_Status

*Objectives of the Analysis*

The goals of this project were to:

Explore and clean the dataset
Compute descriptive statistics
Visualize distributions of numeric variables
Demonstrate the Central Limit Theorem
Perform hypothesis testing using:
Two-sample t-test
Chi-square test
Interpret statistical findings in plain language
Data Cleaning Process

Before analysis, the dataset was checked for missing values.

Cleaning Methods Used:

1. Numeric Columns

Missing values were replaced using the median because:

Numeric data contained skewed distributions
Median is less affected by extreme values and outliers

2. Categorical Columns

Missing values were replaced using the mode because:

Categorical data contains labels/text
Mode represents the most common category

This ensured the dataset was complete and suitable for analysis.


*Descriptive Statistics*

Descriptive statistics were calculated for:

ApplicantIncome
LoanAmount
Loan_Amount_Term

The following measures were computed:

Mean
Median
Standard Deviation
Skewness
Kurtosis
Key Findings
Applicant Income

* The income distribution was positively skewed, meaning most applicants had lower incomes while a few applicants earned significantly higher incomes.

* Loan Amount

* Loan amounts were also positively skewed, indicating that smaller loans were more common than large loans.

* Loan Term

* Loan repayment terms showed less variation, meaning many applicants selected similar loan durations.

~Distribution Visualization~

* Histograms were created for:

1. ApplicantIncome
2. LoanAmount

The plots showed that both variables were right-skewed rather than perfectly normally distributed.

This suggests:

Most applicants fall within lower ranges
A few extreme values stretch the distribution to the right
Central Limit Theorem (CLT)

*To demonstrate the Central Limit Theorem:*

1,000 random samples of size 50 were drawn from the LoanAmount column
The mean of each sample was computed
A histogram of the sample means was plotted
Observation

Although the original LoanAmount distribution was skewed, the sampling distribution of the means appeared approximately normal.

This confirms the Central Limit Theorem.

Hypothesis Testing:

* Two-Sample t-test-- The Objective

To determine whether graduates and non-graduates have different average incomes.

Hypotheses: 

1. Null Hypothesis (H₀)

There is no difference in applicant income between graduates and non-graduates.

2. Alternative Hypothesis (H₁)

There is a difference in applicant income between graduates and non-graduates.

*Result*

The p-value obtained from the t-test was compared with a significance level of 0.05.

Interpretation

The analysis showed that education level has a significant influence on applicant income.

Chi-Square Test of Independence : The Objective

To determine whether education level is related to loan approval status.

*Hypotheses*
1. Null Hypothesis (H₀)

Education and loan approval are independent.

2. Alternative Hypothesis (H₁)

Education and loan approval are related.

*Result:*

A chi-square test was performed using a contingency table.

Interpretation

The result suggested that there is a relationship between education level and loan approval status.



This project demonstrated the use of descriptive statistics and hypothesis testing techniques on a real-world financial dataset.

The analysis showed that:

1. Income and loan amount distributions are skewed
2. Sampling distributions become approximately normal through the Central Limit Theorem
3. Education has an influence on both income and loan approval
4. It also highlighted the importance of proper data cleaning and statistical interpretation in data analysis workflows.



See you on the Next one!