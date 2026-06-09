# Restaurant Tip Predictor

## Overview

The Restaurant Tip Predictor is a data analysis and machine learning project built in Python using Google Colab. The project explores restaurant customer data, identifies patterns in tipping behavior, and trains a machine learning model to predict tip amounts based on factors such as the total bill and party size.

This project was created to strengthen skills in data analysis, visualization, and introductory machine learning while working with real-world data.

---

## Objectives

- Analyze restaurant customer data
- Discover trends and patterns in tipping behavior
- Create meaningful visualizations
- Perform feature engineering using Pandas
- Build and evaluate a machine learning model
- Save and reuse a trained model for future predictions

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-Learn
- Joblib
- Google Colab

---

## Dataset

The project uses the well-known **Tips Dataset**, which contains information about restaurant bills, tips, customer demographics, and dining conditions.

Key attributes include:

- Total Bill
- Tip Amount
- Gender
- Smoker Status
- Day of Visit
- Meal Time (Lunch/Dinner)
- Party Size

---

## Project Workflow

### 1. Data Exploration

The dataset was examined to understand its structure, data types, and overall quality.

Tasks performed:

- Viewing dataset information
- Checking dimensions
- Identifying missing values
- Generating descriptive statistics

### 2. Data Analysis

Several analyses were conducted to answer questions such as:

- What is the average bill amount?
- How do tipping patterns differ by gender?
- Do smokers tip differently from non-smokers?
- Which days generate the highest bills?

### 3. Feature Engineering

A new feature called **Tip Percentage** was created to better understand customer tipping behavior.

Customers were also categorized into groups based on their tipping percentage:

- Excellent
- Good
- Average
- Poor

### 4. Data Visualization

Multiple visualizations were created to identify trends and relationships in the data, including:

- Bill amount distribution
- Bill vs Tip relationship
- Customer tip categories
- Correlation analysis

### 5. Machine Learning

A Linear Regression model was trained to predict tip amounts using:

- Total Bill
- Party Size

The dataset was split into training and testing sets to evaluate model performance.

### 6. Model Saving

The trained model was saved using Joblib, allowing it to be reused without retraining.

---

## Example Prediction

### Input

- Total Bill: $50
- Party Size: 4

### Predicted Tip

Approximately **$6.50**

---

## Project Files

| File | Description |
|--------|-------------|
| Tip_Prediction.ipynb | Main notebook containing the complete analysis and machine learning workflow |
| restaurant_analysis.csv | Processed dataset with additional calculated features |
| tip_predictor.pkl | Trained machine learning model |
| README.md | Project documentation |

---

## Skills Demonstrated

This project demonstrates practical experience with:

- Data Cleaning
- Data Analysis
- Data Visualization
- Feature Engineering
- Machine Learning
- Model Evaluation
- Model Serialization
- GitHub Project Documentation

---

## Future Improvements

Potential enhancements for future versions include:

- Using additional machine learning algorithms
- Building an interactive web application with Streamlit
- Adding more predictive features
- Comparing multiple regression models
- Deploying the model online

---

## Author

**Nandni Sharma**

Software Development Student | Aspiring Software Developer
