# Lasso, Ridge, and Elastic Net Regression

## Overview

This project demonstrates the implementation of three important regularization techniques used in Machine Learning:

* Lasso Regression (L1 Regularization)
* Ridge Regression (L2 Regularization)
* Elastic Net Regression (Combination of L1 and L2)

These techniques help reduce overfitting, improve model generalization, and handle multicollinearity in datasets.

## Objectives

* Understand the concept of regularization.
* Compare Lasso, Ridge, and Elastic Net models.
* Evaluate model performance using regression metrics.
* Identify the impact of regularization on feature selection.

## Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Scikit-learn
* Jupyter Notebook

## Project Structure

```text
lasso_ridge_elastic/
│
├── README.md
├── lasso_ridge_elastic.ipynb
├── dataset.csv
└── requirements.txt
```

## Regression Techniques

### Ridge Regression

Ridge Regression uses L2 regularization and adds a penalty term to the cost function. It reduces the magnitude of coefficients but does not eliminate features completely.

### Lasso Regression

Lasso Regression uses L1 regularization and can shrink some coefficients to zero, making it useful for feature selection.

### Elastic Net Regression

Elastic Net combines both L1 and L2 regularization. It provides a balance between Ridge and Lasso Regression.

## Model Evaluation Metrics

The following metrics can be used to evaluate model performance:

* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* Root Mean Squared Error (RMSE)
* R² Score

## Installation

Clone the repository:

```bash
git clone https://github.com/sayeedahmad01/lasso_ridge_elastic.git
```

Navigate to the project folder:

```bash
cd lasso_ridge_elastic
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Results

This project compares the performance of Lasso, Ridge, and Elastic Net Regression models and helps determine which model performs best for a given dataset.

## Learning Outcomes

After completing this project, you will be able to:

* Understand regularization techniques.
* Prevent overfitting in regression models.
* Perform feature selection using Lasso Regression.
* Compare different regression models effectively.

## Author

**Sayeed Ahmad**

* B.Tech (Computer Science Engineering)
* Aspiring Data Scientist
* Machine Learning Enthusiast

## License

This project is created for educational and learning purposes.
