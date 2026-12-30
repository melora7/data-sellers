# Seller Performance Analysis

## Project Overview

This project analyzes seller performance in the Brazilian E-Commerce Public Dataset by Olist. The objective is to identify factors associated with seller performance and customer satisfaction.

## Objectives

- Build a seller-level dataset.
- Analyze seller activity, sales, delivery performance, and customer reviews.
- Investigate factors associated with customer review scores.
- Explore whether delivery performance explains differences between sellers.

## Methodology

### 1. Data Preparation
Created a seller-level dataset containing:
- Seller location
- Delivery delay to carrier
- Customer waiting time
- Seller activity period
- Number of orders and products sold
- Total sales
- Review score metrics

### 2. Exploratory Data Analysis
Explored seller-level distributions, summary statistics, and outliers.

### 3. Linear Regression
Used Ordinary Least Squares (OLS) regression to investigate relationships between seller characteristics and average review scores.

### 4. Seller State Analysis
Examined the relationship between seller location and review scores, then added customer waiting time to the regression model.

## Key Findings

- The average seller review score was approximately 4.10.
- Seller activity was highly skewed: the median seller received 7 orders, compared with a mean of approximately 33.65.
- The numerical regression model explained approximately 19.4% of the variation in review scores.
- Customer waiting time had a statistically significant negative association with review scores.
- Seller state alone explained very little variation in review scores (R-squared = 0.007).
- After controlling for waiting time, seller-state coefficients were no longer statistically significant.

These findings suggest that delivery experience may be more informative than seller location when analyzing customer review scores. The results indicate associations, not causation.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Jupyter Notebook
- Git & GitHub

## Repository Structure

```text
data-sellers/
├── sellers.ipynb
├── README.md
├── Makefile
└── tests/
```

## Conclusion

The analysis highlights the importance of delivery performance in seller evaluation. Reducing customer waiting time may be a useful direction for improving customer satisfaction and marketplace quality.
