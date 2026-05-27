
# Crypto Return Prediction

This project applies quantitative feature engineering and machine learning to financial time series data, exploring return predictability and signal extraction from high-frequency market data — techniques directly applicable to algorithmic trading research and quantitative risk analytics.

## Project Overview

This project explores the use of machine learning models for predicting minute-level Bitcoin return direction.

The workflow includes:

- Financial data preprocessing
- Exploratory data analysis (EDA)
- Quantitative feature engineering
- Predictive modeling
- Model evaluation and interpretation

The project uses historical Bitcoin market data and constructs engineered financial features such as:

- Rolling volatility
- Momentum indicators
- Moving averages
- Rolling volume statistics

## Project Structure
```text
notebooks/
│
├── 01_data_loading_cleaning.ipynb
├── 02_eda_feature_engineering.ipynb
└── 03_modeling_evaluation.ipyn
```

## Models Used

* Logistic Regression
* Random Forest Classifier

## Key Findings

* Minute-level Bitcoin returns are highly noisy and difficult to predict
* Engineered quantitative features contain limited but nontrivial predictive signal
* Logistic regression and random forest models achieved similar predictive performance
* Model interpretation suggests weak directional predictability in short-horizon crypto markets

## Technologies

* Python
* Pandas
* Numpy
* Matplotlib
* Scikit-learn
* Jupyter Notebook

## Dataset

Historical BTC/USD minute-level market data sourced from Kaggle.

## Future Improvements

* Additional feature engineering
* Time-series cross validation
* Deep learning models
* Strategy backtesting
* Market microstructure features
