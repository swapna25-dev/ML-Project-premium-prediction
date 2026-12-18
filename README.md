# ml-project-premium-prediction

## Health Insurance Premium Prediction | Machine Learning Project

This project focuses on predicting annual health insurance premiums using machine learning techniques. It is developed as part of the Codebasics Machine Learning learning journey.

The model uses customer attributes such as age, gender, region, marital status, number of dependents, BMI category, smoking status, employment status, income level, medical history, and insurance plan to estimate the annual health insurance premium.

The project covers the complete machine learning workflow, from data exploration and preprocessing to model development, retraining, and deployment through an interactive Streamlit application.

## Project Structure

```text
ml-project-premium-prediction/
│
├── notebooks/
│   ├── ml_premium_prediction.ipynb
│   └── premiums.xlsx
│
├── model_retraining/
│   ├── Model development and retraining notebooks
│   ├── Processed datasets
│   └── Trained model artifacts
│
├── app/
│   ├── main.py
│   ├── prediction_helper.py
│   └── artifacts/
│       ├── model_rest.joblib
│       ├── model_young.joblib
│       ├── scaler_rest.joblib
│       └── scaler_young.joblib
│
├── requirements.txt
├── .gitignore
└── README.md
```

## Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- XGBoost
- Joblib
- Streamlit
- Jupyter Notebook

## Machine Learning Workflow

1. Data loading and understanding
2. Exploratory Data Analysis (EDA)
3. Data cleaning and preprocessing
4. Feature engineering
5. Model training and evaluation
6. Model retraining for different customer segments
7. Model and scaler serialization using Joblib
8. Integration of trained models into the Streamlit application

## Streamlit Application

An interactive web application is developed using Streamlit. Users can enter customer details and receive an estimated annual health insurance premium.

## Installation and Setup

**1. Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**2. Navigate to the project directory**

```bash
cd ml-project-premium-prediction
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Run the Streamlit application**

```bash
cd app
streamlit run main.py
```

## Project Objective

To develop a machine learning-based solution that estimates annual health insurance premiums using customer-related information.

## Acknowledgements

This project is part of the Codebasics Machine Learning learning journey. Credit goes to Codebasics and the course instructor for the learning resources and guidance.

## Author

Swapna Adavi