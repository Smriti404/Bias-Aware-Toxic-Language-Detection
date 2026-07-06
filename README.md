# 🛡️ Bias-Aware Toxic Language Detection

> **A Machine Learning project for detecting toxic online comments using Natural Language Processing (NLP) and TF-IDF features with comparative evaluation of multiple classification algorithms.**

![Python](https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-orange?style=for-the-badge&logo=scikitlearn)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

---

## 📌 Overview

Online communities generate millions of comments every day, making manual moderation difficult and time-consuming.

This project develops an **NLP-based Toxic Comment Classification System** that automatically detects toxic comments using Machine Learning. It performs comprehensive text preprocessing, converts text into **TF-IDF vectors**, trains multiple classification models, and compares their performance using standard evaluation metrics.

---

## 📂 Dataset

**Dataset:** Jigsaw Toxic Comment Classification Challenge

**Files Used**

- `train.csv`
- `test.csv`
- `test_labels.csv`

---

## 📊 Dataset Overview

<h2>Dataset Overview</h2>

<p align="center">
  <img src="screenshots/dataset_overview.png" width="900">
</p>
---

## 🧹 Text Preprocessing

The following preprocessing techniques were applied before training:

- Lowercasing
- URL Removal
- HTML Tag Removal
- Emoji Removal
- Punctuation Removal
- Extra Space Removal
- Stopword Removal
- Lemmatization

### Data Cleaning Example

<p align="center">
<img src="screenshots/data_cleaning.png" width="900">
</p>

---

## ⚙️ Feature Engineering

The cleaned comments were converted into numerical features using **TF-IDF Vectorization**.

### TF-IDF Parameters

```python
max_features = 30000
ngram_range = (1,2)
min_df = 3
```

---

## 📈 Comment Length Distribution

<p align="center">
<img src="screenshots/comment_length_distribution.png" width="700">
</p>

---

# 🤖 Machine Learning Models

The following models were trained and evaluated:

- Logistic Regression
- Multinomial Naive Bayes
- Random Forest
- XGBoost

---

# 📊 Performance Comparison

| Model | Accuracy | Precision | Recall | F1 Score |
|--------|----------|-----------|--------|----------|
| Logistic Regression | 95.75% | 92.69% | 60.48% | 73.19% |
| Naive Bayes | 94.75% | 94.24% | 48.18% | 63.77% |
| **Random Forest** ⭐ | **95.79%** | 88.40% | **64.50%** | **74.58%** |
| XGBoost | 95.53% | 91.63% | 58.71% | 71.57% |

Random Forest achieved the **highest F1 Score**, making it the best-performing model.

---

## 📊 Model Comparison

<p align="center">
<img src="screenshots/model_comparison.png" width="900">
</p>

---

## 🏆 Best Model

<p align="center">
<img src="screenshots/best_model.png" width="700">
</p>

---

## 📉 ROC Curve

<p align="center">
<img src="screenshots/roc_curve.png" width="700">
</p>

---

## 💬 Sample Predictions

| Input Comment | Prediction |
|--------------|------------|
| You are an idiot | 🔴 Toxic |
| I hate you | 🔴 Toxic |
| Have a wonderful day | 🟢 Non Toxic |
| Thanks for helping me | 🟢 Non Toxic |

<p align="center">
<img src="screenshots/sample_predictions.png" width="700">
</p>

---

# 📁 Project Structure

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
├── screenshots/
│   ├── dataset_overview.png
│   ├── data_cleaning.png
│   ├── comment_length_distribution.png
│   ├── model_comparison.png
│   ├── best_model.png
│   ├── roc_curve.png
│   └── sample_predictions.png
│
├── src/
│   ├── random_forest_model.pkl
│   └── tfidf_vectorizer.pkl
│
├── LICENSE
├── README.md
├── requirements.txt
└── .gitignore
```

---

# 🚀 Installation

Clone the repository

```bash
git clone https://github.com/<YOUR_USERNAME>/Bias-Aware-Toxic-Language-Detection.git
```

Move into the project directory

```bash
cd Bias-Aware-Toxic-Language-Detection
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

# ▶️ Run the Project

Launch Jupyter Notebook

```bash
jupyter lab
```

or

```bash
jupyter notebook
```

Open

```
Bias_Aware_Toxicity_Detection.ipynb
```

Run all cells sequentially.

---

# 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- NLTK
- Matplotlib
- Seaborn
- XGBoost
- Joblib

---

# 🔮 Future Improvements

- Fine-tune **BERT**
- Implement **RoBERTa**
- Experiment with **DistilBERT**
- Deep Learning using **LSTM**
- Explainable AI using **SHAP/LIME**
- Deploy as a **Streamlit Web Application**

---

# 📜 License

This project is licensed under the **MIT License**.

---

# 👩‍💻 Author
Smriti
s26riti@gmail.com
GitHub: **https://github.com/Smriti404**
