# Week 4: Data visualization, EDA, statistics and feature preprocessing

**Dates:** 13/07/2026 to 19/07/2026  
**Training:** AI/ML at Novem Controls, Mohali

## Week summary
This week was about understanding data: visualization with Matplotlib and Seaborn, exploratory data analysis, basic statistics and preparing features with scaling and encoding. An EDA assignment closed the week.

## Topics this week

| Day | Date | Topic |
|---|---|---|
| 14 | 13/07/2026 (Mon) | Data visualization with Matplotlib |
| 15 | 14/07/2026 (Tue) | Seaborn and exploratory data analysis |
| 16 | 15/07/2026 (Wed) | Statistics for Machine Learning |
| 17 | 16/07/2026 (Thu) | Feature scaling and encoding |
| 18 | 17/07/2026 (Fri) | EDA assignment and revision |

---

## Day 14 - 13/07/2026 (Monday)
**Topic: Data visualization with Matplotlib**

### What I learned
- Learned the structure of a Matplotlib plot: figure, axes, title, labels, legend and grid.
- Practised line plots, bar charts, scatter plots, histograms and pie charts.
- Learned to save a figure as an image file.

### Practical work
- Plotted a sample dataset using four chart types and wrote one observation for each plot.
- Customised colours, markers and figure size.

### Example code
```python
import matplotlib.pyplot as plt

plt.scatter(df["Hours"], df["Marks"], color="blue")
plt.title("Study Hours vs Marks")
plt.xlabel("Hours studied")
plt.ylabel("Marks")
plt.grid(True)
plt.savefig("scatter.png", dpi=150)
plt.show()
```

### Key takeaway
> Choosing the right chart (scatter for relationships, histogram for distribution) makes patterns visible at a glance.

---

## Day 15 - 14/07/2026 (Tuesday)
**Topic: Seaborn and exploratory data analysis**

### What I learned
- Learned Seaborn plots: histplot, boxplot, pairplot, scatterplot and heatmap.
- Studied the steps of exploratory data analysis (EDA): understand columns, check missing values, look at distributions and find relationships.
- Learned to read a correlation matrix: values near +1 or -1 show a strong relationship.

### Practical work
- Performed EDA on a sample dataset and wrote the findings in a notebook.
- Drew a correlation heatmap and identified the most related columns.

### Example code
```python
import seaborn as sns
import matplotlib.pyplot as plt

sns.heatmap(df.corr(), annot=True, cmap="Blues")
plt.title("Correlation matrix")
plt.show()
```

### Key takeaway
> EDA tells us which features matter before we spend time building a model.

---

## Day 16 - 15/07/2026 (Wednesday)
**Topic: Statistics for Machine Learning**

### What I learned
- Revised mean, median, mode, range, variance and standard deviation.
- Studied correlation and covariance, normal distribution and the basics of probability.
- Understood the difference between a population and a sample.

### Practical work
- Calculated the statistics of a marks dataset using Pandas and NumPy and checked them manually on a small example.
- Plotted a histogram to check whether the data looks normally distributed.

### Example code
```python
import numpy as np

x = df["Hours"]
y = df["Marks"]
print("mean:", x.mean(), "std:", x.std())
print("correlation:", np.corrcoef(x, y)[0, 1])
```

### Key takeaway
> Statistics gives the language to describe data, and many ML metrics are built from the same ideas.

---

## Day 17 - 16/07/2026 (Thursday)
**Topic: Feature scaling and encoding**

### What I learned
- Learned why features with different ranges need scaling for many algorithms.
- Studied standardization (StandardScaler) and normalization (MinMaxScaler).
- Learned label encoding and one-hot encoding to convert categories into numbers.

### Practical work
- Applied StandardScaler and MinMaxScaler on a practice dataset and compared the results.
- Converted a categorical column using get_dummies.

### Example code
```python
from sklearn.preprocessing import StandardScaler, MinMaxScaler
import pandas as pd

scaled = StandardScaler().fit_transform(df[["Hours", "Marks"]])
minmax = MinMaxScaler().fit_transform(df[["Hours", "Marks"]])
print(scaled[:3])
print(pd.get_dummies(pd.Series(["low", "high", "low"])))
```

### Key takeaway
> Models work with numbers only, so text categories must be encoded and large ranges should be scaled.

---

## Day 18 - 17/07/2026 (Friday)
**Topic: EDA assignment and revision**

### What I learned
- Revised NumPy, Pandas, visualization, statistics and preprocessing.
- Learned how to present EDA findings clearly: question, method, plot and conclusion.
- Discussed doubts about the earlier topics with the mentor.

### Practical work
- Completed an end-to-end EDA assignment: loading, cleaning, plotting and writing the conclusions.
- Uploaded the notebook to the GitHub repository.

### Key takeaway
> A good analysis does not stop at charts - it explains what the charts mean.

---

**Weekend (18/07/2026 - 19/07/2026):** No training. Used the time to revise the notes and practise the code of the week.

---
[Previous: Week 3](week-03.md) | [Back to main README](README.md) | [Next: Week 5](week-05.md)
