# Advertising Budget Regression Analysis (R)

This project builds and evaluates a multiple linear regression model to predict product sales based on advertising budgets.

## Dataset
- 200 observations
- Features:
  - TV advertising spend
  - Radio advertising spend
  - Newspaper advertising spend
- Target:
  - Sales

## Methodology

- Split data into:
  - 150 training observations
  - 50 test observations
- Fit full multiple regression model
- Applied stepwise selection (both directions)
- Evaluated performance using Mean Squared Error
- Visualized Actual vs Predicted values

## Final Model

Sales ~ TV + Radio

Newspaper spending did not significantly improve the model.

## Libraries Used
- tidyverse
- ggplot2