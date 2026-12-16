# Day 05 — Python OOP, While Loops & Pandas Data Cleaning

## 🎯 Learning Overview

This section documents my learning and practical coding exercises in three areas:

1. Object-Oriented Programming (OOP) — Abstraction
2. Python Programming — While Loops
3. Data Analysis — Pandas Data Cleaning

---

## 🧩 Part 1: OOP — Abstraction

### Topics Covered

- Understanding Abstraction in OOP
- Real-world example of Abstraction using an ATM
- Benefits of Abstraction
- Abstract Classes
- Abstract Methods
- Python `abc` module
- `ABC` class
- `@abstractmethod` decorator
- Abstraction with Inheritance

### Practical Examples

- ATM withdrawal system
- Vehicle abstraction using Car and Bike classes
- Animal abstraction using Dog and Cat classes
- Payment abstraction using Credit Card and UPI
- Employee salary calculation using abstract classes

### Key Concepts

| Concept | Description |
|---|---|
| Abstraction | Hides implementation details and shows essential features |
| Abstract Class | Provides a blueprint for child classes |
| Abstract Method | Defines a method that child classes must implement |
| `ABC` | Used to create abstract base classes |
| `@abstractmethod` | Declares an abstract method |

---

## 🔁 Part 2: Python While Loops

### Topics Covered

- Understanding `while` loops
- While loop syntax and execution
- Counter updates using `+=`, `-=`, and `*=`
- Understanding infinite loops
- Preventing infinite loops
- Using `break` to control loop execution

### Practical Coding Exercises

- Printing the multiplication table of 5
- Finding the largest digit in a number
- Checking whether a number is a palindrome

### Key Concepts

| Concept | Purpose |
|---|---|
| `while` | Repeats code while a condition is true |
| `+=` | Increases a variable |
| `-=` | Decreases a variable |
| `*=` | Multiplies a variable |
| `break` | Stops loop execution |
| `%` | Extracts the last digit |
| `//` | Removes the last digit |

---

## 🐼 Part 3: Pandas Data Cleaning

### Topics Covered

1. Identifying missing values
2. Detecting missing values using `isnull()`
3. Counting missing values using `isnull().sum()`
4. Filling missing values using `fillna()`
5. Removing missing values using `dropna()`
6. Detecting duplicate records using `duplicated()`
7. Removing duplicates using `drop_duplicates()`
8. Converting data types using `astype()`
9. Renaming columns using `rename()`
10. Converting values into numeric types using `pd.to_numeric()`

### Practical Data Cleaning Exercise

Worked with a messy dataset containing:

- Missing values in Age and Salary
- Duplicate student records
- Incorrect data types
- Column names that needed improvement

### Data Cleaning Steps

1. Identified missing values using `isnull().sum()`.
2. Converted Age and Salary using `pd.to_numeric()`.
3. Filled missing values using column averages.
4. Removed duplicate records using `drop_duplicates()`.
5. Checked data types using `dtypes`.
6. Renamed columns using `rename()`.
7. Verified the cleaned dataset.

### Final Dataset Verification

| Verification | Result |
|---|---:|
| Missing values | 0 |
| Duplicate records | 0 |
| Final rows | 4 |
| Final columns | 3 |

**Final dataset shape:** `(4, 3)`

---

## 📝 Practice & Assessment

### OOP — Abstraction
- Practiced abstract classes and abstract methods.
- Implemented abstraction using real-world examples.
- Practiced inheritance with abstract classes.

### Python While Loops
- Practiced multiplication tables.
- Solved largest-digit problems.
- Implemented palindrome checking.

### Pandas Data Cleaning

Completed five practical tasks:

1. Find missing values.
2. Fill missing values.
3. Remove duplicate records.
4. Convert column data types.
5. Rename columns.

**Pandas assessment result: 5/5 tasks completed.** ✅

---

## 🔑 Key Learnings

- Understood how Abstraction works in Object-Oriented Programming.
- Learned to create abstract classes and abstract methods.
- Practiced inheritance using abstraction.
- Improved Python loop logic and problem-solving.
- Learned how to identify and handle missing values.
- Understood how to detect and remove duplicate records.
- Practiced data type conversion and column renaming.
- Learned the importance of cleaning datasets before analysis and Machine Learning.

---

## 📂 Repository Files

| Notebook | Description |
|---|---|
| `Day_05_abstraction.ipynb` | OOP Abstraction concepts and practical examples |
| `Day_05_whileloops.ipynb` | Python While Loops and coding exercises |
| `day_05_Pandas_Data_Cleaning.ipynb` | Pandas data cleaning concepts and exercises |

---

## 🚀 Learning Status

**Completed — OOP Abstraction, Python While Loops & Pandas Data Cleaning.** ✅

Continuing to strengthen my Python programming, problem-solving, and data analysis foundations as I work toward becoming an AI/ML Engineer.

**Learn. Practice. Build. Grow.** 🚀

#Python #OOP #Abstraction #Pandas #DataCleaning #DataAnalysis #MachineLearning #AI
