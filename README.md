# Polynomial Regression
 - a supervised machine learning technique used to model **non-linear relationships** between the independent variable and the dependent variable.
## Overview
 - Polynomial Regression transforms the input features into polynomial terms, allowing the model to fit a curved relationship in the data.
 - The model is still trained using the **Linear Regression** algorithm. This is because the regression equation remains **linear with respect to the model coefficients**, while only the input features are transformed into polynomial features.

---

## Why Use Linear Regression for Polynomial Regression?

Polynomial Regression is **not a separate regression algorithm**. It works by first transforming the original feature into polynomial features using `PolynomialFeatures` from Scikit-learn and then applying the same `LinearRegression` model.

For example:

- **Original Feature**
  ```
  X
  ```

- **After Polynomial Transformation (Degree = 3)**
  ```
  X, X², X³
  ```

The `LinearRegression` model then learns the coefficients for these transformed features. Therefore, the same Linear Regression algorithm is used to fit a polynomial curve.

---

## Polynomial Regression Formula

\[
Y = \beta_0 + \beta_1X + \beta_2X^2 + \beta_3X^3 + \cdots + \beta_nX^n
\]

Where:

- **Y** = Dependent (target) variable
- **X** = Independent variable
- **β₀** = Intercept
- **β₁, β₂, ..., βₙ** = Coefficients learned by the model
- **n** = Degree of the polynomial

---

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

## Project Workflow

### 1. Importing the Libraries
### 2. Importing the Dataset
### 3. Training the Linear Regression Model
### 4. Training the Polynomial Regression Model
### 5. Visualizing the Linear Regression Results
### 6. Visualizing the Polynomial Regression Results
### 7. High-Resolution Polynomial Curve
### 8. Predicting a New Result
### 9.Evaluating the model performance(R² Score)
