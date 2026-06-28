# Regression-Based Business Insights & Model Interpretation

## Business Problem Summary

The objective of this project is to identify the key business factors associated with monthly sales performance across retail stores using regression analysis. The findings are intended to help business leadership make informed decisions regarding marketing investment, inventory management, customer footfall, and regional performance.

Regression analysis was used to examine the relationship between monthly sales and multiple operational variables while comparing different regression models to identify the best-performing model.

---

# Dataset Description

The dataset contains monthly operational and sales information for multiple retail stores.

## Variables Included

| Variable | Type |
|----------|------|
| store_id | Identifier |
| month | Date |
| region | Categorical |
| store_type | Categorical |
| marketing_spend | Numerical |
| footfall | Numerical |
| avg_discount_pct | Numerical |
| staff_count | Numerical |
| inventory_availability_pct | Numerical |
| competitor_distance_km | Numerical |
| holiday_flag | Binary |
| customer_rating | Numerical |
| monthly_sales | Dependent Variable |
| monthly_profit | Numerical |

---

# Data Preparation

The original dataset was preserved without modification in the **Original_Data** worksheet.

Data cleaning was performed using a separate **Cleaned_Data** worksheet.

The following preprocessing steps were completed:

- Checked for missing values
- Checked for duplicate records
- Verified data types
- Replaced missing values in **competitor_distance_km** using the column mean
- Replaced missing values in **customer_rating** using the column mean
- No duplicate records were found

---

# Dependent Variable

- Monthly Sales

---

# Independent Variables Considered

The following variables were evaluated during regression analysis:

- Marketing Spend
- Footfall
- Inventory Availability (%)
- Customer Rating
- Average Discount (%)
- Staff Count
- Competitor Distance
- Region (Dummy Variables)

---

# Regression Approach

Three regression models were developed.

## Model 1

Simple Linear Regression

Dependent Variable:

- Monthly Sales

Independent Variable:

- Marketing Spend

Result:

- R² = 0.168

Marketing spend showed a statistically significant positive relationship with monthly sales but explained only a small proportion of sales variation.

---

## Model 2

Simple Linear Regression

Dependent Variable:

- Monthly Sales

Independent Variable:

- Footfall

Result:

- R² = 0.736

Footfall demonstrated a strong positive relationship with monthly sales and explained a substantial proportion of sales variation.

---

## Final Model

Multiple Linear Regression

Dependent Variable:

- Monthly Sales

Independent Variables:

- Marketing Spend
- Footfall
- Inventory Availability (%)
- Region_North
- Region_South
- Region_West

Result:

- R² = 0.811
- Adjusted R² = 0.808

The multiple regression model provided the strongest explanatory power and was selected as the final model.

---

# Dummy Variable Approach

The categorical variable **Region** was converted into dummy variables.

Dummy variables created:

- Region_North
- Region_South
- Region_West

Reference Category:

- East

East was intentionally omitted to avoid the dummy variable trap (perfect multicollinearity). The coefficients of the dummy variables represent differences in monthly sales relative to stores located in the East region.

---

# Model Comparison Summary

| Model | R² | Conclusion |
|--------|----|------------|
| Marketing Spend | 0.168 | Moderate predictor |
| Footfall | 0.736 | Strong predictor |
| Multiple Regression | 0.811 | Best model selected |

The multiple regression model outperformed both simple regression models and provided the most comprehensive explanation of monthly sales variation.

---

# Final Model Selected

The multiple regression model was selected because:

- Highest R² (81.14%)
- Included multiple statistically significant predictors
- Better explained business performance
- More suitable for strategic decision-making

---

# Key Business Findings

The analysis identified the following factors as the strongest contributors to monthly sales:

- Higher customer footfall
- Increased marketing spend
- Better inventory availability

Regional analysis showed that:

- South stores significantly outperformed East stores.
- West stores also performed significantly better than East stores.
- North stores did not show a statistically significant difference compared to East stores.

---

# Business Recommendation

Based on the regression analysis, leadership should prioritise initiatives that increase customer footfall while maintaining high inventory availability.

Marketing investments should continue because they are positively associated with sales, although their effect is smaller than customer footfall.

Further investigation should be conducted to understand why stores located in the South and West consistently perform better than stores in other regions.

---

# Assumptions and Limitations

This analysis has several limitations.

- Regression analysis identifies statistical associations but does not establish causation.
- External factors such as economic conditions, weather, local competition, promotions, and management quality were not included in the dataset.
- Some unexplained variation remains despite the high explanatory power of the final model.

Therefore, regression results should be used alongside business judgement when making strategic decisions.

---

# Repository Contents

This repository includes:

- Original dataset
- Regression workbook
- Simple regression models
- Multiple regression model
- Dummy variable creation
- Model comparison
- Residual analysis
- Regression summary
- Model equations
- Final business recommendation
- Supporting screenshots

---

# Screenshots Included

The repository contains the following screenshots:

- simple_regression_output.png
- multiple_regression_output.png
- residuals_preview.png
- model_comparison_preview.png
