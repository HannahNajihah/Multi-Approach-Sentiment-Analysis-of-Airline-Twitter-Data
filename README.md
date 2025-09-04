# Multi-Approach Sentiment Analysis of Airline Twitter Data

This project performs sentiment analysis on the **Twitter US Airline Sentiment Dataset**, applying **lexicon-based**, **machine learning-based**, and **deep learning-based** methods. It demonstrates the progression from classical NLP approaches (VADER, TextBlob) to supervised learning models (Logistic Regression, Naive Bayes, Random Forest) and finally to advanced deep learning and transformer-based models (RNN, LSTM, GRU, BERT, RoBERTa, DistilBERT).

---

## 📌 Project Overview
The dataset consists of tweets directed at six major US airlines, labelled as **positive**, **neutral**, or **negative**, with additional annotations for reasons behind negative feedback. The project includes:
- **Exploratory Data Analysis (EDA):** Visualisations of sentiment distribution, airline-wise sentiment proportions, and most frequent words.
- **Text Preprocessing:** Cleaning, tokenisation, stopword removal, and vectorisation (BoW, TF-IDF).
- **Lexicon-Based Methods:** Sentiment prediction using VADER and TextBlob.
- **Machine Learning Models:** Logistic Regression, Naive Bayes, and Random Forest classifiers.
- **Deep Learning Models:** RNN, LSTM, GRU using TensorFlow/Keras.
- **Transformer Models:** Fine-tuning pre-trained models (BERT, RoBERTa, DistilBERT).

---

## Dataset
- Source: Kaggle – Twitter US Airline Sentiment

---

## Results
- Lexicon-based approaches (VADER, TextBlob) provide quick baselines but struggle with sarcasm and context.
- Machine Learning models improve accuracy with engineered features.
- Deep Learning and Transformer models achieve the highest performance, capturing semantic context more effectively.

---

## Run Notebook in Google Colab
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1FD_sXhZkGDujXPQ3qxzc48dXDxjz_N_2#scrollTo=_oqNRy8V0bjO)
