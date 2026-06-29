# Root-Finding-and-Numerical-Integration

An interactive Python implementation of core numerical methods for root-finding and numerical integration. [cite_start]This repository showcases structural implementations of classical mathematical algorithms alongside comparative performance analytics against standard libraries like SciPy[cite: 4, 6].

## 📌 Project Overview

This project is divided into two primary analytical tasks:
1. [cite_start]**Task 1: Root-Finding Methods** – Implementing and comparing bracketing and open methods to locate accurate roots of polynomial functions[cite: 6, 23].
2. [cite_start]**Task 2: Numerical Integration (Area Under Curve)** – Implementing and evaluating deterministic approximation techniques against exact analytical solutions.

---

## 🚀 Implemented Algorithms

### 1. Root-Finding (Task 1)
* [cite_start]**Bisection Method (`BisectionMethod.py`)**: A reliable bracketing method utilizing interval halving based on intermediate value theorem sign changes.
* [cite_start]**Newton-Raphson Method (`NewtonMethod.py`)**: A rapidly converging open method that leverages first-order derivative (gradient) evaluations.
* [cite_start]**Validation**: Both methods are strictly benchmarked against `scipy.optimize.root` for precision verification[cite: 4, 8].

**Functions Analyzed:**
* [cite_start]$f(x) = x^2 - x - 1$ [cite: 3]
* [cite_start]$f(x) = x^3 - x^2 - 2x + 1$ [cite: 3]

### 2. Numerical Integration (Task 2)
* [cite_start]**Midpoint Approximation Rule (`MidpointApproxMethod.py`)**: Evaluates subinterval midpoints to construct Riemann sum rectangular areas.
* [cite_start]**Trapezoidal Rule (`TrapezoidalApproxMethod.py`)**: Approximates the definite integral by partitioning regions into linear trapezoids.
* [cite_start]**Performance Analysis**: Evaluated across multiple subinterval partitions ($N = 10, 30, 50, 100, 500$) to observe absolute error decay profiles[cite: 14].

**Functions & Intervals Analyzed:**
* [cite_start]$f(x) = \frac{x}{x^2 + 1}$ over $[0, 5]$ [cite: 11]
* [cite_start]$f(x) = e^x$ over $[0, 5]$ [cite: 12]

---

## 📊 Key Findings Summary

### Root-Finding Insights
* [cite_start]**Convergence Speed**: The Newton-Raphson method demonstrated vastly superior efficiency, locating roots within $3$ to $7$ iterations compared to the $17$ to $21$ iterations required by the Bisection method[cite: 7].
* **Trade-off**: While Newton-Raphson scales efficiently, it requires an accurate initial guess and derivative information; [cite_start]Bisection remains slower but strictly reliable[cite: 9].

### Integration Insights
* [cite_start]**Error Rate**: The Midpoint Approximation consistently outperformed the Trapezoidal Rule, yielding approximately half the absolute error for identical subinterval counts ($N$)[cite: 20].
* [cite_start]**Step Scaling**: As partitions ($N$) scaled from $10 \rightarrow 500$, absolute errors asymptotically approached $0$, confirming standard theoretical convergence properties[cite: 17].

---

## 🛠️ Requirements & Installation

Ensure you have a Python environment setup with the following standard engineering libraries installed:

```bash
pip install numpy scipy matplotlib
