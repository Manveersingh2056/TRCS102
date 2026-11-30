# Week 5: Machine Learning basics, Linear Regression, evaluation and classification

**Dates:** 20/07/2026 to 26/07/2026  
**Training:** AI/ML at Novem Controls, Mohali

## Week summary
Machine Learning started this week. The ML workflow was introduced and Linear Regression was studied in detail, from the theory to scikit-learn, followed by evaluation metrics and the first classification algorithm, Logistic Regression.

## Topics this week

| Day | Date | Topic |
|---|---|---|
| 19 | 20/07/2026 (Mon) | Introduction to Machine Learning |
| 20 | 21/07/2026 (Tue) | Linear Regression theory |
| 21 | 22/07/2026 (Wed) | Linear Regression with scikit-learn |
| 22 | 23/07/2026 (Thu) | Model evaluation metrics |
| 23 | 24/07/2026 (Fri) | Logistic Regression and classification metrics |

---

## Day 19 - 20/07/2026 (Monday)
**Topic: Introduction to Machine Learning**

### What I learned
- Studied the types of ML: supervised (regression and classification), unsupervised (clustering) and reinforcement learning.
- Learned the ML workflow: define the problem, collect data, clean and prepare it, train, evaluate, tune and deploy.
- Got introduced to scikit-learn and its common pattern: create the model, fit, predict, evaluate.

### Practical work
- Identified whether given real-life problems are regression or classification problems.
- Wrote a template notebook following the ML workflow.

### Example code
```python
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
model = LinearRegression()
model.fit(X_train, y_train)
pred = model.predict(X_test)
```

### Key takeaway
> Predicting a number is regression and predicting a category is classification.

---

## Day 20 - 21/07/2026 (Tuesday)
**Topic: Linear Regression theory**

### What I learned
- Studied simple linear regression with the equation y = mx + c, where m is the slope and c is the intercept.
- Learned that the best line is found by minimising the sum of squared errors (least squares method).
- Understood the idea of gradient descent: repeatedly adjusting m and c in the direction that reduces the error.

### Practical work
- Calculated the slope and the intercept manually for a small dataset of five points.
- Compared the manual answer with the output of NumPy's polyfit.

### Example code
```python
import numpy as np

x = np.array([1, 2, 3, 4, 5])
y = np.array([35, 45, 52, 65, 72])
m = ((x - x.mean()) * (y - y.mean())).sum() / ((x - x.mean()) ** 2).sum()
c = y.mean() - m * x.mean()
print("slope:", m, "intercept:", c)
```

### Key takeaway
> Linear regression finds the straight line that is closest to all the data points.

---

## Day 21 - 22/07/2026 (Wednesday)
**Topic: Linear Regression with scikit-learn**

### What I learned
- Implemented Linear Regression using scikit-learn's LinearRegression class.
- Learned why the data is split into training and testing sets and used train_test_split.
- Studied the trained attributes coef_ (slope) and intercept_.

### Practical work
- Trained a model on a sample dataset and predicted values for new inputs.
- Plotted the data points together with the regression line.

### Example code
```python
model = LinearRegression()
model.fit(X_train, y_train)
print("slope:", model.coef_[0])
print("intercept:", model.intercept_)
print(model.predict([[6.5]]))
```

### Key takeaway
> A model must be tested on data it has never seen, otherwise the score looks better than it really is.

---

## Day 22 - 23/07/2026 (Thursday)
**Topic: Model evaluation metrics**

### What I learned
- Learned MAE, MSE, RMSE and the R-squared score and what each of them means.
- Studied overfitting (model memorises the training data) and underfitting (model is too simple).
- Learned that comparing training score and testing score helps in detecting overfitting.

### Practical work
- Calculated all the metrics for the regression model from the previous day.
- Plotted actual values versus predicted values.

### Example code
```python
from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score
import numpy as np

mse = mean_squared_error(y_test, pred)
print("MAE :", mean_absolute_error(y_test, pred))
print("MSE :", mse)
print("RMSE:", np.sqrt(mse))
print("R2  :", r2_score(y_test, pred))
```

### Key takeaway
> R-squared close to 1 and a small RMSE indicate a good regression model.

---

## Day 23 - 24/07/2026 (Friday)
**Topic: Logistic Regression and classification metrics**

### What I learned
- Studied Logistic Regression and the sigmoid function used for classification.
- Learned accuracy, precision, recall, F1-score and the confusion matrix.
- Understood why accuracy alone can be misleading on imbalanced data.

### Practical work
- Built a simple pass/fail classifier from study hours.
- Created and interpreted a confusion matrix.

### Example code
```python
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score, confusion_matrix

clf = LogisticRegression()
clf.fit(X_train, y_train)
p = clf.predict(X_test)
print(accuracy_score(y_test, p))
print(confusion_matrix(y_test, p))
```

### Key takeaway
> Despite its name, logistic regression is a classification algorithm.

---

**Weekend (25/07/2026 - 26/07/2026):** No training. Used the time to revise the notes and practise the code of the week.

---
[Previous: Week 4](week-04.md) | [Back to main README](README.md) | [Next: Week 6](week-06.md)
