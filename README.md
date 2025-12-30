# Credit_Card_Fraud_Detection

📌 **Credit Card Fraud Detection using Machine Learning**

🔍 **Project Overview**

This project focuses on detecting fraudulent credit card transactions using machine learning techniques. The system analyzes transaction patterns to distinguish between legitimate and fraudulent activities while addressing real-world challenges such as data imbalance, concept drift, and user privacy.

🎯 **Problem Statement**

With the rapid growth of online transactions, credit card fraud has become a major concern. Traditional systems struggle with:

Highly imbalanced datasets

Large-scale transaction data

Evolving fraud patterns (concept drift)

Real-time detection requirements

Data privacy and misclassification issues

This project aims to build a fast, reliable, and user-friendly fraud detection system that overcomes these challenges.

💡 **Proposed Solution**

The proposed system uses machine learning models (Logistic Regression) combined with data balancing techniques to accurately identify fraudulent transactions. It focuses on:

Handling imbalanced datasets

Adapting to changing fraud patterns

Real-time fraud detection

Maintaining user data privacy

🛠️ **Technologies Used**

Programming Language: Python 3.10

Libraries & Frameworks:

NumPy

Pandas

Matplotlib

Scikit-learn

imbalanced-learn

Streamlit

Tools & IDEs:

PyCharm

Jupyter Notebook

Google Colab

Anaconda Navigator

📊 **Dataset Description**

Each transaction record contains:

Amount – Transaction amount

Time – Date and time of transaction

Class/Label –

0 → Legitimate transaction

1 → Fraudulent transaction

The dataset is highly imbalanced and requires undersampling techniques for effective model training.

⚙️ **System Architecture**

Data Collection

Data Preprocessing & Cleaning

Handling Class Imbalance

Model Training (Logistic Regression)

Model Evaluation

Real-time Prediction using Streamlit UI

✨ **Key Features**

Efficient handling of large datasets

Class imbalance mitigation

Real-time fraud detection

Reduced misclassification

Concept drift handling

User privacy preservation

Simple and user-friendly interface

Adaptability to new fraud tactics

🚀 **Implementation Details**

Data preprocessing and exploratory analysis using Pandas

Undersampling of legitimate transactions

Train-test split with stratification

Logistic Regression model training

Accuracy evaluation on training and test datasets

Streamlit-based web interface for real-time predictions

🧪 **Testing & Results**

Successfully tested with known transaction inputs

Model accurately classifies transactions as Legitimate or Fraudulent

Streamlit UI displays prediction results instantly

📈 **Results**

Achieved reliable accuracy on both training and test data

Effective handling of imbalanced datasets

Responsive and interactive user interface

🔮 **Future Enhancements**

Use larger and more diverse datasets

Implement advanced models like Random Forest or Deep Learning

Improve accuracy and reduce false positives

Develop a mobile-friendly and cross-platform application

📚 **References**

Kaggle Credit Card Fraud Dataset

IEEE research papers on fraud detection

RBI and FTC fraud reports
