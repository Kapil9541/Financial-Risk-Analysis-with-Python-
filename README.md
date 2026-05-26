# Financial Risk Analysis using Transaction Data

## Project Overview

This project focuses on analyzing customer financial behavior using transaction data to identify spending patterns, customer segments, and potential financial risks. The goal is to support data-driven decision-making by understanding customer transaction behavior and detecting suspicious activities.

---

## Problem Statement

Financial institutions process a large number of customer transactions every day. Detecting unusual behavior and identifying financially risky accounts manually is difficult and time-consuming.

This project aims to:

* Analyze customer transaction patterns
* Segment customers based on transaction behavior
* Identify potential financial risks
* Detect suspicious activities using statistical techniques
* Generate insights for improved monitoring and decision-making

---

## Dataset Information

The dataset contains customer transaction-related information including:

* Transaction Amount
* Transaction Type
* Account Balance
* Transaction Frequency
* Date Information
* Customer Account Details

---

## Technologies & Libraries Used

### Programming Language

* Python

### Libraries

* pandas
* numpy
* matplotlib
* seaborn
* scipy
* datetime

### Tools

* Jupyter Notebook
* GitHub

---

## Project Workflow

### 1. Data Cleaning and Preparation

Performed preprocessing tasks such as:

* Removed non-numeric characters from transaction amounts
* Converted date columns into datetime format
* Standardized categorical variables
* Handled missing and inconsistent values

---

### 2. Transaction Analysis

Calculated:

* Monthly Credit totals
* Monthly Debit totals
* Net transaction volume
* Spending and saving patterns

Analysis revealed fluctuations in transaction behavior over different periods.

---

### 3. Customer Segmentation

Customers were segmented using quantile-based methods into:

* Low Volume Customers
* Medium Volume Customers
* High Volume Customers

---

### 4. Customer Profile Creation

Created customer profiles such as:

#### High Net Inflow Accounts

Customers with strong positive transaction inflow.

#### High Frequency Low Balance Accounts

Customers with frequent transactions but low balances.

#### Low/Negative Balance Accounts

Potential financially stressed customers.

---

### 5. Financial Risk Detection

Risk indicators used:

#### Anomaly Detection

* Used IQR (Interquartile Range) method
* Detected unusual transaction values

#### Balance Volatility

* Measured using Coefficient of Variation (CV)

#### Overdraft Detection

* Identified accounts with negative balances

Combined these indicators to identify suspicious accounts.

---

## Exploratory Data Analysis

Visualizations performed:

* Monthly Credit vs Debit trends
* Transaction amount distribution
* Boxplots for outlier detection
* Balance vs Risk Score relationship
* Top performing accounts

---

## Hypothesis Testing

### Hypothesis

**Null Hypothesis (H₀):**
No difference exists in average balances across transaction volume segments.

**Alternative Hypothesis (H₁):**
At least one segment differs.

### Results

* p-value ≈ 0.946
* Significance level = 0.05

### Conclusion

Failed to reject the null hypothesis.

This indicates that transaction frequency alone does not significantly impact account balances.

---

## Key Findings & Insights

* High transaction activity does not necessarily indicate higher financial strength.
* Transaction frequency does not significantly affect account balance.
* Certain customers exhibit unstable financial behavior.
* Accounts with anomalies and high volatility may indicate potential risk.

---

## Recommendations

* Monitor accounts with high volatility closely.
* Track overdraft behavior regularly.
* Focus on high-value customers for customer engagement.
* Improve risk detection systems using multiple indicators rather than relying on a single metric.

---

## Future Improvements

Potential enhancements:

* Implement machine learning models for fraud prediction
* Add real-time transaction monitoring
* Create interactive dashboards using Power BI/Tableau
* Build predictive risk scoring systems

---

## Project Outcome

This project demonstrates how data analysis techniques can help identify customer behavior patterns and detect financial risks, enabling better financial monitoring and business decision-making.

---

## Author

Kapil Khatana

Motivated Data Scientist | Python | SQL | Machine Learning | Data Visualization
