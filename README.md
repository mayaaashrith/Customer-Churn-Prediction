# 📊 Customer Churn Prediction

A Machine Learning project that predicts whether a telecom customer is likely to leave a service using customer demographics, subscription details, and billing information.

This project demonstrates an end-to-end Machine Learning workflow, from data exploration and preprocessing to model training, evaluation, and testing predictions on individual and multiple customers.

## 🎯 Project Objective

The objective is to analyze customer churn patterns and develop classification models that identify customers who are likely to discontinue their telecom services.

By understanding the factors associated with customer churn, businesses can gain insights into customer retention.

## 📂 Dataset

- **Dataset:** Telco Customer Churn
- **Total Records:** 7,043
- **Original Columns:** 21
- **Features Used:** 19
- **Target Variable:** Churn
- **Training Records:** 5,634
- **Testing Records:** 1,409

The dataset includes customer demographics, subscribed services, contract information, payment methods, and billing details.

## 🛠️ Technologies & Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## ⚙️ Project Workflow

1. Data Loading and Exploration
2. Data Cleaning and Preparation
3. Exploratory Data Analysis (EDA)
4. Feature and Target Separation
5. Train-Test Split
6. Handling Missing Values
7. Numerical Feature Scaling
8. Categorical Feature Encoding
9. Building Machine Learning Pipelines
10. Model Training
11. Model Evaluation and Comparison
12. Confusion Matrix Analysis
13. Feature Importance Analysis
14. Saving and Reloading Trained Models
15. Individual Customer Prediction
16. Multiple Customer Prediction

## 🤖 Machine Learning Models

Two classification algorithms were implemented:

### 1. Logistic Regression

- Used for predicting customer churn.
- Implemented with a Scikit-learn Pipeline.
- Includes numerical scaling and categorical encoding.

### 2. Decision Tree Classifier

- Used to identify patterns in customer data.
- Implemented with a maximum tree depth of 5.
- Includes feature importance analysis to understand influential features.

## 📈 Model Performance

Both models were evaluated on the held-out test dataset.

| Evaluation Metric | Logistic Regression | Decision Tree |
|---|---:|---:|
| Accuracy | 80.55% | 79.84% |
| Precision | 65.72% | 63.47% |
| Recall | 55.88% | 56.68% |
| F1-Score | 60.40% | 59.89% |
| ROC-AUC | 84.19% | 83.03% |

**Observation:**

- Logistic Regression achieved better overall accuracy and ROC-AUC.
- Decision Tree achieved slightly better recall.
- Both models provide useful baseline performance for customer churn classification.

## 🔍 Feature Importance

Decision Tree feature importance was used to identify influential features.

Some important features identified include:

- Contract type (Month-to-month)
- Internet service (Fiber optic)
- Customer tenure
- Total charges
- Monthly charges
- Payment method

## 🧪 Customer Prediction & Testing

The notebook includes a dedicated testing section that allows predictions on new customer information.

Features include:

- Creating editable customer details.
- Predicting whether an individual customer is likely to churn.
- Calculating estimated churn probability.
- Comparing predictions from Logistic Regression and Decision Tree.
- Performing batch predictions on multiple customers.
- Testing saved models after reloading them.
- Loading external customer data from a CSV file for batch prediction.

The preprocessing steps are included inside the trained pipelines, so raw customer data can be passed directly to the models.

## 💾 Model Saving

Both trained pipelines are saved using Joblib:

- `logistic_regression_churn.pkl`
- `decision_tree_churn.pkl`

The notebook also reloads the saved models and verifies that their predictions match the original trained models.

## 🚀 How to Run the Project

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the project directory

```bash
cd Customer-Churn-Prediction
```

### 3. Install the required libraries

```bash
pip install numpy pandas matplotlib seaborn scikit-learn joblib jupyter
```

### 4. Open Jupyter Notebook

```bash
jupyter notebook
```

### 5. Open the notebook

`Customer_Churn_Prediction_Notebook.ipynb`

### 6. Run all cells

Make sure `Churn.csv` is present in the same directory as the notebook.

The notebook will perform data analysis, train both models, evaluate their performance, save the trained pipelines, and demonstrate customer predictions.

## 📁 Project Structure

```text
Customer-Churn-Prediction/
│
├── Customer_Churn_Prediction_Notebook.ipynb
├── Churn.csv
└── README.md
```

The `models` directory is generated automatically when the notebook saves the trained models.

## 📚 Key Learning Outcomes

- Understanding an end-to-end Machine Learning workflow.
- Performing exploratory data analysis.
- Handling numerical and categorical features.
- Building preprocessing pipelines using Scikit-learn.
- Implementing classification algorithms.
- Evaluating models using multiple performance metrics.
- Understanding feature importance.
- Saving and reloading trained models.
- Making predictions on individual and multiple customer records.

## 👨‍💻 Author

**Aashrith Maya**

Machine Learning | Python | Data Science

---

⭐ If you find this project useful, feel free to explore the notebook!