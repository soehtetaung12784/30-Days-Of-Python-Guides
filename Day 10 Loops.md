# Day 10 — Loops
### Definite Iteration with for and range(), Indefinite while Loops, and Loop Controls

> **Navigation:** [← Day 09 Conditionals](./Day%2009%20Conditionals.md) | [Repository Home](./README.md) | [Day 11 Functions →](./Day%2011%20Functions.md)

> **Educational Adaptation Notice:** Adapted from Asabeneh Yetayeh's *30 Days of Python* (Second Edition, July 2021 — https://github.com/Asabeneh/30-Days-Of-Python/tree/master) for **Python 3.11+**, expanded with architectural diagrams, reference tables, runnable Python tutorials, troubleshooting guides, graded exercises with solutions, and self-check quizzes.

---

## 1. Chapter Overview & Learning Objectives

Loops automate repetitive computation over sequences and ranges, supporting early exit (`break`), step skipping (`continue`), and nested 2D iteration.

### Learning Objectives
* Iterate cleanly over ranges and iterables with for loops.
* Manage condition-driven repetition with while loops.
* Control loop execution with break, continue, and loop-else clauses.

---

## 2. Visual Architecture & Concept Diagrams

### Figure 10.1 — Loop Execution & Control Flow (break / continue)
```text
+-----------------------------------------------------------------------------+
|  [ Next Item? ] --No--> [ Loop Else ] --> [ Exit ]                          |
|        | Yes                                                                |
|        v                                                                    |
|  [ Body ] --break-----------------------> [ Exit ]                          |
|     |                                                                       |
|     +--continue--> [ Jump to Next Item ]                                    |
+-----------------------------------------------------------------------------+
```

### Figure 10.2 — End-to-End Concept Execution Workflow
```text
+-----------------------------------------------------------------------------+
|  1. Input & Validation  --->  2. Core Processing (Day 10 — Loops)                  |
|     Verify types & bounds        Apply idiomatic Python 3.11+ constructs    |
|                                         |                                   |
|                                         v                                   |
|  4. Reuse & Refactor    <---  3. Output & Verification                      |
|     Wrap in functions/tests      Inspect results & handle edge cases        |
+-----------------------------------------------------------------------------+
```

---

## 3. Core Reference Tables

### Table 10.1 — Primary Syntax & Operations Reference
| Construct | Behavior | Common Pitfall |
| :--- | :--- | :--- |
| `range(start, stop, step)` | Generates integers up to `stop - 1` | Off-by-one when forgetting `stop` is excluded |
| `break` | Exits the innermost loop immediately | Only exits one level in nested loops |
| `continue` | Skips rest of current iteration | In `while` loops, ensure counter increments before `continue` |

### Table 10.2 — Engineering Quality & Verification Checklist
| Verification Step | What to Check | Why It Matters |
| :--- | :--- | :--- |
| **1. Environment & Imports** | Active `.venv` and explicit imports at top of file | Prevents `ModuleNotFoundError` and environment drift |
| **2. Input & Type Safety** | Validate types, empty collections, and boundary values | Prevents `TypeError`, `ValueError`, and `ZeroDivisionError` |
| **3. Readability (PEP 8)** | Clear `snake_case` names and modular functions | Makes code easy to review, test, and maintain |
| **4. Reproducibility** | Fixed random seeds, explicit `utf-8` encoding, relative paths | Guarantees identical behavior across macOS, Linux, and Windows |

---

## 4. Complete Runnable Python 3.11+ Tutorials & Walkthroughs

### Example 10.1 — Core Implementation
```python
evens_sum = sum(n for n in range(101) if n % 2 == 0)
odds_sum = sum(n for n in range(101) if n % 2 != 0)
fruits = ["banana", "orange", "mango", "lemon"]
rev = []
for i in range(len(fruits) - 1, -1, -1):
    rev.append(fruits[i])
print(f"0..100 Evens: {evens_sum}, Odds: {odds_sum} | Reversed: {rev}")
```

**Expected Output:**
```text
0..100 Evens: 2550, Odds: 2500 | Reversed: ['lemon', 'mango', 'orange', 'banana']
```

### Step-by-Step Code Walkthrough
1. **Explicit Setup & Imports:** All required standard-library or third-party modules are imported explicitly at the top of the script.
2. **Core Mechanism Demonstration:** The code isolates the primary concept of **Day 10 — Loops** using clear, PEP 8 `snake_case` variable names and type annotations.
3. **Verification & Output:** Results are printed cleanly so you can compare your local terminal output line by line against the expected output above.

### Example 10.2 — Defensive Helper Function & Batch Verification
```python
def process_batch(records: list[dict], label: str = "Day 10 — Loops") -> dict:
    """Validate and summarize a batch of records for Day 10 — Loops."""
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
    {"id": 1, "day": 10, "status": "completed"},
    {"id": 2, "day": 10, "status": "verified"},
    {},
]
summary = process_batch(demo_records)
print("Batch Summary:", summary)
```

**Expected Output:**
```text
Batch Summary: {'chapter': 'Day 10 — Loops', 'total_received': 3, 'valid_count': 2, 'sample': {'id': 1, 'day': 10, 'status': 'completed'}}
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
1. Explain the primary purpose of **Day 10 — Loops** in your own words and describe one real-world scenario where it is essential.
2. Reproduce Example 10.1 in your local `.venv` environment and verify that the output matches.

#### Level 2 — Applied Extension
3. Extend Example 10.1 to process at least five custom records and handle empty or malformed inputs gracefully.

#### Complete Reference Solution
```python
def solve_day_10_exercise(items: list) -> dict:
    """Reference solution demonstrating validation and structured output."""
    cleaned = [item for item in items if item is not None]
    return {
        "day": 10,
        "input_count": len(items),
        "cleaned_count": len(cleaned),
        "items": cleaned,
    }

print(solve_day_10_exercise(["alpha", None, "beta", "gamma"]))
```

---

## 8. Quick Self-Check Quiz & Attribution

1. **What is the most important first step before transforming external data in `Day 10 — Loops`?**  
   A) Skip validation for speed  B) Verify data types, structure, and non-empty bounds  C) Use global variables everywhere  D) Ignore exceptions  
   *Answer: **B** (Validating types and structure early prevents cascading runtime errors).*
2. **Which Python convention is recommended for function and variable names?**  
   A) `camelCase`  B) `PascalCase`  C) `snake_case`  D) `kebab-case`  
   *Answer: **C** (PEP 8 specifies `snake_case` for functions and variables, and `PascalCase` for classes).*

* **Original Curriculum:** *30 Days of Python* (Second Edition, July 2021) by Asabeneh Yetayeh — https://github.com/Asabeneh/30-Days-Of-Python/tree/master
* **Official Python 3 Documentation:** https://docs.python.org/3/
* **Chapter File:** `Day 10 Loops.md`
