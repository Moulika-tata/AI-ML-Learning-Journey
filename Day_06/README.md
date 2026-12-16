# Prime Numbers in Python

## 🎯 Learning Overview

This notebook focuses on understanding prime numbers and implementing prime-number programs using Python.

### Learning Objectives

- Understand factors and prime numbers.
- Learn how to use the modulo (`%`) operator.
- Identify prime and composite numbers.
- Implement a basic prime number checker.
- Optimize prime checking using square roots.
- Understand `break`, `continue`, and `for...else`.
- Generate prime numbers within a range.
- Count and calculate the sum of prime numbers.
- Find the next prime number using a `while` loop.

---

## 🔢 1. Understanding Prime Numbers

A prime number is a number greater than 1 that has exactly two factors: 1 and itself.

**Examples:**
- 2 – Prime
- 3 – Prime
- 5 – Prime
- 7 – Prime
- 9 – Not Prime

**Important points:**
- 1 is neither prime nor composite.
- 2 is the smallest prime number.
- 2 is the only even prime number.

---

## 🧮 2. Modulo Operator

Learned how the modulo (`%`) operator returns the remainder after division.

Examples:
- `10 % 2` → 0
- `10 % 3` → 1
- `15 % 3` → 0

The modulo operator is useful for checking whether a number is divisible by another number.

---

## 🐍 3. Prime Number Checker

Implemented a Python program to:

1. Take a number as input.
2. Check whether the number is less than or equal to 1.
3. Check divisibility using a loop.
4. Identify whether the number is prime or not prime.

### Optimized Prime Checking

Learned to improve prime checking by checking divisors only up to the square root of the number.

**Formula:**

`int(number ** 0.5) + 1`

This reduces unnecessary iterations and improves efficiency.

---

## 🔁 4. Break and Continue

| Concept | Purpose |
|---|---|
| `break` | Stops the loop immediately |
| `continue` | Skips the current iteration and moves to the next one |

Practiced both statements with Python `for` loops.

---

## 🔍 5. For...Else in Python

Learned how the `else` block works with a `for` loop.

- The `else` block executes when the loop finishes normally.
- If `break` executes, the loop's `else` block is skipped.
- Used this concept to implement prime-number checking.

---

## 📊 6. Prime Numbers Within a Range

Used nested loops to find prime numbers between 1 and a given number.

**Practical exercise:** Printed all prime numbers between 1 and 50.

Also practiced:
- Counting prime numbers within a range.
- Calculating the sum of prime numbers.

---

## 🔄 7. Finding the Next Prime Number

Implemented a program using a `while` loop to find the next prime number after a given input.

The program:
1. Takes a number from the user.
2. Initializes the next candidate number.
3. Checks whether the candidate is prime.
4. Moves to the next candidate if it is not prime.
5. Prints the next prime number.

**Example:**

Input: `34`

Output: `Next prime: 37`

---

## 📝 Practice Exercises

1. Check whether a number is prime.
2. Print all prime numbers between 1 and 100.
3. Count prime numbers between 1 and 100.
4. Calculate the sum of prime numbers between 1 and 50.
5. Find the next prime number after a user-entered number.

---

## 🔑 Key Learnings

- Understood prime numbers and their factors.
- Practiced the modulo operator for divisibility checks.
- Implemented basic and optimized prime-number algorithms.
- Improved loop control using `break` and `continue`.
- Understood Python's `for...else` statement.
- Practiced nested loops and mathematical problem-solving.
- Used counters and accumulators to count and sum prime numbers.
- Applied `while` loops to find the next prime number.

---

## 📂 Repository File

| Notebook | Description |
|---|---|
| `Day_06_prime_numbers.ipynb` | Prime numbers, optimized checking, loops, and practice exercises |

---

## 🚀 Learning Status

**Topics covered:** Prime Numbers, Modulo Operator, Loop Control, `for...else`, and Prime Number Algorithms.

Continuing to strengthen Python fundamentals, logical thinking, and problem-solving skills as I work toward becoming an AI/ML Engineer.

**Learn. Practice. Build. Grow.** 🚀

#Python #PrimeNumbers #ProblemSolving #Programming #DSA #AI #MachineLearning
