# Hillstrom Email Marketing – Uplift Modelling
Customer uplift modelling using the Hillstrom Email Marketing dataset. Implements a two-model Logistic Regression approach to estimate incremental email impact, rank customers by predicted uplift, and evaluate targeting effectiveness using decile analysis and Qini curves.

## Project Overview

This project applies **Machine Learning and Uplift Modelling** to the Hillstrom Email Marketing dataset to identify customers whose visiting behaviour is most likely to change as a result of receiving a marketing email.

Rather than simply predicting which customers will visit a website, the project estimates the incremental impact of sending an email to each customer.

The ultimate business objective is to help the marketing team allocate its limited campaign budget more effectively by targeting customers with the highest predicted uplift.

## Business Problem

A retailer conducted a randomised email marketing experiment involving 64,000 customers. Some customers received marketing emails, while others were deliberately held back as a control group.

The marketing team wants to identify the customers who are most likely to visit the website because of receiving an email.

With a targeting budget covering only 30% of the customer base, the challenge is to identify the customers who will generate the greatest incremental response.

## Project Objectives

- Assess and validate the randomised experiment.
- Explore customer characteristics and visit behaviour.
- Estimate the Average Treatment Effect (ATE).
- Develop a two-model uplift approach using Logistic Regression.
- Estimate individual customer uplift scores.
- Rank customers according to predicted uplift.
- Divide customers into ten equal deciles and measure actual uplift in each group.
- Evaluate targeting effectiveness using Qini curves and random targeting benchmarks.
- Identify the highest-potential customers for a limited marketing budget.

## Dataset Description

The project uses the Hillstrom Email Marketing dataset.

- **Observations:** 64,000 customers.
- **Features:** 12 original columns.
- **Missing values:** None reported.
- **Duplicate-looking observations:** 6,562 retained because no unique customer ID is available to establish that they are duplicate customers.

### Model Features

The pre-treatment variables include:

- `recency`
- `history_segment`
- `history`
- `mens`
- `womens`
- `zip_code`
- `newbie`
- `channel`

### Treatment Variable

The original `segment` column is used to create a binary treatment variable:

- `1` – Received either marketing email.
- `0` – Received no email (control).

### Target Variable

- `visit` – Whether the customer visited the website.

The `conversion` and `spend` variables are retained for secondary outcome and financial analysis, not used as model predictors.

## Methodology

### 1. Data Cleaning and Experiment Validation
- Inspected data types and missing values.
- Examined duplicate-looking records without dropping them.
- Created the binary treatment variable.
- Assessed treatment and control group balance using descriptive statistics and Standardised Mean Differences (SMD).

### 2. Exploratory Data Analysis
- Examined customer characteristics and visit rates.
- Compared treatment and control outcomes.
- Estimated the Average Treatment Effect (ATE).
- Examined differences across customer segments.
- Considered the email campaign cost and targeting budget.

### 3. Train-Test Strategy
- Reserved 30% of the dataset as a hold-out set before model development.
- Used stratified splitting based on treatment and visit outcomes.
- Applied `random_state=42` for reproducibility.
- Kept the hold-out set separate for final evaluation.

### 4. Uplift Modelling – Two-Model Approach (T-Learner)

Implemented two separate Logistic Regression models:

**Treatment Model:** Estimates the probability of a customer visiting after receiving an email.

**Control Model:** Estimates the probability of a customer visiting without receiving an email.

The predicted uplift is calculated as:

`Predicted Uplift = P(Visit | Email) - P(Visit | No Email)`

Positive uplift indicates a predicted increase in visit probability from sending an email, while negative uplift indicates a predicted decrease.

### 5. Model Evaluation

The project evaluates the model's ability to rank customers according to their estimated incremental response.

Key evaluation methods include:

- **Uplift Decile Analysis:** Ranks customers by predicted uplift and divides them into ten equal groups.
- **Actual Uplift:** Compares observed treatment and control visit rates within each decile.
- **Standard Error (SE):** Quantifies uncertainty in the observed uplift estimate.
- **95% Confidence Interval:** Provides a range for the estimated actual uplift.
- **Qini Curve:** Measures incremental visits gained as progressively larger portions of the ranked customer list are targeted.
- **Random Targeting Benchmark:** Compares model-based targeting against selecting customers randomly.
- **Top-30% Targeting:** Evaluates the expected benefit of targeting the highest-ranked 30% of customers.

## Key Business Considerations

The project distinguishes between predicting customer response and estimating incremental treatment impact.

A customer with a high probability of visiting may have visited without receiving an email. Uplift modelling helps identify customers for whom the marketing intervention is expected to make a difference.

The model therefore supports more informed campaign allocation rather than simply targeting customers with the highest predicted response probability.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Logistic Regression
- Statistical analysis
- Jupyter Notebook

## Project Structure

```text
hillstrom-email-uplift-modeling/
│
├── notebooks/
│   └── uplift_modeling.ipynb
**Notebook:**[Hillstrom Email Marketing - Uplift Modelling](https://github.com/Nkjulian24/hillstrom-email-uplift-modeling/blob/main/Hillstrom%20Email%20Marketing%20-%20Uplift%20Modelling.ipynb)
│
├── outputs/
│   ├── uplift_decile_table.csv
│   └── qini_curve.png
│
├── README.md
└── requirements.txt
```

**Notebook:**[Hillstrom Email Marketing - Uplift Modelling](https://github.com/Nkjulian24/hillstrom-email-uplift-modeling/blob/main/Hillstrom%20Email%20Marketing%20-%20Uplift%20Modelling.ipynb)


## Limitations

- Individual customer treatment effects cannot be directly observed because each customer belongs to either the treatment or control group.
- Uplift estimates are statistical estimates, not guaranteed individual outcomes.
- Results from one historical marketing experiment may not generalise to future campaigns.
- Confidence intervals and sampling variation should be considered when interpreting decile-level results.
- A fresh randomised control group is necessary to validate future campaign performance.

## Conclusion

This project demonstrates how uplift modelling can support data-driven marketing decisions by estimating the incremental effect of an intervention rather than relying solely on conventional response prediction.

By combining a two-model Logistic Regression approach, customer ranking, decile evaluation and Qini analysis, the project provides a framework for identifying and prioritising customers for more efficient email marketing campaigns.

---

**Project Category:** Machine Learning | Uplift Modelling | Causal Marketing Analytics

**Dataset:** Hillstrom Email Marketing Dataset

**Approach:** Two-Model Logistic Regression (T-Learner)
