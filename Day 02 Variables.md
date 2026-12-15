# Day 02 — Variables and Built-in Functions
### Identifier Rules, Reference Binding, Multiple Assignment, Type Casting, and Built-in Functions

> **Navigation:** [← Day 01 Introduction](./Day%2001%20Introduction.md) | [Repository Home](./README.md) | [Day 03 Operators →](./Day%2003%20Operators.md)

> **Educational Adaptation Notice:** Adapted from Asabeneh Yetayeh's *30 Days of Python* (Second Edition, July 2021 — https://github.com/Asabeneh/30-Days-Of-Python/tree/master) for **Python 3.11+**, expanded with architectural diagrams, reference tables, step-by-step runnable tutorials, troubleshooting guides, graded exercises with solutions, and self-check quizzes.

---

## 1. Chapter Overview & Learning Objectives

Variables are symbolic names attached to objects stored in memory. Unlike statically typed languages where variables are fixed-size boxes, Python variables act as labels pointing to dynamically typed objects. Writing clear snake_case variable names and mastering Python's built-in inspection and conversion functions prevents silent type bugs.

### Learning Objectives
* Follow PEP 8 identifier rules (snake_case) and avoid reserved keywords (checked via keyword.kwlist).
* Bind single and multiple variables in parallel and swap variables idiomatically without temporary buffers.
* Use core built-in functions: print(), len(), type(), int(), float(), str(), list(), input(), min(), max(), sum(), round(), and abs().
* Build safe numeric conversion helpers that handle user input cleanly.

---

## 2. Visual Architecture & Concept Diagrams

### Figure 2.1 — Python Object Reference & Rebinding Model
```text
+-----------------------------------------------------------------------------+
|                    PYTHON VARIABLE REFERENCE BINDING                        |
+-----------------------------------------------------------------------------+
|  Step 1: age = 42                                                           |
|          [ age ]  -------------------->  [ int object: 42 ]                 |
|                                                                             |
|  Step 2: age = 43   (Rebinding creates/points to new int object)            |
|          [ age ]  -------------------->  [ int object: 43 ]                 |
|                                          [ int object: 42 ] (unreferenced)  |
+-----------------------------------------------------------------------------+
```

### Figure 2.2 — Explicit Type Conversion (Casting) Pipeline
```text
+-----------------------------------------------------------------------------+
|                    SAFE TYPE CASTING PIPELINE                               |
+-----------------------------------------------------------------------------+
|  Raw Input ("30.5")  --->  float("30.5")  --->  30.5 (float)                |
|                                                   |                         |
|                                                   v                         |
|                                              int(30.5)  --->  30 (int)      |
+-----------------------------------------------------------------------------+
```

---

## 3. Structured Reference Tables

### Table 2.1 — PEP 8 Identifier Naming Rules & Conventions
| Rule / Convention | Valid Examples | Invalid Examples | Reason |
| :--- | :--- | :--- | :--- |
| Start with letter or `_` | `age`, `_temp`, `user_id` | `1st_user`, `2026_year` | Identifiers cannot begin with a digit |
| Letters, digits, `_` only | `total_cases_2026` | `total-cases`, `user@id` | Hyphens and special symbols are syntax errors |
| Avoid Python keywords | `class_name`, `from_date` | `class`, `from`, `for`, `def` | Reserved keywords cannot be variable names |
| Use `snake_case` | `first_name`, `mean_age` | `FirstName`, `firstName` | PEP 8 standard for variables and functions |

### Table 2.2 — Essential Python Built-in Functions
| Function | Signature | Example | Output |
| :--- | :--- | :--- | :--- |
| `len()` | `len(s)` | `len("Nay Pyi Taw")` | `11` |
| `type()` | `type(obj)` | `type([1, 2, 3])` | `<class 'list'>` |
| `int()` | `int(x, base=10)` | `int("101", 2)` | `5` |
| `float()` | `float(x)` | `float("3.58")` | `3.58` |
| `str()` | `str(obj)` | `str(99.5)` | `'99.5'` |
| `round()` | `round(number, ndigits)` | `round(3.14159, 2)` | `3.14` |
| `min()` / `max()` | `min(iterable)` | `max([12, 45, 23])` | `45` |
| `sum()` | `sum(iterable, start=0)` | `sum([10, 20, 30])` | `60` |

---

