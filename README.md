# Analysis of Crime in Los Angeles: Trends and Predictive Modelling

## Project Overview
This project performs an in-depth analysis of over 900,000 crime records in Los Angeles (2020 - 2024). The goal was to uncover patterns in victim demographics and geographic hotspots, while ultimately building a model to predict the efficiency of crime resolution.

## The Dataset
* **Size:** 900,000+ records.
* **Scope:** Crime types, locations (Area/Bureau), victim demographics (age, descent, gender), and weapon usage.
* **Source:** LA City website.

## Data Engineering & Analysis
To ensure the integrity of the analysis, I performed the following:
* **Preprocessing:** Handled missing values using zero-value imputation and addressed outliers using the **Interquartile Range (IQR)** method.
* **Feature Engineering:** Derived time-based features (Time to Report) and encoded categorical variables for the model.
* **EDA:** Visualised crime trends across different LA areas and analysed victim demographic distributions to identify high-risk groups.

## Machine Learning Phase
I implemented a **Random Forest Regressor** to identify which factors most significantly influence the time taken to solve a crime.
* **Result:** Achieved an accuracy of **92%**.
* **Key Insight:** Feature importance analysis revealed that Time to Report was the strongest predictor of case resolution speed.

## Tech Stack
* **Language:** Python
* **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-Learn
* **Environment:** Jupyter Notebook

---
**Coursework Project:** Principles of Data Science  
**Status:** Completed (Jan 2025)
