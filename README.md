# Boston Housing Price Prediction Using Linear Regression

## Project Overview

This project focuses on predicting housing prices using the Boston Housing Dataset. The objective is to analyze the factors affecting housing prices and build a Linear Regression model capable of estimating property values based on multiple housing-related features.

In addition to machine learning, an interactive Power BI dashboard was developed to visualize important trends and relationships within the dataset.

---

## Dataset Description

The Boston Housing Dataset contains various socioeconomic, environmental, and housing-related attributes collected from different areas of Boston.

### Features Used

| Feature | Description |
|----------|-------------|
| CRIM | Per capita crime rate by town |
| ZN | Proportion of residential land zoned for large lots |
| INDUS | Proportion of non-retail business acres |
| CHAS | Charles River dummy variable (1 = near river, 0 = otherwise) |
| NOX | Nitric oxide concentration |
| RM | Average number of rooms per dwelling |
| AGE | Proportion of owner-occupied units built before 1940 |
| DIS | Distance to employment centers |
| RAD | Accessibility to highways |
| TAX | Property tax rate |
| PTRATIO | Pupil-teacher ratio |
| LSTAT | Lower status population percentage |
| MEDV | Median house value (Target Variable) |

**Target Variable:** MEDV (Median House Value)

---

## Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to understand the relationships between different housing features and house prices.

### Visualizations Created

### 1. Rooms vs House Price (RM vs MEDV)

- Positive correlation observed.
- Houses with more rooms generally have higher prices.

### 2. LSTAT vs House Price (LSTAT vs MEDV)

- Strong negative correlation observed.
- Higher LSTAT values are associated with lower house prices.

### 3. Crime Rate vs House Price (CRIM vs MEDV)

- Negative relationship observed.
- Areas with higher crime rates tend to have lower housing prices.

### 4. River Proximity vs House Price (CHAS vs MEDV)

- Compared average housing prices based on proximity to the Charles River.
- River proximity appears to influence property values.

---

## Data Preprocessing

The following preprocessing steps were performed:

- Loaded dataset using Pandas
- Checked data structure and feature information
- Handled feature selection
- Split data into training and testing datasets
- Applied Linear Regression model

### Train-Test Split

- Training Data: 80%
- Testing Data: 20%

---

## Linear Regression Model

A Multiple Linear Regression model was developed using Scikit-Learn.

### Libraries Used

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_squared_error, mean_absolute_error, r2_score
