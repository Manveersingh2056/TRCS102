# Week 7: Web app integration, testing, deployment on Render and final demo

**Dates:** 03/08/2026 to 06/08/2026  
**Training:** AI/ML at Novem Controls, Mohali

## Week summary
The last (short) week was about finishing the project: connecting the model to the Streamlit app, testing, deploying on Render and giving the final demo to the mentor.

## Topics this week

| Day | Date | Topic |
|---|---|---|
| 29 | 03/08/2026 (Mon) | Project: integrating the model with the web app |
| 30 | 04/08/2026 (Tue) | Testing and deployment preparation |
| 31 | 05/08/2026 (Wed) | Deployment on Render |
| 32 | 06/08/2026 (Thu) | Final documentation and demo |

---

## Day 29 - 03/08/2026 (Monday)
**Topic: Project: integrating the model with the web app**

### What I learned
- Connected the trained Linear Regression model with the Streamlit interface.
- Used caching (st.cache_resource) so that the model is not trained again on every click.
- Added input limits so that negative and out-of-range values are not accepted.

### Practical work
- Displayed the predicted marks with st.success after the Predict button is pressed.
- Checked the app with different inputs.

### Example code
```python
@st.cache_resource
def train_model():
    df = pd.read_csv("student_data.csv").dropna()
    return LinearRegression().fit(df[["Hours"]], df["Marks"])

model = train_model()
if st.button("Predict"):
    marks = model.predict([[hours]])[0]
    st.success(f"Predicted marks: {marks:.2f}")
```

### Key takeaway
> Caching the trained model keeps the app fast.

---

## Day 30 - 04/08/2026 (Tuesday)
**Topic: Testing and deployment preparation**

### What I learned
- Learned black box testing and wrote test cases for the application.
- Studied what a requirements.txt file is and why deployment platforms need it.
- Reviewed the project folder structure before pushing it to GitHub.

### Practical work
- Tested the app with valid, decimal, zero, maximum, negative and non-numeric input and fixed the errors found.
- Created requirements.txt and pushed the project code to GitHub.

### Example code
```text
streamlit
pandas
scikit-learn
numpy
```

### Key takeaway
> Testing with unusual input before deployment saves a lot of trouble later.

---

## Day 31 - 05/08/2026 (Wednesday)
**Topic: Deployment on Render**

### What I learned
- Learned the steps for deploying a Streamlit app on Render from a GitHub repository.
- Understood the build command (install the libraries) and the start command (run the app on the port given by Render).
- Learned that free instances may take a short time to wake up after being idle.

### Practical work
- Deployed the Student Marks Prediction application on Render.
- Solved a library version problem that appeared during the first build.
- Tested the live application: https://student-marks-prediction-d99y.onrender.com

### Example code
```bash
# Build command
pip install -r requirements.txt

# Start command
streamlit run app.py --server.port $PORT --server.address 0.0.0.0
```

### Key takeaway
> Deployment turns a project on one computer into something anyone can open from a link.

---

## Day 32 - 06/08/2026 (Thursday)
**Topic: Final documentation and demo**

### What I learned
- Learned how to explain a project in a demo: problem, data, model, interface and result.
- Received feedback from the mentor about possible improvements, such as adding more features and more data.
- Reviewed everything learned during the training.

### Practical work
- Gave a demo of the Student Marks Prediction project to the mentor.
- Prepared the project documentation, the README of the repository and the training report.

### Key takeaway
> The training covered the full path from Python basics to a deployed Machine Learning application.

---

---
[Previous: Week 6](week-06.md) | [Back to main README](README.md)
