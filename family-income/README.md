# Predicting Filipino Household Income

Can household characteristics and assets estimate family income?

## Data
Family Income and Expenditure Survey (Philippine Statistics Authority),
from [OpenML](https://www.openml.org/d/43443): 41,544 households.

## Approach
- Predicted log income, because raw income is heavily right-skewed
- Removed spending and income-related columns to avoid leakage, leaving 38 features
- HistGradientBoostingRegressor with an 80/20 train-validation split

## Results
| Model | MAE (PHP) | R² (log) |
|---|---|---|
| Median baseline | 141,697 | -0.011 |
| Gradient boosting | 73,866 | 0.753 |

5-fold cross-validation: mean R² (log) of **0.755** (standard deviation 0.003).

## Key findings
Cellphone count, family size, employed members, computers and refrigerators
were the strongest predictors. These are associations, not causes.

## Limitations
- MAE was measured on a single validation split
- The average error is still large relative to the median income (PHP 164,080)