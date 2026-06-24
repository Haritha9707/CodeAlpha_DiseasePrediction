# Disease Prediction from Medical Data

## Overview
This project predicts the likelihood of heart disease using machine learning algorithms trained on structured medical data.

## Features
- Data preprocessing and cleaning
- Label encoding for categorical features
- Feature scaling
- Train-test split
- Model comparison using multiple classifiers
- Best model saved for future predictions

## Algorithms Used
- Logistic Regression
- Random Forest
- Support Vector Machine (SVM)
- XGBoost

## Dataset
Heart Disease Dataset

## Libraries Used
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- xgboost
- joblib

## Results

| Model | Accuracy |
|--------|----------|
| Random Forest | **88.04%** |
| XGBoost | 86.96% |
| SVM | 86.41% |
| Logistic Regression | 84.78% |

The Random Forest model achieved the highest accuracy and was saved as:

```
disease_prediction_model.pkl
```


![Result](images/result.png)


## Project Structure

```
CodeAlpha_DiseasePrediction/
│
├── dataset/
│   └── heart.csv
│
├── disease_prediction.ipynb
├── disease_prediction_model.pkl
├── requirements.txt
├── README.md
└── images/
```

## Author

Haritha Rajan