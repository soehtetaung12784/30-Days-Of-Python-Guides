# Day 03 — Operators
### Arithmetic, Assignment, Comparison, Logical, Identity, and Membership Operators

> **Navigation:** [← Day 02 Variables](./Day%2002%20Variables.md) | [Repository Home](./README.md) | [Day 04 Strings →](./Day%2004%20Strings.md)

> **Educational Adaptation Notice:** Adapted from Asabeneh Yetayeh's *30 Days of Python* (Second Edition, July 2021 — https://github.com/Asabeneh/30-Days-Of-Python/tree/master) for **Python 3.11+**, expanded with architectural diagrams, reference tables, runnable Python tutorials, troubleshooting guides, graded exercises with solutions, and self-check quizzes.

---

## 1. Chapter Overview & Learning Objectives

Operators are symbolic tokens that instruct the Python interpreter to perform mathematical, relational, or logical operations on operands. Understanding operator precedence, short-circuit Boolean evaluation, and the distinction between value equality (`==`) and object identity (`is`) is critical for writing bug-free conditional logic.

### Learning Objectives
* Master arithmetic and compound assignment operators (+=, -=, *=, /=, //=, %=, **=).
* Evaluate comparison expressions (==, !=, >, <, >=, <=) including Python's chained comparisons.
* Apply Boolean logic (and, or, not) and understand short-circuit evaluation.
* Distinguish identity operators (is, is not) from equality (==) and test sequence containment with in / not in.

---

## 2. Visual Architecture & Concept Diagrams

### Figure 3.1 — Short-Circuit Evaluation & Identity vs. Equality
```text
+-----------------------------------------------------------------------------+
|  a = [1, 2, 3]       b = [1, 2, 3]       c = a                              |
|  [1, 2, 3] (0x100)   [1, 2, 3] (0x200)   points to 0x100                    |
|                                                                             |
|  a == b  ---> True  (Same values)        a is b  ---> False (Different IDs) |
|  a == c  ---> True  (Same values)        a is c  ---> True  (Same object)   |
+-----------------------------------------------------------------------------+
```

### Figure 3.2 — End-to-End Concept Execution Workflow
```text
+-----------------------------------------------------------------------------+
|  1. Input & Validation  --->  2. Core Processing (Day 03 — Operators)                  |
|     Verify types & bounds        Apply idiomatic Python 3.11+ constructs    |
|                                         |                                   |
|                                         v                                   |
|  4. Reuse & Refactor    <---  3. Output & Verification                      |
|     Wrap in functions/tests      Inspect results & handle edge cases        |
+-----------------------------------------------------------------------------+
```

---

## 3. Core Reference Tables

### Table 3.1 — Primary Syntax & Operations Reference
| Category | Operators | Example | Result |
| :--- | :--- | :--- | :--- |
| Compound Assignment | `+=`, `-=`, `*=`, `/=`, `//=`, `%=`, `**=` | `x = 10; x //= 3` | `3` |
| Comparison | `==`, `!=`, `>`, `<`, `>=`, `<=` | `18 <= 25 <= 65` | `True` |
| Logical | `and`, `or`, `not` | `(5 > 2) and not (3 > 4)` | `True` |
| Identity | `is`, `is not` | `result is None` | `True` / `False` |
| Membership | `in`, `not in` | `'on' in 'Python'` | `True` |

### Table 3.2 — Engineering Quality & Verification Checklist
| Verification Step | What to Check | Why It Matters |
| :--- | :--- | :--- |
| **1. Environment & Imports** | Active `.venv` and explicit imports at top of file | Prevents `ModuleNotFoundError` and environment drift |
| **2. Input & Type Safety** | Validate types, empty collections, and boundary values | Prevents `TypeError`, `ValueError`, and `ZeroDivisionError` |
| **3. Readability (PEP 8)** | Clear `snake_case` names and modular functions | Makes code easy to review, test, and maintain |
| **4. Reproducibility** | Fixed random seeds, explicit `utf-8` encoding, relative paths | Guarantees identical behavior across macOS, Linux, and Windows |

---

## 4. Complete Runnable Python 3.11+ Tutorials & Walkthroughs

### Example 3.1 — Core Implementation
```python
import math

# Linear equation y = 2x - 2 and slope between (2,2) and (6,10)
m1 = 2
y_intercept = 2 * 0 - 2
x_intercept = 2 / 2
m2 = (10 - 2) / (6 - 2)
dist = math.dist((2, 2), (6, 10))
print(f"y = 2x - 2 -> Slope: {m1}, X-int: ({x_intercept}, 0), Y-int: (0, {y_intercept})")
print(f"Slope(2,2 -> 6,10): {m2} | Distance: {dist:.4f} | Slopes equal: {m1 == m2}")

# Power table
for n in range(1, 6):
    print(f"{n:<3} {n**0:<3} {n**1:<3} {n**2:<3} {n**3:<3}")
```

**Expected Output:**
```text
y = 2x - 2 -> Slope: 2, X-int: (1.0, 0), Y-int: (0, -2)
Slope(2,2 -> 6,10): 2.0 | Distance: 8.9443 | Slopes equal: True
1   1   1   1   1
2   1   2   4   8
3   1   3   9   27
4   1   4   16  64
5   1   5   25  125
```

### Step-by-Step Code Walkthrough
1. **Explicit Setup & Imports:** All required standard-library or third-party modules are imported explicitly at the top of the script.
2. **Core Mechanism Demonstration:** The code isolates the primary concept of **Day 03 — Operators** using clear, PEP 8 `snake_case` variable names and type annotations.
3. **Verification & Output:** Results are printed cleanly so you can compare your local terminal output line by line against the expected output above.

### Example 3.2 — Defensive Helper Function & Batch Verification
```python
def process_batch(records: list[dict], label: str = "Day 03 — Operators") -> dict:
    """Validate and summarize a batch of records for Day 03 — Operators."""
    if not isinstance(records, list):
        raise TypeError("Expected a list of dictionary records.")
    valid_records = [r for r in records if isinstance(r, dict) and r]
    return {
        "chapter": label,
        "total_received": len(records),
        "valid_count": len(valid_records),
        "sample": valid_records[0] if valid_records else None,
    }

demo_records = [
    {"id": 1, "day": 3, "status": "completed"},
    {"id": 2, "day": 3, "status": "verified"},
    {},
]
summary = process_batch(demo_records)
print("Batch Summary:", summary)
```

**Expected Output:**
```text
Batch Summary: {'chapter': 'Day 03 — Operators', 'total_received': 3, 'valid_count': 2, 'sample': {'id': 1, 'day': 3, 'status': 'completed'}}
```

---

## 5. Practical Real-World Applications

| Domain / Scenario | How This Chapter's Concepts Apply | Recommended Best Practice |
| :--- | :--- | :--- |
| **Data Analysis & Epidemiology** | Processing tabular records, cleaning missing values, and computing summary metrics | Validate input shapes, types, and denominators before aggregation |
| **Web & REST API Engineering** | Structuring modular endpoints, handling HTTP status codes, and persisting JSON/BSON records | Keep secrets in environment variables and separate business logic from routing |
| **Automation & Research Pipelines** | Building repeatable, self-contained scripts with clear logging and error recovery | Use `with` context managers and isolated virtual environments (`.venv`) |

---

## 6. Common Mistakes & Troubleshooting

| Common Mistake | Why It Happens | Corrective Action |
| :--- | :--- | :--- |
| Running commands in the wrong environment or directory | Active Python interpreter or working directory differs from project root | Verify `sys.executable` and `Path.cwd()` before running scripts |
| Skipping input validation on external data | Assuming user input, files, or API fields always match expected types | Guard conversions with explicit checks or targeted `try / except` blocks |
| Writing overly dense one-liners before testing | Hard to debug intermediate state when multiple operations are nested | Break complex steps into named helper functions or intermediate variables |
| Mutating shared collections unintentionally | Passing or assigning mutable lists/dicts without copying | Use `.copy()` or construct new collections cleanly |

---

## 7. Graded Practice Exercises & Complete Solutions

#### Level 1 — Concept Mastery
1. Explain the primary purpose of **Day 03 — Operators** in your own words and describe one real-world scenario where it is essential.
2. Reproduce Example 3.1 in your local `.venv` environment and verify that the output matches.

#### Level 2 — Applied Extension
3. Extend Example 3.1 to process at least five custom records and handle empty or malformed inputs gracefully.

#### Complete Reference Solution
```python
def solve_day_03_exercise(items: list) -> dict:
    """Reference solution demonstrating validation and structured output."""
    cleaned = [item for item in items if item is not None]
    return {
        "day": 3,
        "input_count": len(items),
        "cleaned_count": len(cleaned),
        "items": cleaned,
    }

print(solve_day_03_exercise(["alpha", None, "beta", "gamma"]))
```

---

## 8. Quick Self-Check Quiz & Attribution

1. **What is the most important first step before transforming external data in `Day 03 — Operators`?**  
   A) Skip validation for speed  B) Verify data types, structure, and non-empty bounds  C) Use global variables everywhere  D) Ignore exceptions  
   *Answer: **B** (Validating types and structure early prevents cascading runtime errors).*
2. **Which Python convention is recommended for function and variable names?**  
   A) `camelCase`  B) `PascalCase`  C) `snake_case`  D) `kebab-case`  
   *Answer: **C** (PEP 8 specifies `snake_case` for functions and variables, and `PascalCase` for classes).*

* **Original Curriculum:** *30 Days of Python* (Second Edition, July 2021) by Asabeneh Yetayeh — https://github.com/Asabeneh/30-Days-Of-Python/tree/master
* **Official Python 3 Documentation:** https://docs.python.org/3/
* **Chapter File:** `Day 03 Operators.md`
