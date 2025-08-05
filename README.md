# Diebetes-Model-for-API
This Diabetes Prediction Model uses SVM (Support Vector Machine) to classify whether a person is diabetic based on input features. Built with NumPy, Pandas, and Scikit-learn, it is trained and serialized using pickle for deployment via an API.

# 🩺 Diabetes Prediction Model (API Ready - Google Colab)

This project builds a machine learning model to predict whether a person has diabetes based on medical features. It uses the Support Vector Machine (SVM) algorithm, trained in **Google Colab**, and is saved using `pickle` for integration with APIs.

## 📌 Project Overview

- **Algorithm**: Support Vector Machine (SVM)
- **Environment**: Google Colab (Jupyter Notebook)
- **Libraries**: NumPy, Pandas, Scikit-learn, Pickle
- **Purpose**: Train and save a model that can be used in a backend API (e.g., Flask or FastAPI)

## 📁 Files

- `diabetes_model.ipynb`: Colab notebook with data loading, training, and model serialization.
- `diabetes_model.pkl`: Saved model using `pickle`, ready for deployment.

## ✅ Steps to Use

1. **Open the Notebook in Google Colab**
   - Run all cells to preprocess data, train the model, and save it.

2. **Install required libraries** (if not already available):
   ```python
   !pip install pandas numpy scikit-learn
Model Training Code Snippet:

python
Copy
Edit
import numpy as np
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn import svm
from sklearn.metrics import accuracy_score
import pickle

# Load data, preprocess, train model
# Save model
filename = 'diabetes_model.pkl'
pickle.dump(classifier, open(filename, 'wb'))
Download the model:

python
Copy
Edit
from google.colab import files
files.download('diabetes_model.pkl')
🧪 Features Used
Pregnancies

Glucose

Blood Pressure

Skin Thickness

Insulin

BMI

Diabetes Pedigree Function

Age

📊 Evaluation
Accuracy Score is used to evaluate model performance.

The SVM classifier performs well on test data.

🚀 Deploying with API
You can use the .pkl file in an API built with Flask, FastAPI, or any other backend framework:

python
Copy
Edit
import pickle
model = pickle.load(open('diabetes_model.pkl', 'rb'))
prediction = model.predict(["Enter the input data"])
📬 Contact
For any queries or collaboration, feel free to connect.
Edit

Let me know if you also want the README to include links to your Colab notebook, GitHub repo, or API de
