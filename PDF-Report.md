# CSE 445: Machine Learning - Phase # 1

## Project Overview
- **Course**: CSE 445: Machine Learning  
- **Section**: 4  
- **Semester**: Spring 2025  
- **Project Phase**: #1  
- **Deadline**: April 8, 2025  
- **Focus**: Data Processing, Exploratory Data Analysis (EDA), and Model Evaluation

---

## Contents

1. [Problem Definition and Dataset Description](#problem-definition-and-dataset-description)
2. [Data Preprocessing and Exploratory Data Analysis (EDA)](#data-preprocessing-and-exploratory-data-analysis-eda)
3. [Model Training and Evaluation](#model-training-and-evaluation)
4. [Hyperparameter Tuning](#hyperparameter-tuning)
5. [Final Comparison and Conclusion](#final-comparison-and-conclusion)

---

## Problem Definition and Dataset Description
### 1.1 Problem Statement

This dataset is designed to train a model that classifies various types of food as either healthy or unhealthy. The model will analyze multiple columns of data, each containing nutrient information for the respective food items. By evaluating factors such as protein, vitamins, carbohydrates, and more, the model will determine whether a food item meets the criteria for being classified as healthy or unhealthy. The goal is to build a reliable classifier that can predict the health status of food items based on the nutrient content provided in the dataset.

### 1.2 Dataset Description

This dataset combined national open databases to analyze various aspects of food production, consumption, environmental impact and public health in Brazil. It offers an interconnected view of the food system, connecting agriculture, nutrition and sustainability. Key factors analyzed include water usage, pesticide monitoring and dietary trends with the intention of understanding the broader implications of food choices on both human health and the environment. The data has been harmonized from multiple government sources to ensure consistency over time. Important data include food name, nutrient contentand sustainability indicators, making this dataset a valuavle resourse for agrifood system research. It also provide support for future food policies and climate models.


- **Source**: https://data.mendeley.com/datasets/mt4mj23j73/9
- **Size**: 439299 
- **Features**: 51 (e.g., food name, energy content, protein content,etc.).
- **Target Variable**: Healthy food 
- **Missing Values**: Our dataset includes some missing values in some of the columns. Hence, these missing values will be handled through imputation techniques or by removing the rows or columns with excessive missing data, depending on the extent of the missing values. The missing values will be replaced with the mean, median, or mode for numerical columns, or using the most frequent category for categorical columns. If the missing data is minimal, we might choose to drop the affected rows or columns to avoid skewing the analysis.

### 1.3 Type of Task
- **Classification or Regression**: Indicate whether this is a classification or regression task and explain its significance.

This project involves a classification problem where our goal is to categorize various food items into categories of "healthy" and "unhealthy" based on their nutrient composition. In this case, categories are binary( healthy= 1, unhealthy= 0), making it essential to train a model that can differentiate between these two categories based on features such as protein content, vitamins, fats and minerals.

Significance: Classifying food items into categories of healthy and unhealthy has significant implications for public health, nutrition and sustainable food systems. Furthermore, classifying food items based on their nutrient data, this model can help researchers, policymakers and consumers make informed decisions about food choices. Additionally, it supports efforts to promote healthier diets and sustainable food production practices.

---

## Data Preprocessing and Exploratory Data Analysis (EDA)
### 2.1 Handling Missing Values
- **Techniques used**: Describe the methods used to handle missing data (e.g., imputation, removal, etc.).

### 2.2 Feature Engineering
- **Transformations**: Scaling, encoding, feature selection, or creation.

### 2.3 Outlier Detection and Handling
- **Outlier detection methods**: Explain the methods used to identify and handle outliers.

### 2.4 Data Distribution and Summary Statistics
- **Statistics**: Present key statistics of the dataset (mean, median, standard deviation).

### 2.5 Visualization
- **Visualizations**: Include histograms, box plots, correlation heatmaps, and scatter plots.
- **Justification**: Provide an explanation of the visualization methods used and the insights derived from them.

---

## Model Training and Evaluation
### 3.1 Models to be Used
- **Regression Models**: 
  - Linear Regression
  - Decision Tree Regressor
- **Classification Models**:
  - Logistic Regression
  - Decision Tree Classifier

### 3.2 Evaluation Metrics
#### Regression Metrics:
- **Mean Absolute Error (MAE)**
- **Root Mean Squared Error (RMSE)**
- **R-Squared (R²)**
- **Adjusted R-Squared**

#### Classification Metrics:
- **Confusion Matrix**
- **Accuracy**
- **Precision**
- **Recall**
- **F1 Score**

---

## Hyperparameter Tuning
### 4.1 Tuning Methods
- **Grid Search** or **Random Search**: Discuss which hyperparameter tuning method was used.
  
### 4.2 Model Performance Comparison
- **Before and After Tuning**: Compare the model performance before and after tuning.
- **Best Parameters**: Present the best parameters obtained from the tuning process.

---

## Final Comparison and Conclusion
### 5.1 Model Comparison
- **Which Model Performs Best?**: Compare the performance of the models and justify which one is the best for the dataset.
  
### 5.2 Key Insights
- **Summary**: Provide insights gained from the entire workflow, including preprocessing, EDA, model training, and hyperparameter tuning.

### 5.3 Final Recommendation
- **Model Selection**: Provide a final recommendation on which model should be selected based on the performance metrics.

---