## 4. Complete Runnable Python 3.11+ Tutorials & Walkthroughs

### Example 2.1 — Variable Declaration, Parallel Assignment, and Swapping
```python
import keyword

first_name = "Soe"
last_name = "Htet Aung"
country = "Myanmar"
city = "Nay Pyi Taw"
age = 43
is_married = True
skills = ["Python", "R", "Epidemiology", "GIS"]

x, y, z = 100, 200, 300
x, y = y, x

print("Full Name:", first_name, last_name)
print("Swapped x and y:", x, y)
print("Total reserved Python keywords:", len(keyword.kwlist))
```

**Expected Output:**
```text
Full Name: Soe Htet Aung
Swapped x and y: 200 100
Total reserved Python keywords: 35
```

**Walkthrough & Explanation:** Python evaluates the right-hand side tuple `(y, x)` before unpacking into `x, y`, making variable swapping clean and atomic.

### Example 2.2 — Circle Geometry and Arithmetic Operations
```python
import math

num_one, num_two = 5, 4
radius = 30.0
area_of_circle = math.pi * (radius ** 2)
circum_of_circle = 2 * math.pi * radius

print(f"Sum={num_one+num_two}, Diff={num_one-num_two}, Prod={num_one*num_two}, Div={num_one/num_two}")
print(f"Circle (r={radius}m) -> Area: {area_of_circle:.2f} m^2 | Circumference: {circum_of_circle:.2f} m")
```

**Expected Output:**
```text
Sum=9, Diff=1, Prod=20, Div=1.25
Circle (r=30.0m) -> Area: 2827.43 m^2 | Circumference: 188.50 m
```

**Walkthrough & Explanation:** Using `math.pi` provides full double-precision accuracy rather than a truncated `3.14` approximation.

### Example 2.3 — Safe Type Casting and String-to-List Conversion
```python
raw_age = "43"
raw_gpa = "3.58"
language = "Python"

print("Age next year:", int(raw_age) + 1)
print("GPA float vs truncated int:", float(raw_gpa), "vs", int(float(raw_gpa)))
print("Characters list:", list(language))
```

**Expected Output:**
```text
Age next year: 44
GPA float vs truncated int: 3.58 vs 3
Characters list: ['P', 'y', 't', 'h', 'o', 'n']
```

**Walkthrough & Explanation:** Notice that `int(3.58)` truncates the decimal portion toward zero, producing `3` rather than rounding to `4`.

---

## 5. Common Mistakes & Troubleshooting

| Mistake | Why It Happens | Correct Approach |
| :--- | :--- | :--- |
| Shadowing built-ins (`str = "hello"`, `list = [1, 2]`) | Replaces the built-in constructor in the current scope | Use specific names like `greeting_str` or `numbers_list` |
| Calling `int("3.14")` directly | `int()` rejects decimal points inside string literals (`ValueError`) | Convert to float first: `int(float("3.14"))` |

---

## 6. Graded Exercises & Complete Solutions

#### Level 1 & 2 Exercises
1. Declare `first_name`, `last_name`, `country`, `city`, `age`, and print their types and lengths.
2. Compute the area and circumference of a circle with radius `30`.

#### Complete Solutions
```python
import math

def compute_circle(radius_input: str) -> tuple[float, float]:
    r = float(radius_input)
    return round(math.pi * r ** 2, 2), round(2 * math.pi * r, 2)

print("Circle (r=30):", compute_circle("30"))
```

---

## 7. Quick Self-Check Quiz

1. **Which variable name follows PEP 8 conventions?**  
   A) `userAge`  B) `User_Age`  C) `user_age`  D) `2user_age`  
   *Answer: **C** (`snake_case` is the standard PEP 8 style for Python variables).*
2. **What does `int(float("9.8"))` evaluate to?**  
   A) `10`  B) `9`  C) `9.8`  D) `ValueError`  
   *Answer: **B** (`float("9.8")` produces `9.8`, and `int(9.8)` truncates the decimal to `9`).*

---

## 8. Attribution & References

* **Original Curriculum:** *30 Days of Python* (Second Edition, July 2021) by Asabeneh Yetayeh — https://github.com/Asabeneh/30-Days-Of-Python/tree/master
* **Official Python 3 Documentation:** https://docs.python.org/3/
* **Chapter File:** `Day 02 Variables.md`
