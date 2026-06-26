# 🎬 Movie Rating Prediction using NLP and Deep Learning

## 📌 Overview

This project focuses on predicting movie ratings from textual movie descriptions using Natural Language Processing (NLP), Machine Learning, and Deep Learning techniques. The system analyzes movie plot summaries, extracts meaningful textual features, and classifies movies into rating categories based on their content.

The project compares traditional machine learning approaches with advanced transformer-based architectures to identify the most effective model for movie rating prediction.

---

## 🎯 Objectives

* Perform text preprocessing and feature engineering on movie descriptions.
* Apply NLP techniques to extract meaningful information from text.
* Train and evaluate multiple Machine Learning and Deep Learning models.
* Compare model performance using standard evaluation metrics.
* Identify the best-performing architecture for movie rating prediction.

---

## 🛠️ Technologies Used

### Programming Language

* Python

### Libraries & Frameworks

* Pandas
* NumPy
* NLTK
* Scikit-learn
* TensorFlow
* Keras
* Transformers (Hugging Face)
* Matplotlib
* Seaborn
* Gensim

### Development Environment

* Google Colab

---

## 📂 Dataset

The project uses the **Top 1000 IMDb Movies Dataset**, containing:

* Movie Name
* Release Year
* Movie Rating
* Genre Information
* Description (Plot Summary)
* Votes
* Gross Revenue

The movie description serves as the primary feature for rating prediction.

---

## ⚙️ Methodology

### 1. Data Preprocessing

* Text Cleaning
* Lowercasing
* Removal of Special Characters
* Tokenization
* Stop Word Removal
* Stemming
* Lemmatization

### 2. Feature Engineering

* TF-IDF Vectorization
* Word2Vec Embeddings
* N-Gram Analysis

### 3. Exploratory Data Analysis

* Word Clouds
* Bigram Analysis
* Frequency Distribution
* Class Distribution Analysis

### 4. Model Development

#### Traditional Machine Learning Models

* Logistic Regression
* Random Forest Classifier

#### Deep Learning Models

* Multi-Layer Perceptron (MLP)
* CNN (Convolutional Neural Network)
* LSTM (Long Short-Term Memory)
* BiLSTM (Bidirectional LSTM)

#### Transformer Models

* BERT
* DistilBERT

---

## 📊 Evaluation Metrics

The models were evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* Classification Report
* Confusion Matrix

---

## 🏆 Results

| Model               | Performance                      |
| ------------------- | -------------------------------- |
| Logistic Regression | Baseline Performance             |
| Random Forest       | Improved Classification          |
| MLP                 | High Accuracy                    |
| CNN                 | Strong Text Classification       |
| LSTM                | Effective Sequential Learning    |
| BiLSTM              | Enhanced Context Understanding   |
| BERT                | Excellent Semantic Understanding |
| DistilBERT          | Best Overall Performance         |

### Key Finding

DistilBERT achieved the highest prediction accuracy and outperformed traditional Machine Learning models as well as other Deep Learning architectures due to its efficient transformer-based language understanding capabilities.

---

## 📈 Project Workflow

1. Load IMDb Movie Dataset
2. Clean and preprocess movie descriptions
3. Perform exploratory data analysis
4. Extract textual features using TF-IDF and Word2Vec
5. Train Machine Learning models
6. Train Deep Learning models
7. Fine-tune Transformer models
8. Evaluate and compare model performance
9. Identify the best-performing model

---

## 🚀 Future Enhancements

* Multi-class rating prediction
* Genre-aware recommendation system
* Sentiment analysis integration
* Deployment using Flask or Streamlit
* Real-time movie rating prediction web application

---

## 👩‍💻 Author

**Suddala Shryitha**

Computer Science Engineering Student
SR University, Warangal

---

## ⭐ Conclusion

This project successfully demonstrates the application of NLP, Deep Learning, and Transformer-based architectures for movie rating prediction. Through comprehensive experimentation and model comparison, DistilBERT emerged as the most effective model, highlighting the power of modern transformer models in understanding textual semantics and improving classification accuracy.
