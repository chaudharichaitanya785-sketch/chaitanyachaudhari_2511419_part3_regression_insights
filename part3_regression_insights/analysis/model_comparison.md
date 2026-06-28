# Model Comparison

## Objective

The objective of this analysis was to identify the factors most strongly associated with monthly sales using regression analysis.

---

## Model Comparison

| Model | Dependent Variable | Independent Variables | R Square | Significant Variables | Business Usefulness | Limitations |
|--------|--------------------|-----------------------|----------|-----------------------|--------------------|-------------|
| Simple Regression Model 1 | Monthly Sales | Marketing Spend | 0.168 | Marketing Spend | Shows marketing has a positive effect on sales but explains only a small portion of sales variation. | Does not consider customer visits, inventory, or regional differences. |
| Simple Regression Model 2 | Monthly Sales | Footfall | 0.736 | Footfall | Strong predictor of monthly sales. Useful for understanding the importance of customer traffic. | Ignores marketing, inventory availability, and regional differences. |
| Multiple Regression Model | Monthly Sales | Marketing Spend, Footfall, Inventory Availability, Region Dummies | 0.811 | Marketing Spend, Footfall, Inventory Availability, Region South, Region West | Best model for business decision-making because it explains over 81% of sales variation. | Regression identifies association but does not prove causation. Other external factors are not included. |

---

## Final Model Selected

The multiple regression model was selected as the final model because it has the highest R Square value (0.811), includes multiple business variables, and provides the strongest explanatory power.

It offers better insights for business decision-making than either of the simple regression models.