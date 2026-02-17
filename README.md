# Logistic_regression_diabese
Machine learning project using Logistic Regression to predict diabetes based on medical data, including data preprocessing, model training, and performance evaluation in Python.

# Diabetes Prediction using Logistic Regression

## Project Overview

This project builds a machine learning classification model to predict whether a patient has diabetes based on medical and demographic data.

Predictive models like this can help support early detection and assist healthcare professionals in identifying high-risk patients.

The project demonstrates the complete machine learning workflow, from data preprocessing to model evaluation.

---

## Objectives

The main objectives of this project were:

* To analyze a real-world medical dataset
* To build a classification model using Logistic Regression
* To evaluate the performance of the model
* To demonstrate practical machine learning skills using Python

---

## Dataset

The dataset used is the **Pima Indians Diabetes Dataset**, which contains medical predictor variables, including:

* Glucose level
* Blood pressure
* BMI (Body Mass Index)
* Insulin level
* Age
* Skin thickness
* Diabetes pedigree function

The target variable:

* Outcome (0 = No diabetes, 1 = Diabetes)

---

## Tools and Technologies

* Python
* Pandas
* NumPy
* Scikit-learn
* Google Colab

---

## Methodology

### 1. Data Loading and Exploration

* Loaded the dataset using Pandas
* Explored data structure and summary statistics
* Defined features (X) and target variable (y)

---

### 2. Data Preprocessing

* Applied MinMaxScaler to normalize the features
* Split the dataset into training and testing sets

---

### 3. Model Building

* Implemented Logistic Regression using Scikit-learn
* Trained the model on the training dataset

---

### 4. Model Evaluation

Evaluated the model using:

* Accuracy score
* Confusion matrix
* Classification report

These metrics helped assess model performance.

---

## Results

The model successfully classified patients based on their medical data.

The evaluation metrics showed the model's ability to:

* Predict diabetes cases
* Distinguish between diabetic and non-diabetic patients

This demonstrates how machine learning can be applied to healthcare prediction problems.

---

## Skills Demonstrated

* Machine learning
* Logistic Regression
* Data preprocessing
* Feature scaling
* Model evaluation
* Python programming
* Data analysis

---

## Project Structure

```
Diabetes-Prediction-Logistic-Regression/

│
├── LogisticRegression.ipynb
├── README.md
└── dataset.csv
```

---

## How to Run the Project

1. Open the notebook in Google Colab or Jupyter Notebook

2. Install required libraries if needed:

```
pip install pandas nu
```
