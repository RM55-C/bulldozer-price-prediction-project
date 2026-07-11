# 🚜 Bulldozer Price Prediction using Machine Learning

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-orange)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green)
![NumPy](https://img.shields.io/badge/NumPy-Scientific%20Computing-blue)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-red)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)

---

# 📌 Project Overview

Accurately estimating the resale value of heavy construction equipment is an important task for equipment dealers, buyers, and auction companies.

This project develops a **Machine Learning Regression Model** that predicts the future sale price of bulldozers using historical auction data and equipment characteristics.

The project demonstrates an end-to-end machine learning workflow, from data preprocessing and exploratory analysis to feature engineering, model training, hyperparameter tuning, and evaluation.

---

# 🎯 Problem Statement

Predict the future sale price of a bulldozer using its historical auction information and machine specifications.

The objective is to build a regression model that minimizes prediction error and accurately estimates equipment prices.

---

# 📊 Dataset

The dataset used in this project comes from the **Kaggle Bluebook for Bulldozers Competition**.

**Competition Link**

https://www.kaggle.com/c/bluebook-for-bulldozers

The dataset consists of three files:

- **Train.csv** – Historical sales data used for model training.
- **Valid.csv** – Validation dataset used to evaluate model performance.
- **Test.csv** – Unlabeled dataset used for final predictions.

---

# 📌 Features

The dataset contains numerous features describing each bulldozer, including:

- Machine ID
- Model ID
- Machine Age
- Sale Date
- Product Size
- State
- Product Group
- Enclosure Type
- Hydraulics
- Transmission
- Engine Horsepower
- Machine Configuration
- Equipment Specifications
- And many additional categorical and numerical attributes.

---

# 🛠 Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-Learn

---

# 📈 Machine Learning Workflow

The project follows these major steps:

1. Data Collection
2. Exploratory Data Analysis (EDA)
3. Data Cleaning
4. Handling Missing Values
5. Feature Engineering
6. Date-Time Feature Extraction
7. Encoding Categorical Variables
8. Model Training
9. Hyperparameter Tuning
10. Model Evaluation
11. Prediction

---

# 🤖 Machine Learning Model

The primary algorithm used is:

- **Random Forest Regressor**

Random Forest was selected because it performs well on large datasets containing both numerical and categorical variables while capturing complex non-linear relationships.

---

# 📊 Model Evaluation

The model performance is evaluated using:

- RMSLE (Root Mean Squared Log Error)
- R² Score
- Mean Absolute Error (MAE)

The competition metric is **RMSLE**, making it the primary optimization objective.

---

# 📂 Project Structure

```
bulldozer-price-prediction-project/
│
├── Data/
│   ├── Train.csv
│   ├── Valid.csv
│   ├── Test.csv
│   └── ...
│
├── end-to-end-bulldozer-price-regression.ipynb
├── README.md
├── .gitignore
└── environment.yml
```

---

# 🚀 Installation

Clone the repository

```bash
git clone https://github.com/RM55-C/bulldozer_price_prediction_project.git
```

Move into the project directory

```bash
cd bulldozer_price_prediction_project
```

Create the conda environment

```bash
conda env create -f environment.yml
```

Activate the environment

```bash
conda activate your_environment_name
```

Launch Jupyter Notebook

```bash
jupyter notebook
```

---

# 📊 Results

The trained Random Forest Regression model successfully learns patterns from historical auction data and provides accurate estimates of bulldozer sale prices.

The project demonstrates how ensemble learning techniques can effectively solve real-world regression problems involving large structured datasets.

---

# 💡 Future Improvements

- Deploy the model using Streamlit or Flask
- Experiment with XGBoost and LightGBM
- Perform automated hyperparameter optimization
- Add SHAP-based model explainability
- Build an interactive web interface for price prediction

---

# 📚 Learning Outcomes

This project demonstrates practical experience in:

- Regression Modeling
- Feature Engineering
- Time Series Feature Extraction
- Missing Value Handling
- Machine Learning Pipelines
- Hyperparameter Tuning
- Model Evaluation
- Ensemble Learning

---

# 👨‍💻 Author

**Rijuta Mondal**

B.Tech CSE (Big Data Analytics)

SRM Institute of Science and Technology

GitHub: https://github.com/RM55-C

---

# ⭐ Support

If you found this project helpful, consider giving it a ⭐ on GitHub.
