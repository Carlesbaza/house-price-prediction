# House Price Prediction (Ames Housing)

Machine learning models that predict house sale prices and classify houses
as Low, Medium or High price, using the Ames Housing dataset.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Carlesbaza/house-price-prediction/blob/main/House_price.ipynb)

## What I did
- Cleaned the data, handled missing values and encoded categories.
- **Regression:** compared Linear Regression, Random Forest and Gradient Boosting.
- **Classification:** compared Logistic Regression, Random Forest and SVM.
- Showed which features affect price the most.
- Built a small interactive interface with ipywidgets to explore the data.

## Results
| Task | Best model | Score |
|---|---|---|
| Price prediction | Gradient Boosting | R² = 0.93, RMSE ≈ $23,300 |
| Price category | Logistic Regression | Accuracy = 90.7% |

## Tech
Python, scikit-learn, pandas, NumPy, Matplotlib, Seaborn, ipywidgets

## How to run
Open the notebook in Google Colab and upload `ames.csv` when asked.
