# Regression Model Equations

## Simple Regression Model 1

Monthly Sales = 560613.62 + 2.1354 × Marketing Spend

### Interpretation

- Every additional ₹1 spent on marketing is associated with an increase of approximately ₹2.14 in monthly sales.
- Marketing spend is statistically significant but explains only 16.8% of sales variation.

---

## Simple Regression Model 2

Monthly Sales = 446410.58 + 35.678 × Footfall

### Interpretation

- Every additional customer visiting the store is associated with approximately ₹35.68 higher monthly sales.
- Footfall is a very strong predictor of sales.

---

## Multiple Regression Model

Monthly Sales =
131460.31
+ 1.186 × Marketing Spend
+ 33.87 × Footfall
+ 2818.21 × Inventory Availability
+ 10547.38 × Region_North
+ 21940.49 × Region_South
+ 17491.37 × Region_West

---

## Coefficient Interpretation

Marketing Spend:
Increasing marketing expenditure is associated with higher monthly sales.

Footfall:
Stores with greater customer traffic generally achieve higher sales.

Inventory Availability:
Higher inventory availability is associated with increased monthly sales.

Region Dummy Variables:
East was selected as the reference category.

Region_North compares North stores with East stores.

Region_South compares South stores with East stores.

Region_West compares West stores with East stores.

---

## Reference Category

East Region

---

## Final Model Selected

The multiple regression model was selected because it achieved the highest R Square value (81.14%) and included the largest number of statistically significant business variables.