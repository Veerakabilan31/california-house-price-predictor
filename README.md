# California House Price Predictor

Predicts median house value from census data using scikit-learn.

## Approach
- Dataset: California Housing (20,640 areas, 8 features)
- 80/20 train-test split (random_state=42)
- Compared Linear Regression with Random Forest

## Results
| Model | RMSE | R2 |
|---|---|---|
| Linear Regression | 0.746 | 0.576 |
| Random Forest | 0.505 | 0.805 |

## Key findings
- Median income is the strongest predictor (importance 0.52)
- Location (latitude + longitude) is combined ~0.18
- Random Forest cut the error by about a third
## Feature importance
![Feature Importance](feature_importance.png)

## Limitations
- No hyperparameter tuning yet
- Feature importance shows what the model uses, not what causes prices
- Prices are from 1990 census data

## Tools
Python, Pandas, NumPy, scikit-learn, Matplotlib
