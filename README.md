# Sentiment Analysis Model using Twitter Data  
## Hate Speech Detection App

## Overview
This project is a machine learning-based web application that detects hate speech in tweets. With the increasing use of social media, identifying harmful content such as racist or sexist language is important. This app helps classify tweets into categories using Natural Language Processing (NLP) and Machine Learning.

## Features
- Classifies tweets as **Normal** or **Hate Speech**
- Shows prediction probability
- Simple and interactive user interface using Streamlit
- Real-time text analysis

## Dataset
The dataset contains approximately 32,000 tweets labeled as:
- **0 → Normal Tweet**
- **1 → Racist / Sexist Tweet**

## How It Works
The model follows these steps:

1. **Text Preprocessing**
   - Lowercasing
   - Removing URLs, mentions, hashtags, and special characters

2. **Stemming**
   - Reducing words to their root form (e.g., "running" → "run")

3. **Feature Extraction**
   - Bag of Words (BoW) vectorization

4. **Model Training**
   - Logistic Regression classifier is used for prediction

## Technologies Used
- Python
- Streamlit
- Scikit-learn
- NLTK
- Pandas
- NumPy
- Pickle


git clone https://github.com/your-username/SENTIMENT-ANALYSIS-MODEL.git
