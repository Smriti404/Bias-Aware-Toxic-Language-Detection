# Bias-Aware Toxic Language Detection

## Overview

This project detects toxic comments using Natural Language Processing (NLP) and Machine Learning. It compares multiple classification algorithms including Logistic Regression, Naive Bayes, Random Forest, and XGBoost on the Jigsaw Toxic Comment dataset.

## Dataset

Dataset: Jigsaw Toxic Comment Classification Challenge

Files used:
- train.csv
- test.csv
- test_labels.csv

## Features

- Text preprocessing
- Lowercasing
- URL removal
- HTML removal
- Emoji removal
- Punctuation removal
- Stopword removal
- Lemmatization
- TF-IDF Vectorization
- Model comparison
- Confusion Matrix
- ROC Curve
- Model persistence using Joblib

## Models

- Logistic Regression
- Multinomial Naive Bayes
- Random Forest
- XGBoost

## Results

| Model | Accuracy | Precision | Recall | F1 Score |
|--------|----------|-----------|--------|----------|
| Logistic Regression | 95.75% | 92.69% | 60.48% | 73.19% |
| Naive Bayes | 94.75% | 94.24% | 48.18% | 63.77% |
| Random Forest | **95.79%** | 88.40% | **64.50%** | **74.58%** |
| XGBoost | 95.53% | 91.63% | 58.71% | 71.57% |

Random Forest achieved the best F1-score among all models.

## Project Structure

```
Bias-Aware-Toxic-Language-Detection
│
├── data/
│   ├── train.csv
│   ├── test.csv
│   ├── test_labels.csv
│   ├── train_clean.csv
│   └── test_clean.csv
│
├── notebook/
│   └── Bias_Aware_Toxicity_Detection.ipynb
│
├── src/
│   ├── random_forest_model.pkl
│   └── tfidf_vectorizer.pkl
│
├── requirements.txt
├── README.md
└── .gitignore
```

## Installation

```bash
git clone <repository-url>

cd Bias-Aware-Toxic-Language-Detection

pip install -r requirements.txt
```

## Run

Launch Jupyter Notebook

```
jupyter lab
```

or

```
jupyter notebook
```

Open

```
Bias_Aware_Toxicity_Detection.ipynb
```

## Future Improvements

- Deep Learning (LSTM)
- BERT
- RoBERTa
- DistilBERT
- Explainable AI using SHAP/LIME

## Author

Smriti 
s26riti@gmail.com