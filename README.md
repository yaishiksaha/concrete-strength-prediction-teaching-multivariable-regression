# Concrete Compressive Strength Prediction

**Multiple linear regression from scratch using Python and NumPy**

!\[Python](https://img.shields.io/badge/Python-3776AB?logo=python\&logoColor=white) !\[NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy\&logoColor=white) !\[Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter\&logoColor=white)

## Overview

This project predicts concrete compressive strength (MPa) from seven mixture ingredients and specimen age. It implements multiple linear regression using matrix operations and gradient descent from scratch instead of using libraries.



## Dataset

The [Concrete Compressive Strength dataset](https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength) from the UCI Machine Learning Repository (I-Cheng Yeh, 1998) contains 1,030 observations. After removing 25 exact duplicates, 1,005 observations remain.

|Input|Unit|
|-|-|
|Cement|kg/m³|
|Blast furnace slag|kg/m³|
|Fly ash|kg/m³|
|Water|kg/m³|
|Superplasticizer|kg/m³|
|Coarse aggregate|kg/m³|
|Fine aggregate|kg/m³|
|Age|days|

The target is measured compressive strength in MPa.

## Methodology

1. Load the Excel dataset with Pandas and validate column names, numeric values and missing or infinite entries.
2. Remove exact duplicates and explore summary statistics, histograms, scatterplots and Pearson correlations.
3. Randomly split the cleaned data into 666 training and 339 testing observations.
4. Standardize both sets using only the training feature means and standard deviations.
5. Fit nine regression coefficients (eight features and an intercept) using NumPy and batch gradient descent.
6. Evaluate training and testing predictions with MSE, RMSE, actual-versus-predicted plots and a cost convergence plot.
7. Predict strength for new mixtures using a reusable function, demonstrated on five examples.

## Mathematical implementation

For standardized features, the prediction is

$$\\hat y = \\theta\_0 + \\sum\_{j=1}^{8}\\theta\_j x\_j.$$

Let $A$ be the augmented feature matrix of shape $9\\times m$, with a first row of ones, and $y$ the column vector of measured strengths. The notebook minimizes the half mean squared error:

$$J(\\theta)=\\frac{1}{2m}|A^T\\theta-y|\_2^2.$$

The gradient and update rule are

$$\\nabla J(\\theta)=\\frac{1}{m}A(A^T\\theta-y),$$

$$\\theta\\leftarrow\\theta-\\alpha\\nabla J(\\theta).$$

The implementation initializes coefficients to zero and uses a learning rate of 0.003 for 99,999 iterations. The notebook includes the mathematical derivation and vectorized implementation.

## Results

|Metric|Training|Testing|
|-|-:|-:|
|Observations|666|339|
|MSE (MPa²)|111.46|92.84|
|RMSE (MPa)|10.56|9.64|

These values are from the saved notebook execution. The random split is not seeded, so results can vary between runs.

## Getting started

Download or clone this repository. Place the UCI Excel dataset (originally `Concrete\_Data.xls`) alongside the notebook under the name `concreteData.xls`. Install the dependencies:

```bash
python -m pip install -r requirements.txt
python -m notebook
```

Open the `.ipynb` file and run the cells in order. The notebook's `pip install xlrd` cell can be skipped after installing the requirements. The HTML export provides a static view of the saved analysis.

After training, predict the strength of a new mixture:

```python
strength = user\_input(175.0, 13.0, 172.0, 156.0, 4.0, 1000.0, 856.0, 3.0)
print(f"Predicted strength: {strength:.2f} MPa")
```

## Technologies

* Python and NumPy: numerical computation, matrix operations and optimization
* Pandas and xlrd: Excel ingestion and data manipulation
* Matplotlib and Seaborn: statistical visualization and model evaluation
* Jupyter Notebook: executable analysis and mathematical documentation

## Limitations and future improvements

* Linear regression cannot fully capture nonlinear relationships in concrete strength.
* A row-level random split can place measurements of the same mixture at different ages in both sets; a grouped split would better assess generalization to unseen recipes.
* The prediction function does not validate physical input ranges. Extrapolated predictions may be unreliable.
* Future improvements include a reproducible split, convergence-based stopping, residual analysis and comparison with the analytical least-squares solution.

This is an educational model, not a substitute for laboratory testing or professional structural engineering assessment.

## Dataset attribution

Yeh, I-Cheng. (1998). *Concrete Compressive Strength* \[Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5PK67

## Author

Yaishik Saha — Electrical Engineering, Texas Tech University.

