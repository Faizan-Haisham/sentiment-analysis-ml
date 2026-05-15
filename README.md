# Sentiment Analysis using Machine Learning

## Project Overview

This project implements an end-to-end Sentiment Analysis system using Natural Language Processing (NLP) and Classical Machine Learning techniques. The objective of the project is to classify movie reviews as either positive or negative based on textual content.

The project covers the complete Machine Learning workflow including:
- Data preprocessing
- Exploratory Data Analysis (EDA)
- Feature Engineering using TF-IDF
- Model Training
- Model Evaluation
- Hyperparameter Tuning
- Model Comparison

---

## Dataset

Dataset Used:
- IMDb Movie Reviews Dataset

The dataset contains:
- Review text
- Sentiment label (Positive / Negative)

---

## Technologies & Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- NLTK
- Pickle

---

## Project Workflow

### 1. Data Preprocessing
The following preprocessing steps were applied:
- Lowercasing
- Punctuation handling
- Stopword removal
- Tokenization
- Text cleaning using Regex

---

### 2. Feature Engineering
TF-IDF Vectorization was used to convert textual reviews into numerical feature vectors.

---

### 3. Machine Learning Models Used
The following models were trained and evaluated:
- Logistic Regression
- Multinomial Naive Bayes
- Support Vector Machine (SVM)
- Random Forest Classifier

---

### 4. Evaluation Metrics
Models were evaluated using:
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

---

### 5. Hyperparameter Tuning
GridSearchCV was used for hyperparameter optimization of top-performing models.

---

## Results

Among all models, Support Vector Machine (SVM) and Logistic Regression achieved the best performance due to their effectiveness on sparse high-dimensional TF-IDF vectors.

---

## Project Structure

```text
Sentiment-Analysis-ML/
│
├── data/
├── notebooks/
├── src/
├── models/
├── visuals/
│
├── main.ipynb
├── requirements.txt
└── README.md
```

---

## Future Improvements

Possible future enhancements include:
- Deep Learning models (LSTM/BiLSTM)
- Transformer-based models (BERT)
- Streamlit Web App Deployment
- Advanced NLP preprocessing
- Word Embeddings

---

## Author

M.Haisham Faizan
```