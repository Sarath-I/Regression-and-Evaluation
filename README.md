# 🏠 California Housing Price Prediction using Regression & Model Evaluation

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge\&logo=python)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Regression-orange?style=for-the-badge)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-yellow?style=for-the-badge\&logo=scikit-learn)
![Status](https://img.shields.io/badge/Project-Completed-success?style=for-the-badge)

---

# 📌 Project Overview

This project focuses on implementing and evaluating multiple **regression algorithms** to predict **housing prices using the California Housing dataset**. The project demonstrates the complete machine learning pipeline including **data preprocessing, exploratory data analysis, regression model implementation, model evaluation, cross-validation, and hyperparameter tuning**.

The goal is to analyze how different regression algorithms perform on the same dataset and identify the **best model for predicting median house values**.

---

# 🎯 Objective

The objective of this project is to apply regression techniques to a real-world dataset and evaluate their performance using comprehensive evaluation metrics such as **MSE, MAE, and R² Score**, along with cross-validation and hyperparameter tuning. 

---

# 📊 Dataset

This project uses the **California Housing dataset** available in the **Scikit-learn library**.

The dataset contains information about housing districts in California, including several numerical features used to predict the **median house value**.

### Example Features

* Median Income
* Housing Median Age
* Average Rooms
* Average Bedrooms
* Population
* Average Occupancy
* Latitude
* Longitude

### Target Variable

**Median House Value**

The task is to **predict house prices using regression models**.

---

# ⚙️ Machine Learning Workflow

## 1️⃣ Data Loading & Preprocessing

* Loaded dataset using `fetch_california_housing()` from Scikit-learn
* Converted dataset into a **Pandas DataFrame**
* Checked and handled missing values
* Applied **feature scaling using StandardScaler / Normalization**
* Conducted **Exploratory Data Analysis (EDA)** to analyze distributions and correlations

Preprocessing ensures that the dataset is **clean, normalized, and suitable for model training**.

---

## 2️⃣ Regression Models Implemented

The following regression algorithms were implemented and compared:

| Algorithm                      | Description                                                      |
| ------------------------------ | ---------------------------------------------------------------- |
| Linear Regression              | Basic regression model establishing linear relationship          |
| Decision Tree Regressor        | Tree-based model splitting data using decision rules             |
| Random Forest Regressor        | Ensemble method combining multiple decision trees                |
| Gradient Boosting Regressor    | Sequential boosting technique improving weak learners            |
| Support Vector Regressor (SVR) | Uses hyperplanes to perform regression in high-dimensional space |

Each model was trained to predict the **median housing price**.

---

# 📈 Model Evaluation Metrics

The models were evaluated using the following regression metrics:

| Metric                    | Description                                    |
| ------------------------- | ---------------------------------------------- |
| Mean Squared Error (MSE)  | Measures average squared prediction error      |
| Mean Absolute Error (MAE) | Measures average absolute prediction error     |
| R² Score                  | Indicates how well the model explains variance |

These metrics provide a **quantitative comparison of model performance**.

---

# 🔬 Cross-Validation & Hyperparameter Tuning

To ensure robust model evaluation:

* **K-Fold Cross Validation (k=5 / k=10)** was applied
* **GridSearchCV / RandomizedSearchCV** was used for hyperparameter tuning

This process helps improve model performance and reduce **overfitting**.

---

# 📊 Model Performance Comparison

| Model                    | MSE | MAE | R² Score |
| ------------------------ | --- | --- | -------- |
| Linear Regression        | XX  | XX  | XX       |
| Decision Tree            | XX  | XX  | XX       |
| Random Forest            | XX  | XX  | XX       |
| Gradient Boosting        | XX  | XX  | XX       |
| Support Vector Regressor | XX  | XX  | XX       |

*(Replace XX with the actual results from your notebook)*

---

# 📁 Project Structure

```id="structure"
California-Housing-Regression
│
├── notebooks
│   └── Regression and Evaluation.ipynb
│
├── README.md
```

---

# 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn
* Jupyter Notebook

---

# 📊 Results

Through comprehensive evaluation and model comparison, the project identifies the **most accurate regression model** for predicting California housing prices.

Ensemble methods such as **Random Forest and Gradient Boosting** often demonstrate strong predictive performance due to their ability to capture complex relationships within the dataset.

---

# 🚀 Future Improvements

Possible future enhancements include:

* Advanced feature engineering
* Deep learning regression models
* Model deployment using **Flask / Streamlit**
* Building an **interactive housing price prediction web app**

---

# 👨‍💻 Author

**Sarath**

Aspiring **Data Scientist | Machine Learning Enthusiast**

---

⭐ If you find this project helpful, consider **starring the repository**.
