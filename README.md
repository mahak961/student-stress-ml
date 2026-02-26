# Student Depression Prediction

This project builds a binary classification model to predict whether a student is likely to experience depression based on academic, lifestyle, and personal factors.

Two machine learning models are trained and compared:
- Logistic Regression
- Random Forest

---

## Dataset

The dataset contains survey-based features related to student lifestyle, academic pressure, and mental health indicators.

Target Variable:
- depression (0 = No, 1 = Yes)

---

## Methodology

1. Data Cleaning
2. Exploratory Data Analysis
3. Feature Encoding
4. Train-Test Split (80-20)
5. Feature Scaling (for Logistic Regression)
6. Model Training
7. Performance Evaluation

---

## Model Performance

The models were evaluated using accuracy and F1 score on the test dataset (80-20 split).

- Logistic Regression Accuracy: 0.84  
- Random Forest Accuracy: 0.84  
- Logistic Regression F1 Score: 0.87  
- Random Forest F1 Score: 0.87  

Both models achieved similar performance. The comparable results suggest that the dataset may not contain highly complex nonlinear relationships, allowing the linear model to perform competitively with the ensemble method.

## Model Comparison

Both Logistic Regression and Random Forest achieved similar performance on the test dataset.

This suggests that the dataset may not contain highly complex nonlinear patterns, allowing the linear model to perform comparably to the ensemble method.

---

## Limitations

- Dataset is survey-based and may contain reporting bias.
- The model is not intended for medical diagnosis.
- Performance may vary on external datasets.

---

## How to Run

Install dependencies:

pip install -r requirements.txt

Run the project:

python project.py
