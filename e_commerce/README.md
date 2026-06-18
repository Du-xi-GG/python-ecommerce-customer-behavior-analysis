# E-Commerce Customer Behavior Analysis and Machine Learning

## Overview

This project analyzes customer behavior using a large-scale e-commerce dataset from Kaggle.

The objective was to understand purchasing patterns, perform customer segmentation, 
and evaluate multiple machine learning models for prediction tasks.

## Dataset

E-Commerce Behavior Data from Multi Category Store

Source:
https://www.kaggle.com/datasets/mkechinov/ecommerce-behavior-data-from-multi-category-store

Due to hardware limitations and dataset size, only several data chunks were processed during analysis.

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook


## Project Goals

* Data preprocessing
* Exploratory data analysis
* Customer behavior analysis
* Predictive modeling
* Customer segmentation

## Data Processing

The following steps were performed:

* Data cleaning
* Missing value handling
* Data transformation
* Feature creation
* Chunk-based processing for large datasets

## Exploratory Data Analysis

Visualizations were created to identify:

* Customer activity trends
* Purchase patterns
* Behavioral differences between user groups
* Product interactions

## Machine Learning Models

### Logistic Regression

Implemented as a baseline classification model.

### Random Forest

Used to capture nonlinear relationships and improve prediction accuracy.

### Gradient Boosting

Implemented to compare performance against other classification approaches.

## Model Evaluation

Models were evaluated using multiple performance metrics and comparison techniques.

## Feature Importance Analysis

Feature importance was analyzed to identify the most influential variables affecting model predictions.

## Customer Segmentation

Basic customer segmentation techniques were applied to identify distinct user groups based on behavioral 
characteristics.

## Limitations

The original dataset contains dozens of chunks and hundreds of millions of records.

For practical reasons and available hardware resources, only a subset of chunks was used during experimentation.
This likely affected overall model performance and generalization capabilities.

## Future Improvements

* Processing the complete dataset
* Hyperparameter tuning
* Additional feature engineering
* Deep learning approaches
