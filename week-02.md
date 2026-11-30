# Week 2: Python data structures, functions, file handling, Git and GitHub

**Dates:** 29/06/2026 to 05/07/2026  
**Training:** AI/ML at Novem Controls, Mohali

## Week summary
This week covered the rest of core Python - data structures, functions, modules, exception handling, file handling and the basics of OOP - followed by Git and GitHub. The week ended with a revision and a mini test.

## Topics this week

| Day | Date | Topic |
|---|---|---|
| 4 | 29/06/2026 (Mon) | Python data structures |
| 5 | 30/06/2026 (Tue) | Functions, modules and exception handling |
| 6 | 01/07/2026 (Wed) | File handling and introduction to OOP |
| 7 | 02/07/2026 (Thu) | Git and GitHub |
| 8 | 03/07/2026 (Fri) | Python revision and mini test |

---

## Day 4 - 29/06/2026 (Monday)
**Topic: Python data structures**

### What I learned
- Studied lists, tuples, sets and dictionaries, their properties and common methods.
- Learned the difference between mutable (list, dict, set) and immutable (tuple, str) types.
- Learned list comprehension and dictionary comprehension for writing short code.

### Practical work
- Practised problems on searching, sorting, removing duplicates and counting the frequency of elements.
- Created a dictionary to store student names and marks.

### Example code
```python
marks = {"Amit": 72, "Riya": 85, "Karan": 64}
top = max(marks, key=marks.get)
print("Topper:", top)

squares = [x * x for x in range(1, 11) if x % 2 == 0]
print(squares)
```

### Key takeaway
> Choosing the right data structure makes the code shorter and faster.

---

## Day 5 - 30/06/2026 (Tuesday)
**Topic: Functions, modules and exception handling**

### What I learned
- Learned to define functions with parameters, default arguments, keyword arguments and return values.
- Studied lambda functions, scope of variables and recursion.
- Learned to import built-in modules (math, random, datetime) and create a simple module of our own.
- Studied exception handling with try, except, else and finally.

### Practical work
- Wrote a grade calculator function and a safe division program that handles ZeroDivisionError.
- Created a module with helper functions and imported it in another file.

### Example code
```python
def grade(marks):
    if marks >= 90:
        return "A+"
    elif marks >= 75:
        return "A"
    elif marks >= 60:
        return "B"
    return "C"

try:
    m = int(input("Marks: "))
    print(grade(m))
except ValueError:
    print("Please enter a number")
```

### Key takeaway
> Functions remove repeated code, and exception handling stops a program from crashing on bad input.

---

## Day 6 - 01/07/2026 (Wednesday)
**Topic: File handling and introduction to OOP**

### What I learned
- Learned to open, read, write and append text files using the with statement.
- Learned to read and write CSV files using the csv module.
- Studied the basics of Object Oriented Programming: classes, objects, constructors (__init__) and methods.

### Practical work
- Created a Student class with name, roll number and marks and printed the result of several students.
- Saved student records into a CSV file and read them back.

### Example code
```python
class Student:
    def __init__(self, name, marks):
        self.name = name
        self.marks = marks

    def show(self):
        print(self.name, "scored", self.marks)

Student("Riya", 85).show()
```

### Key takeaway
> Classes bundle data and the functions that use that data, which keeps bigger programs organised.

---

## Day 7 - 02/07/2026 (Thursday)
**Topic: Git and GitHub**

### What I learned
- Learned the idea of version control and why developers use Git.
- Studied repository, commit, branch, merge, clone, push and pull.
- Learned the difference between Git (the tool) and GitHub (the hosting website).

### Practical work
- Created a GitHub account and a repository for this training diary.
- Practised git init, add, commit, branch and push from the command line.
- Wrote a README.md file using Markdown.

### Example code
```bash
git init
git add .
git commit -m "Add Day 7 diary entry"
git branch -M main
git remote add origin <repository-url>
git push -u origin main
```

### Key takeaway
> Frequent small commits with clear messages make it easy to track and undo changes.

---

## Day 8 - 03/07/2026 (Friday)
**Topic: Python revision and mini test**

### What I learned
- Revised variables, loops, data structures, functions, files and OOP.
- Discussed the common mistakes in the previous week's assignments with the mentor.
- Learned some good practices: meaningful names, comments, small functions and testing with sample inputs.

### Practical work
- Gave a mini test on Python fundamentals.
- Completed the weekly practice assignment and uploaded the solutions to GitHub.

### Key takeaway
> Regular revision and solving problems without looking at the solution are the best way to remember syntax.

---

**Weekend (04/07/2026 - 05/07/2026):** No training. Used the time to revise the notes and practise the code of the week.

---
[Previous: Week 1](week-01.md) | [Back to main README](README.md) | [Next: Week 3](week-03.md)
