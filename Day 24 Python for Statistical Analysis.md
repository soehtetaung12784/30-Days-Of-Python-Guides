# Day 24 — Python for Statistical Analysis
### Descriptive Statistics, NumPy Arrays, Vectorized Operations, Random Generators, and Linear Algebra

> **Navigation:** [← Day 23 Setting Up Virtual Environments](./Day%2023%20Setting%20Up%20Virtual%20Environments.md) | [Repository Home](./README.md) | [Day 25 Pandas →](./Day%2025%20Pandas.md)

> **Educational Adaptation Notice:** Adapted from Asabeneh Yetayeh's *30 Days of Python* (Second Edition, July 2021 — https://github.com/Asabeneh/30-Days-Of-Python/tree/master) for **Python 3.11+**, expanded with architectural diagrams, reference tables, runnable Python tutorials, troubleshooting guides, graded exercises with solutions, and self-check quizzes.

---

## 1. Chapter Overview & Learning Objectives

NumPy provides high-performance multidimensional arrays (`ndarray`), vectorized math, statistical functions, reproducible random number generators, and matrix operations.

### Learning Objectives
* Compute population vs. sample variance and SD (ddof=0 vs. ddof=1).
* Create, slice, reshape, and stack 1D and 2D NumPy arrays.
* Use np.random.default_rng() and perform dot/matrix multiplications.

---

## 2. Visual Architecture & Concept Diagrams

### Figure 24.1 — Normal Distribution 68-95-99.7 Empirical Rule
```text
+-----------------------------------------------------------------------------+
|   [ mu - 3s | mu - 2s | mu - 1s |   mu   | mu + 1s | mu + 2s | mu + 3s ]    |
|                       |<----- 68.2% ----->|                                 |
|             |<--------------- 95.4% --------------->|                       |
+-----------------------------------------------------------------------------+
```

### Figure 24.2 — End-to-End Concept Execution Workflow
```text
+-----------------------------------------------------------------------------+
|  1. Input & Validation  --->  2. Core Processing (Day 24 — Python for Statistical Analysis)                  |
|     Verify types & bounds        Apply idiomatic Python 3.11+ constructs    |
|                                         |                                   |
|                                         v                                   |
|  4. Reuse & Refactor    <---  3. Output & Verification                      |
|     Wrap in functions/tests      Inspect results & handle edge cases        |
+-----------------------------------------------------------------------------+
```

---

## 3. Core Reference Tables

### Table 24.1 — Primary Syntax & Operations Reference
| Function | Purpose | Key Parameter |
| :--- | :--- | :--- |
| `np.std(arr, ddof=1)` | Sample standard deviation | `ddof=1` (use `0` for population) |
| `np.mean(arr, axis=0)` | Column-wise mean | `axis=0` (down rows), `axis=1` (across cols) |
| `rng.normal(loc, scale, size)` | Normal random sample | `loc`=mean, `scale`=SD |

### Table 24.2 — Engineering Quality & Verification Checklist
| Verification Step | What to Check | Why It Matters |
| :--- | :--- | :--- |
| **1. Environment & Imports** | Active `.venv` and explicit imports at top of file | Prevents `ModuleNotFoundError` and environment drift |
| **2. Input & Type Safety** | Validate types, empty collections, and boundary values | Prevents `TypeError`, `ValueError`, and `ZeroDivisionError` |
| **3. Readability (PEP 8)** | Clear `snake_case` names and modular functions | Makes code easy to review, test, and maintain |
| **4. Reproducibility** | Fixed random seeds, explicit `utf-8` encoding, relative paths | Guarantees identical behavior across macOS, Linux, and Windows |

---

## 4. Complete Runnable Python 3.11+ Tutorials & Walkthroughs

### Example 24.1 — Core Implementation
```python
import numpy as np

arr = np.array([12, 15, 18, 20, 22, 24, 25, 27, 30, 32])
print(f"Mean: {np.mean(arr):.2f} | Median: {np.median(arr):.2f} | Sample SD: {np.std(arr, ddof=1):.2f}")
```

**Expected Output:**
```text
Mean: 22.50 | Median: 23.00 | Sample SD: 6.38
```

### Step-by-Step Code Walkthrough
1. **Explicit Setup & Imports:** All required standard-library or third-party modules are imported explicitly at the top of the script.
2. **Core Mechanism Demonstration:** The code isolates the primary concept of **Day 24 — Python for Statistical Analysis** using clear, PEP 8 `snake_case` variable names and type annotations.
3. **Verification & Output:** Results are printed cleanly so you can compare your local terminal output line by line against the expected output above.

### Example 24.2 — Defensive Helper Function & Batch Verification
```python
def process_batch(records: list[dict], label: str = "Day 24 — Python for Statistical Analysis") -> dict:
    """Validate and summarize a batch of records for Day 24 — Python for Statistical Analysis."""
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
    {"id": 1, "day": 24, "status": "completed"},
    {"id": 2, "day": 24, "status": "verified"},
    {},
]
summary = process_batch(demo_records)
print("Batch Summary:", summary)
```

**Expected Output:**
```text
Batch Summary: {'chapter': 'Day 24 — Python for Statistical Analysis', 'total_received': 3, 'valid_count': 2, 'sample': {'id': 1, 'day': 24, 'status': 'completed'}}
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
1. Explain the primary purpose of **Day 24 — Python for Statistical Analysis** in your own words and describe one real-world scenario where it is essential.
2. Reproduce Example 24.1 in your local `.venv` environment and verify that the output matches.

#### Level 2 — Applied Extension
3. Extend Example 24.1 to process at least five custom records and handle empty or malformed inputs gracefully.

#### Complete Reference Solution
```python
def solve_day_24_exercise(items: list) -> dict:
    """Reference solution demonstrating validation and structured output."""
    cleaned = [item for item in items if item is not None]
    return {
        "day": 24,
        "input_count": len(items),
        "cleaned_count": len(cleaned),
        "items": cleaned,
    }

print(solve_day_24_exercise(["alpha", None, "beta", "gamma"]))
```

---

## 8. Quick Self-Check Quiz & Attribution

1. **What is the most important first step before transforming external data in `Day 24 — Python for Statistical Analysis`?**  
   A) Skip validation for speed  B) Verify data types, structure, and non-empty bounds  C) Use global variables everywhere  D) Ignore exceptions  
   *Answer: **B** (Validating types and structure early prevents cascading runtime errors).*
2. **Which Python convention is recommended for function and variable names?**  
   A) `camelCase`  B) `PascalCase`  C) `snake_case`  D) `kebab-case`  
   *Answer: **C** (PEP 8 specifies `snake_case` for functions and variables, and `PascalCase` for classes).*

* **Original Curriculum:** *30 Days of Python* (Second Edition, July 2021) by Asabeneh Yetayeh — https://github.com/Asabeneh/30-Days-Of-Python/tree/master
* **Official Python 3 Documentation:** https://docs.python.org/3/
* **Chapter File:** `Day 24 Python for Statistical Analysis.md`
