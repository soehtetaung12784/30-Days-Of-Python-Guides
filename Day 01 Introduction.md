# Day 01 — Introduction to Python
### Environment Setup, Execution Models, Syntax Foundations, Built-in Data Types, and Coordinate Geometry

> **Navigation:** Start of Course | [Repository Home](./README.md) | [Day 02 Variables →](./Day%2002%20Variables.md)

> **Educational Adaptation Notice:** Adapted from Asabeneh Yetayeh's *30 Days of Python* (Second Edition, July 2021 — https://github.com/Asabeneh/30-Days-Of-Python/tree/master) for **Python 3.11+**, expanded with architectural diagrams, reference tables, step-by-step runnable tutorials, troubleshooting guides, graded exercises with solutions, and self-check quizzes.

---

## 1. Chapter Overview & Learning Objectives

Python is a high-level, interpreted, dynamically typed programming language created by Guido van Rossum and first released in 1991. Its clean, English-like syntax eliminates boilerplate punctuation, allowing beginners and researchers to focus on problem-solving rather than low-level memory management. Across data science, epidemiology, web engineering, automation, and artificial intelligence, Python serves as the universal glue language.

### Learning Objectives
* Verify Python 3.11+ installation and distinguish interactive REPL execution from standalone .py script execution.
* Write single-line (#) and multi-line docstrings/comments and understand Python's indentation rules.
* Execute all seven core arithmetic operators (+, -, *, /, %, //, **) and inspect operator precedence.
* Classify values across Python's built-in data types (int, float, complex, str, bool, list, tuple, set, dict) using type() and isinstance().
* Compute Euclidean and Manhattan distances between two coordinate points in Python.

---

## 2. Visual Architecture & Concept Diagrams

### Figure 1.1 — CPython Execution Pipeline (Source Code to Output)
```text
+-----------------------------------------------------------------------------+
|                    CPYTHON EXECUTION PIPELINE                               |
+-----------------------------------------------------------------------------+
|  [ hello.py ]  --->  [ Lexical Parser ]  --->  [ Bytecode Compiler (.pyc) ] |
|  Source Text          Checks syntax &           Translates to Python VM     |
|                       indentation               instructions                |
|                                                        |                    |
|                                                        v                    |
|  [ Terminal Output ]  <---  [ Python Virtual Machine (PVM) ]                |
|  Displays print()            Executes bytecode line by line                 |
+-----------------------------------------------------------------------------+
```

### Figure 1.2 — Taxonomy of Python Built-in Data Types
```text
+-----------------------------------------------------------------------------+
|                    PYTHON BUILT-IN DATA TYPES                               |
+-----------------------------------------------------------------------------+
|                         +---> int     (42, -7, 2026)                        |
|         +--> Numeric ---+---> float   (3.14159, 98.6)                       |
|         |               +---> complex (2 + 3j)                              |
|         |                                                                   |
|         +--> Text ----------> str     ("Nay Pyi Taw", 'Python')             |
|         |                                                                   |
|  Types -+--> Boolean -------> bool    (True, False)                         |
|         |                                                                   |
|         |               +---> list    ([10, 20, 30]   - Ordered, Mutable)   |
|         +--> Sequence --+---> tuple   ((19.7, 96.1)   - Ordered, Immutable) |
|         |               +---> range   (range(0, 10)   - Lazy Sequence)      |
|         |                                                                   |
|         +--> Set/Map ---+---> set     ({"A", "B"}     - Unique, Unordered)  |
|                         +---> dict    ({"id": "P001"} - Key-Value Mapping)  |
+-----------------------------------------------------------------------------+
```

---

## 3. Structured Reference Tables

### Table 1.1 — Core Python Arithmetic Operators
| Operator | Name | Example | Result | Explanation |
| :---: | :--- | :--- | :--- | :--- |
| `+` | Addition | `15 + 4` | `19` | Adds two numeric operands |
| `-` | Subtraction | `15 - 4` | `11` | Subtracts right operand from left |
| `*` | Multiplication | `15 * 4` | `60` | Multiplies two numeric operands |
| `/` | True Division | `15 / 4` | `3.75` | Always returns a floating-point quotient |
| `//` | Floor Division | `15 // 4` | `3` | Returns quotient rounded down toward negative infinity |
| `%` | Modulus | `15 % 4` | `3` | Returns remainder after integer division |
| `**` | Exponentiation | `2 ** 5` | `32` | Raises left operand to the power of right |

### Table 1.2 — Interactive Shell (REPL) vs. Script File (.py)
| Dimension | Interactive Shell (REPL) | Python Script File (`main.py`) |
| :--- | :--- | :--- |
| **How to launch** | Type `python` or `python3` in terminal | Type `python main.py` in terminal |
| **Prompt indicator** | `>>>` (and `...` for indented blocks) | Standard OS shell prompt (`$` or `PS>`) |
| **Expression printing** | Automatically echoes expression values | Requires explicit `print(...)` calls |
| **Persistence** | Lost when terminal closes | Saved permanently on disk for reuse |
| **Best use case** | Quick experiments, testing formulas | Complete programs, data pipelines, APIs |

---

## 4. Complete Runnable Python 3.11+ Tutorials & Walkthroughs

### Example 1.1 — Environment Inspection and Complete Arithmetic Suite
```python
import sys
import platform

print("Python Version:", sys.version.split()[0])
print("Platform:", platform.system(), platform.machine())

x, y = 17, 5
print(f"{x} + {y}  = {x + y}")
print(f"{x} - {y}  = {x - y}")
print(f"{x} * {y}  = {x * y}")
print(f"{x} / {y}  = {x / y:.4f}")
print(f"{x} // {y} = {x // y}")
print(f"{x} % {y}  = {x % y}")
print(f"{x} ** {y} = {x ** y}")
```

**Expected Output:**
```text
Python Version: 3.11.9
Platform: Linux x86_64
17 + 5  = 22
17 - 5  = 12
17 * 5  = 85
17 / 5  = 3.4000
17 // 5 = 3
17 % 5  = 2
17 ** 5 = 1419857
```

**Walkthrough & Explanation:** The `sys` and `platform` standard modules confirm the active interpreter version. True division (`/`) yields `3.4000`, whereas floor division (`//`) truncates the fractional remainder to yield `3`, and modulus (`%`) captures the remainder `2`.

### Example 1.2 — Inspecting All Core Built-in Data Types
```python
values = [
    2026,
    36.65,
    4 - 2j,
    "Thirty Days of Python",
    True,
    ["Yangon", "Mandalay", "Nay Pyi Taw"],
    (19.7633, 96.0785),
    {"Python", "R", "SQL"},
    {"topic": "Introduction", "day": 1, "completed": True},
]

for val in values:
    print(f"Type: {type(val).__name__:<8} | Value: {val}")
```

**Expected Output:**
```text
Type: int      | Value: 2026
Type: float    | Value: 36.65
Type: complex  | Value: (4-2j)
Type: str      | Value: Thirty Days of Python
Type: bool     | Value: True
Type: list     | Value: ['Yangon', 'Mandalay', 'Nay Pyi Taw']
Type: tuple    | Value: (19.7633, 96.0785)
Type: set      | Value: {'Python', 'R', 'SQL'}
Type: dict     | Value: {'topic': 'Introduction', 'day': 1, 'completed': True}
```

**Walkthrough & Explanation:** Every value in Python is an object created from a class. Calling `type(val).__name__` reveals the exact underlying class name.

### Example 1.3 — Euclidean and Manhattan Distance Between Coordinates
```python
import math

p1 = (2, 3)
p2 = (10, 8)

euclidean = math.sqrt((p2[0] - p1[0]) ** 2 + (p2[1] - p1[1]) ** 2)
manhattan = abs(p2[0] - p1[0]) + abs(p2[1] - p1[1])

print(f"Point 1: {p1}, Point 2: {p2}")
print(f"Euclidean Distance: {euclidean:.4f}")
print(f"Manhattan Distance: {manhattan}")
```

**Expected Output:**
```text
Point 1: (2, 3), Point 2: (10, 8)
Euclidean Distance: 9.4340
Manhattan Distance: 13
```

**Walkthrough & Explanation:** Euclidean distance measures straight-line distance, while Manhattan distance measures grid-aligned distance—both core metrics in spatial analysis.

---

## 5. Common Mistakes & Troubleshooting

| Mistake | Why It Happens | Correct Approach |
| :--- | :--- | :--- |
| Running terminal commands (`python --version`) inside the `>>>` Python shell | The Python REPL expects Python expressions, not OS shell commands | Exit the REPL (`exit()`) or run shell commands in a terminal window |
| Capitalizing `Print("Hello")` or `True` as `true` | Python identifiers and keywords are strictly case-sensitive | Always write `print("Hello")` and `True` / `False` |
| Unexpected leading spaces before top-level code | Python uses indentation to define code blocks (`IndentationError`) | Align all top-level statements at column 0 |

---

## 6. Graded Exercises & Complete Solutions

#### Level 1 — Fundamentals
1. Check your active Python version and print your name, family name, country, and `"I am enjoying 30 days of Python"`.
2. Compute `3 + 4`, `3 - 4`, `3 * 4`, `3 % 4`, `3 / 4`, `3 ** 4`, and `3 // 4`.

#### Level 2 — Applied Coordinate Geometry
3. Find the Euclidean distance between `(2, 3)` and `(10, 8)` and verify your answer using `math.dist()`.

#### Complete Solutions
```python
import math

print("Operations:", 3 + 4, 3 - 4, 3 * 4, 3 % 4, 3 / 4, 3 ** 4, 3 // 4)
manual_dist = math.sqrt((10 - 2) ** 2 + (8 - 3) ** 2)
builtin_dist = math.dist((2, 3), (10, 8))
print(f"Manual: {manual_dist:.4f} | math.dist: {builtin_dist:.4f}")
```

---

## 7. Quick Self-Check Quiz

1. **What does `15 // 4` evaluate to in Python?**  
   A) `3.75`  B) `3`  C) `4`  D) `0`  
   *Answer: **B** (`//` performs floor division and returns the integer quotient `3`).*
2. **Which data type is ordered and immutable?**  
   A) `list`  B) `set`  C) `tuple`  D) `dict`  
   *Answer: **C** (`tuple` preserves order and cannot be modified after creation).*

---

## 8. Attribution & References

* **Original Curriculum:** *30 Days of Python* (Second Edition, July 2021) by Asabeneh Yetayeh — https://github.com/Asabeneh/30-Days-Of-Python/tree/master
* **Official Python 3 Documentation:** https://docs.python.org/3/
* **Chapter File:** `Day 01 Introduction.md`
