# Week 6: KNN, Decision Tree, Random Forest, project selection, model training and Streamlit basics

**Dates:** 27/07/2026 to 02/08/2026  
**Training:** AI/ML at Novem Controls, Mohali

## Week summary
More algorithms (KNN, Decision Tree, Random Forest) were compared and the final project was selected. The Student Marks Prediction dataset was prepared, the model was trained and evaluated, and Streamlit was introduced.

## Topics this week

| Day | Date | Topic |
|---|---|---|
| 24 | 27/07/2026 (Mon) | KNN and Decision Tree |
| 25 | 28/07/2026 (Tue) | Random Forest and project selection |
| 26 | 29/07/2026 (Wed) | Project: dataset preparation and EDA |
| 27 | 30/07/2026 (Thu) | Project: model training and evaluation |
| 28 | 31/07/2026 (Fri) | Streamlit basics |

---

## Day 24 - 27/07/2026 (Monday)
**Topic: KNN and Decision Tree**

### What I learned
- Learned the K-Nearest Neighbours algorithm, distance calculation and the effect of the value of K.
- Studied Decision Trees, entropy, Gini index and how depth controls overfitting.
- Compared how the two algorithms make decisions.

### Practical work
- Trained KNN and Decision Tree models on the same dataset and compared their accuracy.
- Tried different values of K and different tree depths.

### Example code
```python
from sklearn.neighbors import KNeighborsClassifier
from sklearn.tree import DecisionTreeClassifier

for k in (3, 5, 7):
    knn = KNeighborsClassifier(n_neighbors=k).fit(X_train, y_train)
    print("KNN", k, knn.score(X_test, y_test))

tree = DecisionTreeClassifier(max_depth=3).fit(X_train, y_train)
print("Tree", tree.score(X_test, y_test))
```

### Key takeaway
> KNN decides by looking at neighbours, a decision tree decides by asking a series of yes/no questions.

---

## Day 25 - 28/07/2026 (Tuesday)
**Topic: Random Forest and project selection**

### What I learned
- Studied Random Forest as a collection of decision trees and why it reduces overfitting.
- Learned k-fold cross-validation for a more reliable evaluation.
- Discussed project ideas with the mentor and selected Student Marks Prediction: predicting marks from the number of study hours using Linear Regression.

### Practical work
- Compared several models using cross-validation.
- Wrote the project problem statement and started collecting the dataset with two columns, Hours and Marks.

### Example code
```python
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import cross_val_score

rf = RandomForestClassifier(n_estimators=100, random_state=42)
scores = cross_val_score(rf, X, y, cv=5)
print(scores, scores.mean())
```

### Key takeaway
> Choosing a small, clear project makes it possible to finish the whole cycle from data to deployment.

---

## Day 26 - 29/07/2026 (Wednesday)
**Topic: Project: dataset preparation and EDA**

### What I learned
- Prepared the Student Marks dataset and checked its columns, data types and value ranges.
- Removed duplicate and invalid rows (for example negative hours).
- Plotted Hours versus Marks and observed a clear upward trend.

### Practical work
- Calculated the correlation between study hours and marks.
- Saved the cleaned dataset as student_data.csv.

### Example code
```python
df = pd.read_csv("student_data.csv").dropna().drop_duplicates()
df = df[(df["Hours"] >= 0) & (df["Marks"] >= 0)]
print(df.corr())
plt.scatter(df["Hours"], df["Marks"])
plt.show()
```

### Key takeaway
> The scatter plot showed that marks increase with study hours, which supports using a linear model.

---

## Day 27 - 30/07/2026 (Thursday)
**Topic: Project: model training and evaluation**

### What I learned
- Separated the feature (Hours) and the target (Marks) and split the data into training and testing sets.
- Trained the Linear Regression model and noted the slope and the intercept.
- Evaluated the model using MSE, RMSE and the R-squared score.

### Practical work
- Plotted the regression line over the data points.
- Tested the model with a few hand-picked values of study hours.

### Example code
```python
X = df[["Hours"]]
y = df["Marks"]
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
model = LinearRegression().fit(X_train, y_train)
print("R2:", r2_score(y_test, model.predict(X_test)))
```

### Key takeaway
> The slope of the line tells how many extra marks one more hour of study is expected to give.

---

## Day 28 - 31/07/2026 (Friday)
**Topic: Streamlit basics**

### What I learned
- Learned what Streamlit is: a Python library for turning scripts into web apps without writing HTML or JavaScript.
- Studied widgets such as title, write, number_input, slider, button and success.
- Understood how Streamlit re-runs the script whenever the user interacts with a widget.

### Practical work
- Created the first version of the project interface with an input box for study hours and a Predict button.
- Ran the app locally using the streamlit run command.

### Example code
```python
import streamlit as st

st.title("Student Marks Prediction")
hours = st.number_input("Study hours", min_value=0.0, max_value=24.0, value=1.0, step=0.5)
if st.button("Predict"):
    st.write("You entered", hours, "hours")

# run with:  streamlit run app.py
```

### Key takeaway
> With Streamlit, a few lines of Python are enough to build a working interface for a model.

---

**Weekend (01/08/2026 - 02/08/2026):** No training. Used the time to revise the notes and practise the code of the week.

---
[Previous: Week 5](week-05.md) | [Back to main README](README.md) | [Next: Week 7](week-07.md)
