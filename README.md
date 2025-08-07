# Wine Quality Prediction

## Objective

This project aims to predict the quality of wine based on various chemical properties. Using supervised machine learning classification techniques, the model evaluates how attributes such as acidity, pH, alcohol, and density influence wine quality.

## Dataset

- Dataset: https://www.kaggle.com/datasets/yasserh/wine-quality-dataset
- The dataset includes physicochemical test results for red and white variants of Portuguese "Vinho Verde" wine.
- Target Variable: `quality` (integer score ranging from 0 to 10)

## Key Concepts and Steps

### 1. Data Loading and Preprocessing
- Loaded the dataset using Pandas
- Handled missing values and ensured all features are numeric
- Scaled data for algorithms sensitive to magnitude

### 2. Exploratory Data Analysis (EDA)
- Investigated feature distributions and relationships using:
  - Histograms
  - Correlation heatmaps
  - Pair plots
- Observed correlations between chemical features and wine quality

### 3. Feature Engineering
- Selected relevant features based on correlation analysis
- Normalized feature values for consistent model performance

### 4. Model Building
Implemented and compared three classification algorithms:
- **Random Forest Classifier**  
- **Stochastic Gradient Descent (SGD) Classifier**  
- **Support Vector Classifier (SVC)**

### 5. Model Evaluation
- Split data into training and test sets (typically 80:20)
- Evaluated models using:
  - Accuracy
  - Precision, Recall, F1-score
  - Confusion Matrix
  - Classification Report
- Identified the best-performing model based on metrics

### 6. Visualization
- Used Seaborn and Matplotlib to visualize:
  - Feature importances
  - Confusion matrices
  - Distribution of wine quality ratings

## Outcome

- Predicted wine quality with good accuracy using chemical features.
- Random Forest generally outperformed other models in terms of stability and accuracy.
- Provided insights into the most influential factors affecting wine quality.

## Folder Structure

