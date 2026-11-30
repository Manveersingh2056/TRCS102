# Week 3: NumPy, Pandas and data cleaning

**Dates:** 06/07/2026 to 12/07/2026  
**Training:** AI/ML at Novem Controls, Mohali

## Week summary
The libraries used in every data project were covered this week: NumPy for numerical arrays, Pandas for tabular data, and the important topic of data cleaning.

## Topics this week

| Day | Date | Topic |
|---|---|---|
| 9 | 06/07/2026 (Mon) | NumPy: arrays |
| 10 | 07/07/2026 (Tue) | NumPy: operations and broadcasting |
| 11 | 08/07/2026 (Wed) | Pandas: Series and DataFrame |
| 12 | 09/07/2026 (Thu) | Pandas: selection, filtering and grouping |
| 13 | 10/07/2026 (Fri) | Data cleaning |

---

## Day 9 - 06/07/2026 (Monday)
**Topic: NumPy: arrays**

### What I learned
- Studied why NumPy is needed for numerical work and how an ndarray differs from a Python list.
- Learned array creation (array, zeros, ones, arange, linspace) and attributes (shape, size, ndim, dtype).
- Practised indexing, slicing, boolean indexing and reshaping.

### Practical work
- Compared the speed of a Python list and a NumPy array for large calculations.
- Solved practice questions on 1D and 2D arrays.

### Example code
```python
import numpy as np

a = np.array([[1, 2, 3], [4, 5, 6]])
print(a.shape, a.dtype)
print(a[:, 1])        # second column
print(a[a > 2])       # boolean indexing
print(a.reshape(3, 2))
```

### Key takeaway
> NumPy arrays are faster and more memory-efficient than lists, and almost every ML library is built on them.

---

## Day 10 - 07/07/2026 (Tuesday)
**Topic: NumPy: operations and broadcasting**

### What I learned
- Learned element-wise arithmetic, aggregate functions (sum, mean, std, min, max) and the axis argument.
- Understood broadcasting, which lets arrays of different shapes work together.
- Studied random number generation and basic matrix operations such as dot product and transpose.

### Practical work
- Calculated row-wise and column-wise averages of a marks matrix.
- Normalised an array using its mean and standard deviation.

### Example code
```python
import numpy as np

marks = np.array([[70, 80, 90], [60, 65, 75]])
print(marks.mean(axis=0))   # column means
print(marks.mean(axis=1))   # row means
z = (marks - marks.mean()) / marks.std()
print(z.round(2))
```

### Key takeaway
> Writing array operations instead of loops makes the code shorter and much faster.

---

## Day 11 - 08/07/2026 (Wednesday)
**Topic: Pandas: Series and DataFrame**

### What I learned
- Learned the Pandas Series and DataFrame structures and how they differ from NumPy arrays.
- Loaded data with read_csv and explored it with head(), tail(), info(), describe(), shape and columns.
- Created DataFrames from dictionaries and lists and added new columns.

### Practical work
- Loaded a sample dataset, checked its data types and wrote down basic observations.
- Created a new column using a calculation on existing columns.

### Example code
```python
import pandas as pd

df = pd.read_csv("student_data.csv")
print(df.head())
df.info()
print(df.describe())
```

### Key takeaway
> Always look at the first rows, the data types and the summary statistics before doing anything else with a dataset.

---

## Day 12 - 09/07/2026 (Thursday)
**Topic: Pandas: selection, filtering and grouping**

### What I learned
- Learned selecting columns and rows using [], loc and iloc.
- Studied conditional filtering, sorting (sort_values), and unique/value_counts.
- Learned groupby with aggregation, and merge/concat for combining DataFrames.

### Practical work
- Filtered students who scored above a given value and sorted them in descending order.
- Used groupby to find the average marks for each group.

### Example code
```python
high = df[df["Marks"] > 70]
print(high.sort_values("Marks", ascending=False).head())
print(df.groupby("Hours")["Marks"].mean().head())
print(df.iloc[0:5, 0:2])
```

### Key takeaway
> loc uses labels and iloc uses positions - mixing them up is the most common beginner mistake.

---

## Day 13 - 10/07/2026 (Friday)
**Topic: Data cleaning**

### What I learned
- Learned to find missing values with isnull().sum() and handle them by dropping or filling (mean, median or mode).
- Studied removing duplicate rows and converting data types.
- Understood outliers, how to detect them (box plot, IQR) and how they can distort a model.

### Practical work
- Cleaned a messy practice dataset step by step and compared the shape before and after cleaning.
- Wrote a small reusable cleaning function.

### Example code
```python
print(df.isnull().sum())
df = df.drop_duplicates()
df["Marks"] = df["Marks"].fillna(df["Marks"].median())
df = df.dropna()
print(df.shape)
```

### Key takeaway
> A model is only as good as its data - cleaning is often more than half of the work.

---

**Weekend (11/07/2026 - 12/07/2026):** No training. Used the time to revise the notes and practise the code of the week.

---
[Previous: Week 2](week-02.md) | [Back to main README](README.md) | [Next: Week 4](week-04.md)
