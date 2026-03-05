# Predicting Life Expectancy Using Socioeconomic and Health Indicators

## Project Overview

This project builds machine learning models to predict **life expectancy** using a variety of socioeconomic and health-related indicators. The analysis explores relationships between factors such as mortality rates, education levels, healthcare indicators, and economic development.

The goal is to identify the most important variables influencing life expectancy and evaluate the predictive performance of different regression models.

The project compares the performance of **Linear Regression** and **Random Forest Regression** models.

---

## Objectives

- Perform data cleaning and preprocessing
- Conduct exploratory data analysis (EDA)
- Identify important predictors of life expectancy
- Build predictive regression models
- Compare model performance using evaluation metrics

---

## Dataset

The dataset contains country-level data on health, economic, and demographic indicators. Examples of variables include:

- Life Expectancy (Target Variable)
- Adult Mortality
- Infant Deaths
- GDP
- Population
- Schooling
- Income Composition of Resources
- HIV/AIDS prevalence
- Development Status (Developed or Developing)

These variables help capture both **health conditions** and **socioeconomic development factors** that influence life expectancy.

---

## Project Workflow

### 1. Data Loading and Inspection
The dataset is loaded into a pandas DataFrame and inspected to understand its structure, variables, and potential issues such as missing values.

### 2. Data Cleaning
Several preprocessing steps are applied:

- Cleaning column names
- Handling missing values using **median imputation**
- Encoding categorical variables (Developed / Developing)

Median imputation was chosen because economic variables like GDP often have skewed distributions.

---

### 3. Exploratory Data Analysis (EDA)

EDA is performed to understand the data distribution and relationships between variables.

Key techniques used include:

- Histogram of life expectancy
- Correlation heatmap
- Feature relationship analysis

Important observations include:

- Positive correlation between life expectancy and **schooling, GDP, and income composition**
- Negative correlation between life expectancy and **adult mortality and HIV/AIDS**
- Strong multicollinearity between some variables (e.g., infant deaths and under-five deaths)

To address multicollinearity, highly correlated redundant variables were removed based on their relationship with the target variable.

---

### 4. Model Development

Two regression models were implemented:

#### Linear Regression
Used as a baseline model to understand the linear relationships between predictors and life expectancy.

#### Random Forest Regression
A tree-based ensemble model capable of capturing complex nonlinear relationships.

---

### 5. Model Evaluation

The models were evaluated using:

- **R² Score**
- **Mean Absolute Error (MAE)**

Performance was compared on both training and test datasets to assess model generalization.

---

### Key Predictors of Life Expectancy

From the analysis and model training, the most influential variables include:

- **Adult Mortality**
- **HIV/AIDS prevalence**
- **Schooling**
- **Income Composition of Resources**
- **GDP**

These factors highlight the strong influence of **health conditions, education, and economic development** on life expectancy.

---

### Model Limitations

Despite good performance, the model has some limitations:

- Some variables contain **missing values that required imputation**
- Country-level averages may hide **within-country inequality**
- More advanced models and hyperparameter tuning could improve performance

Future work could include **cross-validation, feature engineering, and additional ensemble models** to further improve predictive accuracy.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## Key Insights

- Education and economic development are strong predictors of life expectancy.
- Health indicators such as adult mortality and HIV/AIDS prevalence significantly reduce life expectancy.
- Tree-based models like Random Forest can capture more complex relationships than linear models.

---

## Future Improvements

Possible improvements to the project include:

- Feature engineering
- Hyperparameter tuning
- Trying additional models (Gradient Boosting, XGBoost)
- Feature importance analysis
- Cross-validation for more robust evaluation

---

## Author

Capstone Project – Data Science / Machine Learning
