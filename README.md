# 💳 Credit Card Fraud Detection using Machine Learning

## 📌 Project Overview

Credit card fraud has become one of the biggest challenges in digital banking and online transactions. Fraudulent transactions result in significant financial losses for both customers and financial institutions.

This project develops a **Machine Learning-based Credit Card Fraud Detection System** that can accurately classify transactions as **Fraudulent** or **Legitimate**. The system uses data preprocessing, feature engineering, model training, and evaluation techniques to identify suspicious transactions with high accuracy.

---

## 🎯 Problem Statement

As the number of online transactions increases, detecting fraudulent credit card activities has become increasingly difficult due to the highly imbalanced nature of transaction data.

The objective of this project is to build an intelligent machine learning model capable of identifying fraudulent transactions while minimizing false alarms, thereby improving financial security and protecting customer data.

---

## 🎯 Objectives

- Detect fraudulent credit card transactions using Machine Learning.
- Analyze transaction data to identify fraud patterns.
- Handle class imbalance effectively.
- Train and compare multiple classification models.
- Evaluate model performance using standard evaluation metrics.
- Reduce false positives while maintaining high fraud detection accuracy.
- Improve the reliability of online payment systems.

---

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost

---

## 📂 Project Structure

```
Credit-Card-Fraud-Detection/
│
├── credit card code.ipynb
├── README.md
├── dataset.csv
└── requirements.txt
```

---

## 📊 Dataset

The project uses a credit card transaction dataset containing both genuine and fraudulent transactions.

Typical dataset features include:

- Transaction Amount
- Transaction Time
- PCA Transformed Features (V1–V28)
- Class Label
  - 0 → Legitimate Transaction
  - 1 → Fraudulent Transaction

---

## ⚙️ Workflow

1. Load the dataset
2. Data preprocessing
3. Handle missing values
4. Feature selection
5. Train-test split
6. Model training
7. Model evaluation
8. Fraud prediction
9. Performance comparison

---

## 🤖 Machine Learning Algorithms

### Logistic Regression

- Binary classification algorithm
- Simple and interpretable
- Fast training
- Good baseline model

### XGBoost

- Gradient Boosting algorithm
- Handles imbalanced datasets efficiently
- High prediction accuracy
- Better fraud detection performance

---

## 📈 Evaluation Metrics

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score
- Confusion Matrix
- ROC Curve
- Precision-Recall Curve

---

## 🚀 Features

- Data preprocessing
- Fraud detection prediction
- Model comparison
- Performance visualization
- High accuracy classification
- Easy to understand workflow

---

## ▶️ How to Run the Project

### Step 1

Clone the repository.

```bash
git clone https://github.com/Cibi-kumar777/Credit-Card-Fraud-Detection.git
```

### Step 2

Navigate to the project folder.

```bash
cd Credit-Card-Fraud-Detection
```

### Step 3

Install the required libraries.

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost
```

### Step 4

Launch Jupyter Notebook.

```bash
jupyter notebook
```

### Step 5

Open the notebook.

```
credit card code.ipynb
```

### Step 6

Run all cells sequentially.

---

## 📋 Expected Output

- Fraudulent transaction prediction
- Confusion Matrix
- ROC Curve
- Classification Report
- Model Accuracy Comparison

---

## 📊 Results

The project compares multiple machine learning models for fraud detection.

- Logistic Regression provides strong baseline performance.
- XGBoost achieves higher precision and recall, making it more effective in detecting fraudulent transactions.
- Visualization techniques validate the effectiveness of the trained models.

---

## 🔮 Future Enhancements

- Real-time fraud detection
- Deep Learning models
- AutoML implementation
- Model deployment using Flask or Streamlit
- Cloud deployment on AWS or Azure
- Explainable AI (XAI) integration
- Continuous model retraining

---

## 📚 Applications

- Banking Systems
- Credit Card Companies
- Online Payment Platforms
- Digital Wallets
- E-Commerce Websites
- Financial Institutions

---

## 👨‍💻 Author

**B. Cibi Kumar**

Aspiring AI Engineer

---

## 📄 License

This project is developed for educational and academic purposes.
