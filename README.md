# Phishing Website Detection

Machine learning project that detects phishing websites using a Random Forest model (97.4% accuracy) with a Streamlit web app.

## Overview
Phishing websites trick users into sharing sensitive information. This project uses website features (URL, SSL, domain, traffic, etc.) to classify a website as **Phishing** or **Legitimate**.

## Dataset
- Source: UCI Machine Learning Repository, Phishing Websites dataset
- Records: 11,055
- Features: 30
- Target: `result` (1 = Legitimate, -1 = Phishing)

## Tech Stack
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- Streamlit
- Joblib

## Project Workflow
1. Data collection (UCI repository)
2. Data preprocessing (missing values, duplicates, class balance)
3. Feature analysis (correlation and Random Forest importance)
4. Train-test split (80/20)
5. Model training (Random Forest, 100 trees)
6. Model evaluation
7. Model saving with Joblib
8. Streamlit web app

## Results
- Accuracy: about 97.4%
- Precision / Recall / F1-score: 0.96 to 0.98
- Top features: `sslfinal_state`, `url_of_anchor`, `web_traffic`, `having_sub_domain`, `prefix_suffix`

