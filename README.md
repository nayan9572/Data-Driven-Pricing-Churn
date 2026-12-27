# Pricing & Churn Prediction (Airbnb + Telecom)

**Two supervised ML case studies:**

1. **Part A — Airbnb price prediction:** regression on `log_price`
2. **Part B — Telecom customer churn:** classification of customers likely to leave

## Repository Contents

- `Machine_Learning_projec_Part_A.ipynb` — Airbnb pricing notebook
- `Machine_Learning _Part_B.ipynb` — telecom churn notebook

> Datasets are not included. Place `Airbnb_data.xlsx` and `Customer_data.xlsx` beside the notebooks (exact filenames expected by the code).

## Part A — Airbnb Pricing

- **Features:** property/room type, accommodates, bathrooms, bedrooms, location, reviews, host attributes, amenities, city
- **Pipeline:** cleaning/imputation, `ColumnTransformer` with scaling + one-hot encoding, regression models
- **Result (test set):**

| Model | RMSE | MAE | R² |
|---|---:|---:|---:|
| **XGBoost Regressor** | **0.3889** | **0.2826** | **0.7056** |
| Random Forest Regressor | 0.3929 | 0.2828 | 0.6996 |
| Linear Regression | 0.4626 | 0.3485 | 0.5835 |

Most influential feature: room type (`Entire home/apt`), followed by bathrooms and city.

## Part B — Telecom Churn

- **Pipeline:** cleaning/type conversion, feature engineering, scaling + one-hot encoding, classification models
- **Result (test set):**

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| **Logistic Regression** | **0.8027** | **0.6509** | **0.5535** | **0.5983** | **0.8429** |
| XGBoost Classifier | 0.7913 | 0.6316 | 0.5134 | 0.5664 | 0.8337 |
| Random Forest Classifier | 0.7857 | 0.6224 | 0.4893 | 0.5479 | 0.8222 |

Top churn signals include total charges, tenure, monthly charges, and month-to-month contracts.

## How to Run

```bash
git clone https://github.com/nayan9572/Data-Driven-Pricing-Churn.git
cd Data-Driven-Pricing-Churn
pip install pandas numpy scikit-learn matplotlib seaborn xgboost openpyxl jupyter
jupyter notebook
```

Open each notebook and run all cells after adding the two dataset files.
