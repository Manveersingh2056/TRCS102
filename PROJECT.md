# Student Marks Prediction

**Live demo:** https://student-marks-prediction-d99y.onrender.com

## Overview
The Student Marks Prediction project is a Machine Learning based web application developed using Python and Streamlit. Its main purpose is to predict a student's marks based on the number of hours the student studies.

The project uses the Linear Regression algorithm to analyse the relationship between study hours and marks. A student enters the number of study hours and the application predicts the expected marks using the trained model.

The application provides a simple and user-friendly interface where users can enter study hours and view the predicted marks instantly. It helps students understand the importance of study time and encourages better study habits.

## Features
- Simple interface with one input and one button
- Instant prediction of marks from study hours
- Input validation for negative and invalid values
- Light-weight model that trains in a fraction of a second

## Technologies used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas, NumPy | Data handling and numerical work |
| scikit-learn | Linear Regression model and evaluation metrics |
| Matplotlib | Plotting data and the regression line |
| Streamlit | Web interface |
| Render | Hosting the live application |

## How it works
1. The dataset (study hours and marks) is loaded from a CSV file.
2. The data is cleaned and split into training and testing sets.
3. A Linear Regression model is trained: marks = slope x hours + intercept.
4. The user enters the study hours in the Streamlit app.
5. The model predicts the marks and the result is displayed.

## Run it on your computer
Copy the project files (for example `app.py`, `student_data.csv` and `requirements.txt`) into this folder, then run:

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Future improvements
- Use more features such as attendance, previous marks and sleep hours
- Compare other algorithms (Polynomial Regression, Random Forest)
- Train on a larger real dataset
- Show a graph of the regression line in the app
