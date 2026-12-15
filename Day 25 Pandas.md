# Day 25 — Pandas
### Series and DataFrames, CSV I/O, Data Exploration, Vectorized Columns, and Boolean Filtering

> **Navigation:** [← Day 24 Python for Statistical Analysis](./Day%2024%20Python%20for%20Statistical%20Analysis.md) | [Repository Home](./README.md) | [Day 26 Python for Web Development with Flask →](./Day%2026%20Python%20for%20Web%20Development%20with%20Flask.md)

> **Educational Adaptation Notice:** Adapted from Asabeneh Yetayeh's *30 Days of Python* (Second Edition, July 2021 — https://github.com/Asabeneh/30-Days-Of-Python/tree/master) for **Python 3.11+**, expanded with architectural diagrams, reference tables, runnable Python tutorials, troubleshooting guides, graded exercises with solutions, and self-check quizzes.

---

## 1. Chapter Overview & Learning Objectives

Pandas provides labeled 1D `Series` and 2D `DataFrame` structures for reading CSV datasets, auditing missing values, creating derived columns, filtering rows, and aggregating groups.

### Learning Objectives
* Create Series and DataFrames and inspect datasets with head(), info(), and describe().
* Distinguish Series selection (df['col']) from DataFrame selection (df[['col']]).
* Filter rows with Boolean masks (&, |, ~) and summarize categories with groupby().

---

## 2. Visual Architecture & Concept Diagrams

### Figure 25.1 — Boolean Mask Filtering Pipeline
```text
+-----------------------------------------------------------------------------+
|  DataFrame ---> df["Age"] > 30 ---> [True, False, True] ---> Filtered Rows  |
+-----------------------------------------------------------------------------+
```

### Figure 25.2 — End-to-End Concept Execution Workflow
```text
+-----------------------------------------------------------------------------+
|  1. Input & Validation  --->  2. Core Processing (Day 25 — Pandas)                  |
|     Verify types & bounds        Apply idiomatic Python 3.11+ constructs    |
|                                         |                                   |
|                                         v                                   |
|  4. Reuse & Refactor    <---  3. Output & Verification                      |
|     Wrap in functions/tests      Inspect results & handle edge cases        |
+-----------------------------------------------------------------------------+
```

---

## 3. Core Reference Tables

### Table 25.1 — Primary Syntax & Operations Reference
| Method | Purpose | Example |
| :--- | :--- | :--- |
| `pd.read_csv()` / `.to_csv()` | Load / save CSV files | `df.to_csv("clean.csv", index=False)` |
| `df.isna().sum()` | Audit missing values per column | Returns Series of null counts |
| `df.groupby("Dept")["LOS"].mean()` | Aggregate metric by category | Group-level mean calculation |

### Table 25.2 — Engineering Quality & Verification Checklist
| Verification Step | What to Check | Why It Matters |
| :--- | :--- | :--- |
| **1. Environment & Imports** | Active `.venv` and explicit imports at top of file | Prevents `ModuleNotFoundError` and environment drift |
| **2. Input & Type Safety** | Validate types, empty collections, and boundary values | Prevents `TypeError`, `ValueError`, and `ZeroDivisionError` |
| **3. Readability (PEP 8)** | Clear `snake_case` names and modular functions | Makes code easy to review, test, and maintain |
| **4. Reproducibility** | Fixed random seeds, explicit `utf-8` encoding, relative paths | Guarantees identical behavior across macOS, Linux, and Windows |

---

## 4. Complete Runnable Python 3.11+ Tutorials & Walkthroughs

### Example 25.1 — Core Implementation
```python
import pandas as pd

df = pd.DataFrame({"Name": ["David", "John", "Mary"], "Weight": [74, 78, 69], "Height": [1.73, 1.75, 1.69]})
df["BMI"] = (df["Weight"] / (df["Height"] ** 2)).round(1)
print(df)
```

**Expected Output:**
```text
    Name  Weight  Height   BMI
0  David      74    1.73  24.7
1   John      78    1.75  25.5
2   Mary      69    1.69  24.2
```

### Step-by-Step Code Walkthrough
1. **Explicit Setup & Imports:** All required standard-library or third-party modules are imported explicitly at the top of the script.
2. **Core Mechanism Demonstration:** The code isolates the primary concept of **Day 25 — Pandas** using clear, PEP 8 `snake_case` variable names and type annotations.
3. **Verification & Output:** Results are printed cleanly so you can compare your local terminal output line by line against the expected output above.

### Example 25.2 — Defensive Helper Function & Batch Verification
```python
def process_batch(records: list[dict], label: str = "Day 25 — Pandas") -> dict:
    """Validate and summarize a batch of records for Day 25 — Pandas."""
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
    {"id": 1, "day": 25, "status": "completed"},
    {"id": 2, "day": 25, "status": "verified"},
    {},
]
summary = process_batch(demo_records)
print("Batch Summary:", summary)
```

**Expected Output:**
```text
Batch Summary: {'chapter': 'Day 25 — Pandas', 'total_received': 3, 'valid_count': 2, 'sample': {'id': 1, 'day': 25, 'status': 'completed'}}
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
1. Explain the primary purpose of **Day 25 — Pandas** in your own words and describe one real-world scenario where it is essential.
2. Reproduce Example 25.1 in your local `.venv` environment and verify that the output matches.

#### Level 2 — Applied Extension
3. Extend Example 25.1 to process at least five custom records and handle empty or malformed inputs gracefully.

#### Complete Reference Solution
```python
def solve_day_25_exercise(items: list) -> dict:
    """Reference solution demonstrating validation and structured output."""
    cleaned = [item for item in items if item is not None]
    return {
        "day": 25,
        "input_count": len(items),
        "cleaned_count": len(cleaned),
        "items": cleaned,
    }

print(solve_day_25_exercise(["alpha", None, "beta", "gamma"]))
```

---

## 8. Quick Self-Check Quiz & Attribution

1. **What is the most important first step before transforming external data in `Day 25 — Pandas`?**  
   A) Skip validation for speed  B) Verify data types, structure, and non-empty bounds  C) Use global variables everywhere  D) Ignore exceptions  
   *Answer: **B** (Validating types and structure early prevents cascading runtime errors).*
2. **Which Python convention is recommended for function and variable names?**  
   A) `camelCase`  B) `PascalCase`  C) `snake_case`  D) `kebab-case`  
   *Answer: **C** (PEP 8 specifies `snake_case` for functions and variables, and `PascalCase` for classes).*

* **Original Curriculum:** *30 Days of Python* (Second Edition, July 2021) by Asabeneh Yetayeh — https://github.com/Asabeneh/30-Days-Of-Python/tree/master
* **Official Python 3 Documentation:** https://docs.python.org/3/
* **Chapter File:** `Day 25 Pandas.md`
