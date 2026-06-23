# JPMorgan Chase & Co. Quantitative Research Virtual Experience Program

## Overview

This repository contains solutions for all four tasks completed as part of the JPMorgan Chase & Co. Quantitative Research Virtual Experience Program on Forage.

The project focuses on applying data analysis, forecasting, quantitative modeling, credit risk assessment, and financial engineering techniques using Python.

---

## Project Structure

```
.
├── Nat_Gas.csv
├── Task 3 and 4_Loan_Data.csv
│
├── JPM_Natural_Gas_Price_Forecast.py
├── JPM_Gas_Storage_Pricing_Model.py
├── JPM_Loan_Default_Expected_Loss_Model.py
├── JPM_FICO_Rating_Map_Quantization.py
│
└── README.md
```

---

# Task 1: Natural Gas Price Forecasting

## Objective

Analyze historical natural gas prices and estimate prices for any date in the past or future.

## Approach

* Loaded monthly natural gas price data.
* Performed exploratory data analysis.
* Identified trend and seasonal patterns.
* Used:

  * Linear Interpolation for historical dates.
  * Linear Regression with seasonal effects for future forecasting.
* Forecasted prices up to one year beyond available data.

## Features

* Historical price estimation.
* Future price forecasting.
* Data visualization.
* Seasonal trend analysis.

## Key Function

```python
estimate_price(date)
```

Returns estimated natural gas price for any input date.

---

# Task 2: Natural Gas Storage Contract Pricing

## Objective

Develop a prototype pricing model for a natural gas storage contract.

## Inputs

* Injection dates
* Withdrawal dates
* Injection rate
* Withdrawal rate
* Storage capacity
* Storage costs

## Approach

The model calculates:

### Purchase Cost

```text
Gas Purchased × Purchase Price
```

### Sales Revenue

```text
Gas Sold × Selling Price
```

### Storage Cost

```text
Average Inventory × Storage Cost × Storage Duration
```

### Contract Value

```text
Revenue − Purchase Cost − Storage Cost
```

## Key Function

```python
price_storage_contract()
```

Returns the net value of a storage contract.

---

# Task 3: Probability of Default & Expected Loss Modeling

## Objective

Predict the probability that a borrower will default on a loan and estimate the expected loss.

## Approach

* Used Logistic Regression.
* Trained model on borrower attributes:

  * Income
  * Loan Outstanding
  * Total Debt Outstanding
  * FICO Score
  * Years Employed
  * Credit Lines Outstanding

## Formula

### Probability of Default (PD)

Predicted by Logistic Regression.

### Loss Given Default (LGD)

```text
LGD = 1 − Recovery Rate
```

Recovery Rate Assumed:

```text
10%
```

### Exposure at Default (EAD)

```text
Outstanding Loan Amount
```

### Expected Loss

```text
EL = PD × LGD × EAD
```

## Key Functions

```python
predict_default_probability()
```

```python
expected_loss()
```

Returns:

* Probability of Default
* Expected Loss

---

# Task 4: FICO Score Quantization & Rating System

## Objective

Create a rating system that maps FICO scores into credit ratings.

## Approach

* Applied quantization to divide borrowers into buckets.
* Computed default probability within each bucket.
* Generated a rating scale where:

```text
Rating 1  → Best Credit Quality
Rating N  → Worst Credit Quality
```

## Features

* Automatic bucket generation.
* Credit rating assignment.
* Default probability calculation per bucket.

## Key Functions

```python
create_rating_map()
```

Generates bucket boundaries and ratings.

```python
get_rating()
```

Returns rating for a given FICO score.

---

# Technologies Used

* Python
* Pandas
* NumPy
* Scikit-Learn
* Matplotlib

---

# Key Quantitative Concepts Covered

* Time Series Forecasting
* Seasonal Trend Analysis
* Financial Contract Valuation
* Logistic Regression
* Credit Risk Modeling
* Probability of Default (PD)
* Loss Given Default (LGD)
* Exposure at Default (EAD)
* Expected Loss (EL)
* Quantization
* Credit Rating Systems

---

# Results

### Task 1

✔ Natural gas price forecasting model developed.

### Task 2

✔ Natural gas storage contract valuation model implemented.

### Task 3

✔ Credit default prediction model created.

### Task 4

✔ FICO-based credit rating framework generated.

---

# Learning Outcomes

Through this project, I gained practical experience in:

* Financial data analysis
* Commodity price forecasting
* Energy derivatives pricing
* Credit risk analytics
* Machine learning for finance
* Quantitative modeling
* Python-based financial engineering

---

## Author

**Yuval S. Patel**


