# Residual Analysis

## Final Model Used

The residual analysis was performed using the final multiple regression model, which included:

- Marketing Spend
- Footfall
- Inventory Availability (%)
- Region_North
- Region_South
- Region_West

The dependent variable was Monthly Sales.

---

## Predicted Sales and Residuals

Predicted monthly sales were obtained from the regression output generated in Microsoft Excel.

Residuals were calculated as:

Residual = Actual Monthly Sales − Predicted Monthly Sales

Positive residuals indicate that actual sales were higher than predicted by the model, while negative residuals indicate that actual sales were lower than predicted.

---

## Five Largest Positive Residuals

| Observation | Residual |
|------------:|---------:|
| 112 | 123,539.30 |
| 104 | 114,468.23 |
| 202 | 110,775.45 |
| 291 | 98,971.54 |
| 83 | 89,277.25 |

These stores performed significantly better than predicted. This may indicate the presence of additional business factors not included in the regression model, such as local promotions, exceptional customer service, favourable market conditions, or seasonal demand.

---

## Five Largest Negative Residuals

| Observation | Residual |
|------------:|---------:|
| 67 | -162,777.14 |
| 45 | -140,983.94 |
| 90 | -122,167.79 |
| 33 | -119,011.82 |
| 306 | -111,236.36 |

These stores performed below the model's predictions. Possible reasons include operational issues, stronger local competition, temporary supply constraints, or other external factors not captured in the available dataset.

---

## Overall Interpretation

The residuals include both positive and negative values, indicating that the regression model does not consistently over-predict or under-predict monthly sales.

Although the model explains approximately 81.14% of the variation in monthly sales, individual stores still exhibit prediction errors. This suggests that additional variables such as store management quality, local events, weather, customer demographics, or competitor activities could further improve the model's predictive performance.