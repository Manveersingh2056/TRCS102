# Week 1: Orientation, Python basics and control flow

**Dates:** 24/06/2026 to 28/06/2026  
**Training:** AI/ML at Novem Controls, Mohali

## Week summary
The first week was about settling in and building the base. After the orientation, the focus was on Python: variables, data types, operators and control flow. Small programs such as factorial, prime numbers and patterns helped to build logic.

## Topics this week

| Day | Date | Topic |
|---|---|---|
| 1 | 24/06/2026 (Wed) | Orientation and introduction to AI/ML |
| 2 | 25/06/2026 (Thu) | Python basics |
| 3 | 26/06/2026 (Fri) | Python control flow |

---

## Day 1 - 24/06/2026 (Wednesday)
**Topic: Orientation and introduction to AI/ML**

### What I learned
- Attended the orientation session at Novem Controls, Mohali and met the mentor and the training team.
- Understood the training plan, daily timings, assignment rules and the final project requirement.
- Learned the difference between Artificial Intelligence (machines that imitate human intelligence), Machine Learning (systems that learn from data) and Deep Learning (neural networks with many layers).
- Studied real-life applications: spam filtering, recommendation systems, face recognition, chatbots, price prediction and medical image analysis.

### Practical work
- Installed Python, Anaconda, Jupyter Notebook and VS Code.
- Checked the installation from the terminal and ran the first Jupyter notebook.

### Example code
```bash
python --version
pip --version
jupyter notebook
```

### Key takeaway
> AI is the big field, Machine Learning is a way of achieving it, and every ML model needs good data and a clear problem statement.

---

## Day 2 - 25/06/2026 (Thursday)
**Topic: Python basics**

### What I learned
- Studied variables, naming rules, data types (int, float, str, bool) and type conversion.
- Learned arithmetic, comparison, logical and assignment operators.
- Learned input and output using input() and print(), and formatted output using f-strings.

### Practical work
- Wrote programs for a simple calculator, simple interest and swapping two numbers.
- Practised converting user input from string to numbers.

### Example code
```python
name = "Student"
hours = float(input("Hours studied: "))
print(f"{name} studied for {hours} hours")

principal, rate, time = 10000, 5, 2
print("Simple interest =", principal * rate * time / 100)
```

### Key takeaway
> input() always returns a string, so it must be converted before doing calculations.

---

## Day 3 - 26/06/2026 (Friday)
**Topic: Python control flow**

### What I learned
- Learned if, elif and else statements and nested conditions.
- Studied for and while loops, range(), break, continue and pass.
- Understood that Python uses indentation to define blocks and noted the common IndentationError.

### Practical work
- Solved problems on factorial, Fibonacci series, prime numbers, palindrome and star patterns.
- Found and corrected indentation and logic errors in sample code.

### Example code
```python
def is_prime(n):
    if n < 2:
        return False
    for i in range(2, int(n ** 0.5) + 1):
        if n % i == 0:
            return False
    return True

print([n for n in range(1, 30) if is_prime(n)])
```

### Key takeaway
> Breaking a problem into small steps and testing each step makes loops much easier to write.

---

**Weekend (27/06/2026 - 28/06/2026):** No training. Used the time to revise the notes and practise the code of the week.

---
[Back to main README](README.md) | [Next: Week 2](week-02.md)
