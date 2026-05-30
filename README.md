# DevelopersHub-ML-Internship-Phase-1

**Internship:** AI/ML Engineering Internship
**Organization:** DevelopersHub Corporation
**Intern:** Aiman Khan
**Due Date:** 5th June, 2026

---

## Overview

This repository contains all 6 tasks completed as part of the AI/ML Engineering Internship at DevelopersHub Corporation. The tasks cover core AI/ML concepts including data exploration, regression, classification, and chatbot development.

---

## Tasks Summary

---

### Task 1 – Exploring and Visualizing the Iris Dataset

**Objective:** Load, inspect, and visualize the Iris dataset to understand data trends and distributions.

**Dataset:** Iris Dataset (loaded via seaborn)

**Models/Methods:** Descriptive Statistics, Data Visualization

**Key Results:**
- Explored dataset shape, columns, and summary statistics
- Created scatter plots, histograms, box plots, and correlation heatmap
- Identified clear separation between species using sepal and petal features
- Pairplot showed strong clustering patterns among the 3 species

**Libraries Used:** pandas, seaborn, matplotlib

---

### Task 2 – Stock Price Prediction (Short-Term)

**Objective:** Predict the next day's closing price of Apple stock using historical data.

**Dataset:** Apple (AAPL) stock data fetched via yfinance (2023–2024)

**Models Applied:** Linear Regression

**Key Results:**
- Used Open, High, Low, and Volume as input features
- Predicted next day's closing price with low MAE and RMSE
- Plotted Actual vs Predicted closing prices for visual comparison

**Libraries Used:** yfinance, pandas, numpy, scikit-learn, matplotlib

---

### Task 3 – Heart Disease Prediction

**Objective:** Predict whether a person is at risk of heart disease based on health data.

**Dataset:** Heart Disease UCI Dataset (Kaggle)

**Models Applied:** Logistic Regression

**Key Results:**
- Cleaned dataset and handled missing values
- Performed EDA with count plots and correlation heatmap
- Achieved strong accuracy with Logistic Regression
- Evaluated using Confusion Matrix and ROC-AUC Curve
- Identified most important features affecting heart disease prediction

**Libraries Used:** pandas, seaborn, matplotlib, scikit-learn

---

### Task 4 – General Health Query Chatbot

**Objective:** Build a chatbot that answers general health-related questions using an LLM.

**Tools Used:** OpenAI GPT-3.5 / Mistral-7B-Instruct (HuggingFace)

**Key Results:**
- Built a conversational chatbot using prompt engineering
- System prompt designed to give friendly and clear medical responses
- Added safety filters to block harmful or dangerous queries
- Tested with example queries like "What causes a sore throat?"
- Two options provided: OpenAI API and free HuggingFace API

**Libraries Used:** openai / requests

---

### Task 5 – Mental Health Support Chatbot (Fine-Tuned)

**Objective:** Build a chatbot that provides empathetic responses for stress and anxiety support.

**Dataset:** EmpatheticDialogues (Facebook AI) via HuggingFace Datasets

**Model Base:** DistilGPT2

**Key Results:**
- Fine-tuned DistilGPT2 using HuggingFace Trainer API
- Trained on real human empathetic dialogues
- Model responds with gentle and emotionally supportive tone
- Built CLI-based interface for testing
- Training performed on Google Colab using free GPU

**Libraries Used:** transformers, datasets, torch, accelerate

---

### Task 6 – House Price Prediction

**Objective:** Predict house prices using property features like size, bedrooms, and location.

**Dataset:** House Price Prediction Dataset (Kaggle)

**Models Applied:** Linear Regression, Gradient Boosting Regressor

**Key Results:**
- Preprocessed features including total_rooms, bedrooms, households, median_income
- Applied StandardScaler for feature scaling
- Gradient Boosting outperformed Linear Regression
- Evaluated both models using MAE and RMSE
- Plotted Actual vs Predicted prices and Feature Importance chart

**Libraries Used:** pandas, numpy, seaborn, matplotlib, scikit-learn

---

## Repository Structure

```
DevelopersHub-ML-Internship-Phase-1/
├── Task1-Iris-EDA/
│   └── task1.ipynb
├── Task2-Stock-Price/
│   └── task2.ipynb
├── Task3-Heart-Disease/
│   ├── task3.ipynb
│   └── heart.csv
├── Task4-Health-Chatbot/
│   └── task4.ipynb
├── Task5-Mental-Health-Bot/
│   └── task5.ipynb
├── Task6-House-Price/
│   ├── task6.ipynb
│   └── house.csv
└── README.md
```

---

## Installation

Run this command to install all required libraries:

```bash
pip install pandas seaborn matplotlib scikit-learn numpy yfinance openai transformers datasets torch accelerate requests
```

---

## Notes

- Task 5 should be run on **Google Colab** for free GPU access
- Task 3 and Task 6 require downloading datasets from Kaggle
- Task 4 requires an OpenAI API key or a free HuggingFace token

---

## Author

**Aiman Khan**
AI/ML Engineering Intern – DevelopersHub Corporation