##  Project Overview

The **Online Shoppers' Purchasing Intention Prediction** project is a Machine Learning-based system that predicts whether an online shopper is likely to make a purchase based on their browsing behaviour and website activity.

The system analyses customer behaviour and applies different Machine Learning algorithms to predict purchasing intentions. It also provides an interactive dashboard for making predictions.

##  Objectives

- Predict whether an online visitor will make a purchase.
- Analyse online customer browsing behaviour.
- Identify important factors influencing purchasing decisions.
- Compare different Machine Learning algorithms.
- Build an interactive purchase prediction dashboard.

##  Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- IPyWidgets
- Joblib

##  Dataset Information

**Dataset:** UCI Online Shoppers Purchasing Intention Dataset

**Dataset Link:** https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset

- Total Records: 12,330
- Total Features: 17 input features
- Target Variable: Revenue

### Target Variable

| Value | Meaning |
|---|---|
| 0 | No Purchase |
| 1 | Purchase |

##  Project Workflow

1. Import Required Libraries
2. Dataset Collection and Uploading
3. Dataset Exploration
4. Data Cleaning and Preprocessing
5. Exploratory Data Analysis (EDA)
6. Feature Selection and Data Splitting
7. Machine Learning Model Training
8. Model Prediction and Evaluation
9. Feature Importance Analysis
10. Real-Time Purchase Prediction
11. Interactive Prediction Dashboard
12. Model Saving and Exporting
13. Saved Model Testing
14. Final Results and Analysis

##  Machine Learning Algorithms

Four Machine Learning algorithms are implemented:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier
4. K-Nearest Neighbors (KNN)

##  Model Evaluation

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

A model comparison graph is also generated to analyse their performance.

##  Feature Importance Analysis

Random Forest feature importance is used to identify the most influential customer behaviour features affecting purchasing decisions.

##  Interactive Dashboard

The project includes an interactive dashboard that allows users to:

- Enter customer browsing details.
- Select visitor type and month.
- Provide website activity information.
- Predict purchasing intention.
- View Purchase or No Purchase results.

##  Project Files

| File Name | Description |
|---|---|
| Online_Shoppers_Purchase_Prediction.ipynb | Complete Google Colab project |
| README.md | Project documentation |
| online_shoppers_model.pkl | Trained Random Forest model |
| online_shoppers_scaler.pkl | Feature scaler |
| online_shoppers_encoders.pkl | Categorical encoders |
| online_shoppers_features.pkl | Feature names |

##  How to Run the Project

1. Download or clone this repository.
2. Open the `.ipynb` notebook using Google Colab.
3. Upload the Online Shoppers dataset.
4. Run all notebook cells in sequence.
5. Train and evaluate the Machine Learning models.
6. Use the interactive dashboard to predict customer purchasing intention.

##  Future Enhancements

- Develop a web-based dashboard using Streamlit.
- Improve prediction performance through hyperparameter tuning.
- Add more customer behaviour analytics.
- Deploy the prediction system online.
- Provide detailed customer purchase insights.

##  Conclusion

This project demonstrates how Machine Learning can be used to analyse online shopping behaviour and predict customer purchasing intentions. By comparing multiple classification algorithms and developing an interactive prediction dashboard, the system provides useful insights into customer behaviour and can help e-commerce businesses improve their marketing strategies.
