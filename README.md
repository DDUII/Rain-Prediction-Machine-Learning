# Rain Prediction with Machine Learning

A notebook that predicts whether it will rain, using past weather data.

## What it does
- Cleans the data and handles outliers and missing values
- Explores temperature, humidity, wind speed and pressure with charts
- Balances the classes with oversampling
- Trains a model and tunes it with grid search
- Checks the result with cross-validation, precision, recall, F1 and ROC AUC

## Results
| Measure | Score |
|---|---|
| Training accuracy | 95.9% |
| Testing accuracy | 92.7% |
| ROC AUC | 0.974 |

## Tools used
Python, pandas, NumPy, scikit-learn, imbalanced-learn, SciPy, Matplotlib, seaborn

## How to run it
1. Run `pip install notebook pandas numpy scikit-learn imbalanced-learn scipy matplotlib seaborn`.
2. Put the dataset, `weatherHistory.csv`, in this folder. It isn't included here.
3. Run `jupyter notebook` and open `rain_prediction.ipynb`.

You can read the notebook and its charts on GitHub without running it.

## About
Made by Darrek Poh in July 2023.
