# Insurance Claims: Exploratory Data Analysis & Hypothesis Testing

A Python case study on insurance claims data, completed during my data analyst training. It combines customer and claims records into a single 360-degree view, cleans and explores the data, answers business questions with charts, and then uses statistical tests to check whether the patterns in the data are real or could be due to chance.

**Tools:** Python, pandas, NumPy, Matplotlib, Seaborn, SciPy (`scipy.stats`), Jupyter Notebook

---

## Project Overview

The case study has **20 tasks** in two parts:

| Part | Tasks | Focus |
|------|-------|-------|
| **A. Data preparation & exploration** | 1 – 15 | Merging, data audit, type conversion, alert flag, de-duplication, missing values, age categories, business questions, visual analysis |
| **B. Hypothesis testing** | 16 – 20 | Gender, age-group and segment comparisons, a test against a $10,000 benchmark, and claims count vs. claim amount |

The full task list is in the project brief: [`docs/Insurance_Claims_Case_Study_Brief.pdf`](docs/Insurance_Claims_Case_Study_Brief.pdf).

## Dataset

**The datasets are not included in this repository.** They come from a training course and are not mine to redistribute. The notebook expects the two files below, placed in the same folder as the notebook.

| File | Rows | Columns |
|------|------|---------|
| `claims.csv` | 1,100 | `claim_id`, `customer_id`, `incident_cause`, `claim_date`, `claim_area`, `police_report`, `claim_type`, `claim_amount`, `total_policy_claims`, `fraudulent` |
| `cust_demographics.csv` | 1,085 | `CUST_ID`, `gender`, `DateOfBirth`, `State`, `Contact`, `Segment` |

The claims cover **January 2017 to October 2018**. (The brief calls these files `claims_data.csv` and `cust_data.csv`.)

## Approach

**Part A: data preparation and exploration**
- Merged customers and claims on customer ID (1,085 records) and audited the data types.
- Fixed `DateOfBirth`, where two-digit years such as `60` were being read as 2060 instead of 1960.
- Converted `claim_amount` from text such as `$2980` to a number.
- Created an alert flag for injury claims that were not reported to the police.
- Kept only the most recent claim per customer (1,085 → 1,078 records).
- Filled missing values with the mean (continuous columns) and the mode (categorical columns).
- Calculated each customer's age at the time of the claim and grouped customers into Children, Youth, Adult and Senior.
- Answered the business questions and built the charts: pie chart, bar charts, monthly trend line and a faceted bar chart.

**Part B: hypothesis testing** (significance level α = 0.05)

| Task | Question | Test | Result |
|------|----------|------|--------|
| 16 | Do males and females claim similar amounts? | Two-sample t-test | p = 0.336, no significant difference |
| 17 | Is age category related to customer segment? | Chi-square test of independence | p = 0.258, no significant relationship |
| 18 | Are 2018 claims higher than the 2016-17 average of $10,000? | One-sample, right-tailed t-test | p < 0.0001, significantly higher (2018 mean ≈ $12,743) |
| 19 | Do claim amounts differ across age groups? | One-way ANOVA | p = 0.177, no significant difference |
| 20 | Is the number of policy claims related to the claim amount? | Pearson and Spearman correlation | p = 0.463 / 0.936, r ≈ -0.02, no relationship |

## Visual Analysis

**Q11: Share of total claim amount by gender and segment.** Male Gold customers account for the largest share (19.71%), and Female Silver the smallest (14.08%).

<p align="center"><img src="images/q11_claim_share_gender_segment.png" alt="Pie chart of total claim amount share by gender and segment" width="520"></p>

**Q12: Driver-related claims by gender.** Males filed 281 driver-related claims against 221 for females.

<p align="center"><img src="images/q12_driver_claims_by_gender.png" alt="Bar chart of driver-related claims by gender" width="520"></p>

**Q13: Fraudulent claims by age group.** Adults account for 171 fraudulent claims, Youth for 73 and Children for 1.

<p align="center"><img src="images/q13_fraud_claims_by_age_group.png" alt="Bar chart of fraudulent claims by age group" width="520"></p>

**Q14: Monthly trend of total claimed amount (January 2017 to October 2018).** Months are in calendar order, and the total swings between roughly $430K and $800K a month.

<p align="center"><img src="images/q14_monthly_claim_trend.png" alt="Line chart of monthly total claim amount" width="900"></p>

**Q15: Average claim amount by gender and age category, split into non-fraudulent and fraudulent claims.** The Children bars rest on very few claims, so they should be read with caution.

<p align="center"><img src="images/q15_avg_claim_gender_age_fraud.png" alt="Faceted bar chart of average claim amount by gender and age category for fraudulent and non-fraudulent claims" width="900"></p>

**Distribution of claim amount (checked before the hypothesis tests).** Claim amounts are right-skewed, and the log scale shows two distinct groups of small and large claims.

<p align="center"><img src="images/claim_amount_distribution.png" alt="Histograms of claim amount and log of claim amount" width="900"></p>

## Key Findings

- **Segments:** Gold customers had the highest average claim (≈ $12,846), ahead of Platinum (≈ $12,372) and Silver (≈ $12,268).
- **Driver-related claims:** Males filed more than females (281 vs. 221 claims).
- **Fraud:** Adults (30 – 60) had the most fraudulent claims (171), well ahead of Youth (73).
- **Claim severity is rising:** 2018 claim amounts are significantly above the 2016-17 benchmark, which points to a review of pricing, reserves and possible claim inflation.
- **No evidence** that gender or age group changes how much a customer claims, or that customers with more claims claim larger amounts. Claim frequency and claim size look independent and are best modelled separately.

The notebook includes the detailed hypotheses, test steps, p-value conclusions and business implications for every task.

## Repository Structure

```
insurance-claims-eda-hypothesis-testing/
├── Insurance_Claims_Data_Analysis.ipynb   # Full analysis: code, outputs, charts and conclusions
├── docs/
│   └── Insurance_Claims_Case_Study_Brief.pdf   # Scope, data and the 20 tasks
├── images/                                 # Charts shown in this README (exported from the notebook)
├── requirements.txt
├── .gitignore                              # Keeps the CSV data files out of the repository
└── README.md
```

## How to Run

1. Clone this repository.
2. Install the libraries: `pip install -r requirements.txt`
3. Place `claims.csv` and `cust_demographics.csv` in the same folder as the notebook (you need your own copy of the data).
4. Open `Insurance_Claims_Data_Analysis.ipynb` in Jupyter and run all cells.

The notebook already contains saved outputs and charts, so you can read the full analysis directly on GitHub without running anything.

## Author

**Harsh Kumar Sharma**
Aspiring Data Analyst · [GitHub](https://github.com/HarshDataWorks) · [LinkedIn](https://www.linkedin.com/in/harshks1)

---

*This is a training project. The original course material and datasets are not part of this repository; the PDF brief is a summary written in my own words.*
