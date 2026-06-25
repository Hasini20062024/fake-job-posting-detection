# fake-job-posting-detection
Machine Learning project to detect fraudulent job postings using TF-IDF and Random Forest.
# Fake Job Posting Detection using Machine Learning

## Project Overview

This project detects fraudulent job postings using Machine Learning and Natural Language Processing (NLP). It analyzes textual information such as company profile, job description, requirements, and benefits to classify a job posting as **Legitimate** or **Fraudulent**.

---

## Dataset

- **Dataset:** Fake Job Postings Dataset
- **Source:** Kaggle
- **Total Records:** 17,880
- **Target Variable:** `fraudulent`
  - `0` → Legitimate Job Posting
  - `1` → Fraudulent Job Posting

---

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- TF-IDF Vectorizer
- Random Forest Classifier
- Logistic Regression
- Multinomial Naive Bayes
- Matplotlib
- Joblib

---

## Project Workflow

1. Load the dataset in Google Colab.
2. Perform Exploratory Data Analysis (EDA).
3. Handle missing values.
4. Combine text features (Company Profile, Description, Requirements, Benefits).
5. Clean the text data.
6. Convert text into numerical features using TF-IDF.
7. Split the dataset into training and testing sets.
8. Train multiple machine learning models.
9. Compare model performance.
10. Select the best-performing model.
11. Build a prediction system.

---

## Models Used

- Logistic Regression
- Multinomial Naive Bayes
- Random Forest Classifier

---

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

---

## Best Model

Random Forest Classifier achieved the best performance and was selected as the final model.

---

## Prediction System

The prediction system accepts:

- Company Profile
- Job Description
- Job Requirements
- Benefits

and predicts whether the job posting is:

- ✅ Legitimate Job Posting
- ❌ Fraudulent Job Posting

---

## How to Run

1. Open the notebook in **Google Colab**.
2. Upload the dataset (`fake_job_postings.csv`).
3. Run all cells from top to bottom.
4. Enter job details in the prediction section to classify a new job posting.

---

## Future Improvements

- Hyperparameter tuning
- Deep learning models (BERT/LSTM)
- Streamlit web application
- Better handling of imbalanced data

---

## Author

**Hasini Macha**

GitHub: **https://github.com/Hasini20062024**
