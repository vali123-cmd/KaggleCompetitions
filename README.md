
# 📊 Kaggle Machine Learning Portfolio

Welcome to my Machine Learning portfolio! This repository contains my Jupyter Notebooks and code for various Kaggle competitions. 

As a passionate Machine Learning beginner, the primary focus of these projects is to build a strong foundation in data science. Rather than chasing the highest leaderboard scores through complex ensembles, I prioritize writing clean, modular, and scalable code. You will find a strong emphasis on **Exploratory Data Analysis (EDA)**, **Feature Engineering**, and building robust **Scikit-Learn Pipelines**.

---

## 🚀 Projects Overview

Here is a summary of the competitions I have tackled so far:

### 1. [Spaceship Titanic (Binary Classification)](./Spaceship-Titanic)
*   **Objective:** Predict which passengers were transported to an alternate dimension during a space anomaly.
*   **Tech Stack:** Python, Pandas, Scikit-Learn, XGBoost.
*   **Key Highlights:** 
    *   Engineered new features based on passenger spending habits.
    *   Built a comprehensive `ColumnTransformer` and master `Pipeline` to handle median imputation, standard scaling, and One-Hot/Ordinal encoding dynamically, ensuring zero data leakage.

### 2. [House Prices: Advanced Regression Techniques](./House-Prices)
*   **Objective:** Predict the final sale price of residential homes in Ames, Iowa.
*   **Tech Stack:** Python, Seaborn, Scikit-Learn, KMeans, XGBoost.
*   **Key Highlights:** 
    *   Performed manual outlier removal based on domain knowledge.
    *   Developed a **Custom Scikit-Learn Transformer** (`ClusterAdder`) that applies KMeans clustering to numerical features and injects the cluster labels back into the pipeline as a new predictive feature.

### 3. [Heart Disease Prediction (Playground Series)](./Heart-Disease)
*   **Objective:** Predict the probability of a patient having heart disease based on clinical metrics.
*   **Tech Stack:** Python, Pandas, Matplotlib, Random Forest Classifier.
*   **Key Highlights:** 
    *   Handled categorical target encoding to enable probability predictions.
    *   Performed feature selection based on correlation matrices.
    *   Evaluated the model using the **ROC-AUC Score**, standard practice for probabilistic binary classification.

---

## 🧠 Key Skills Demonstrated

Through these projects, I have actively applied and practiced the following concepts:

*   **End-to-End ML Pipelines:** Using `sklearn.pipeline.Pipeline` to automate preprocessing and model training.
*   **Custom Transformers:** Extending `BaseEstimator` and `TransformerMixin` to integrate custom logic directly into scikit-learn workflows.
*   **Data Visualization:** Utilizing `matplotlib` and `seaborn` to understand feature distributions and correlations.
*   **Model Evaluation:** Selecting the right metrics for the right problem (Accuracy, RMSE, ROC-AUC, Confusion Matrices).
*   **Algorithms:** Random Forest, XGBoost, KMeans Clustering.

---

## 🛠️ How to Use

To run any of these notebooks locally on your machine:

1. Clone this repository:
   ```bash
   git clone [https://github.com/your-username/kaggle-portfolio.git](https://github.com/your-username/kaggle-portfolio.git)