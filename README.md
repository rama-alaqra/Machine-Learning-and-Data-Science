# Machine Learning and Data Science: Fuel Economy Regression

ENCS5341 Machine Learning and Data Science, Assignment 1 (Birzeit University).
Exploratory data analysis and regression on 398 cars: how does horsepower affect fuel economy (MPG)?

**Live demo:** https://rama-alaqra.github.io/Machine-Learning-and-Data-Science/
Compare linear, logarithmic and quadratic regression, predict MPG for any horsepower, and watch gradient descent learn the line step by step.

## What the notebook does

1. Reads the dataset with pandas (398 cars, 8 features)
2. Finds missing values: horsepower (6) filled with the median 93.5, origin (2) filled with the mode
3. Box plot of fuel economy by country of origin (USA, Asia, Europe)
4. Histograms of acceleration, horsepower and MPG
5. Skewness with Pearson's second coefficient and pandas: acceleration is closest to normal (0.0741), horsepower the most skewed (0.848)
6. Scatter plot and correlation of horsepower vs MPG: r = −0.7735
7. Linear regression with the closed-form normal equation, plus a logarithmic version
8. Quadratic (degree 2) regression, with scikit-learn and with the normal equation
9. Gradient descent on min-max scaled data with a cost-vs-iteration curve: θ₀ = 0.6254, θ₁ = −0.7560 after 10,000 iterations at learning rate 0.01

## Results

| Model | R² | RMSE (mpg) |
|---|---|---|
| Linear | 0.598 | 4.95 |
| Logarithmic | 0.658 | 4.56 |
| Quadratic | 0.677 | 4.44 |

## Files

- [ASSIGNMENT1.ipynb](ASSIGNMENT1.ipynb): the notebook with code and outputs
- [ASSIGNMENT1.html](ASSIGNMENT1.html): the notebook exported to HTML
- [ASSIGNMENT1.docx](ASSIGNMENT1.docx): the written report
- [index.html](index.html): the interactive demo page

Built with Python, pandas, NumPy, Matplotlib, seaborn and scikit-learn. Dataset: Auto MPG (UCI Machine Learning Repository).

![image](https://github.com/Rama1972001/Machine-Learning-and-Data-Science/assets/110572038/fa244f3e-469f-4cc2-a879-05f85f169901)
![image](https://github.com/Rama1972001/Machine-Learning-and-Data-Science/assets/110572038/702641d4-6856-4335-9e3e-58864e496956)
