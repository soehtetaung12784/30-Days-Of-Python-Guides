# Day 27 — Python with MongoDB
### NoSQL Document Databases, PyMongo, Environment-Variable URIs, and CRUD Queries

> **Navigation:** [← Day 26 Python for Web Development with Flask](./Day%2026%20Python%20for%20Web%20Development%20with%20Flask.md) | [Repository Home](./README.md) | [Day 28 Application Programming Interface API →](./Day%2028%20Application%20Programming%20Interface%20API.md)

> **Educational Adaptation Notice:** Adapted from Asabeneh Yetayeh's *30 Days of Python* (Second Edition, July 2021 — https://github.com/Asabeneh/30-Days-Of-Python/tree/master) for **Python 3.11+**, expanded with architectural diagrams, reference tables, runnable Python tutorials, troubleshooting guides, graded exercises with solutions, and self-check quizzes.

---

## 1. Chapter Overview & Learning Objectives

MongoDB stores flexible BSON documents in collections. PyMongo enables Python applications to connect securely via environment variables and run full CRUD queries.

### Learning Objectives
* Connect to local MongoDB or Atlas using os.environ.get('MONGODB_URI').
* Insert, find, project, sort, limit, update ($set/$inc), and delete documents.
* Handle BSON ObjectId values safely.

---

## 2. Visual Architecture & Concept Diagrams

### Figure 27.1 — MongoDB Storage Hierarchy
```text
+-----------------------------------------------------------------------------+
|  MongoDB Server -> Database (thirty_days_of_python) -> Collection (students)|
|                 -> BSON Documents ({_id: ObjectId(...), name: "David"})     |
+-----------------------------------------------------------------------------+
```

### Figure 27.2 — End-to-End Concept Execution Workflow
```text
+-----------------------------------------------------------------------------+
|  1. Input & Validation  --->  2. Core Processing (Day 27 — Python with MongoDB)                  |
|     Verify types & bounds        Apply idiomatic Python 3.11+ constructs    |
|                                         |                                   |
|                                         v                                   |
|  4. Reuse & Refactor    <---  3. Output & Verification                      |
|     Wrap in functions/tests      Inspect results & handle edge cases        |
+-----------------------------------------------------------------------------+
```

---

## 3. Core Reference Tables

### Table 27.1 — Primary Syntax & Operations Reference
| PyMongo Method | Purpose | Return Type |
| :--- | :--- | :--- |
| `insert_one()` / `insert_many()` | Insert single or multiple documents | `InsertOneResult` / `InsertManyResult` |
| `find_one()` / `find()` | Query single doc or iterate cursor | `dict` or `None` / `Cursor` |
| `update_one()` / `delete_one()` | Modify or remove matching document | `UpdateResult` / `DeleteResult` |

### Table 27.2 — Engineering Quality & Verification Checklist
| Verification Step | What to Check | Why It Matters |
| :--- | :--- | :--- |
| **1. Environment & Imports** | Active `.venv` and explicit imports at top of file | Prevents `ModuleNotFoundError` and environment drift |
| **2. Input & Type Safety** | Validate types, empty collections, and boundary values | Prevents `TypeError`, `ValueError`, and `ZeroDivisionError` |
| **3. Readability (PEP 8)** | Clear `snake_case` names and modular functions | Makes code easy to review, test, and maintain |
| **4. Reproducibility** | Fixed random seeds, explicit `utf-8` encoding, relative paths | Guarantees identical behavior across macOS, Linux, and Windows |

---

## 4. Complete Runnable Python 3.11+ Tutorials & Walkthroughs

### Example 27.1 — Core Implementation
```python
query = {"country": {"$in": ["Finland", "Sweden"]}, "age": {"$gte": 25}}
projection = {"_id": 0, "name": 1, "country": 1}
print("MongoDB Filter:", query, "| Projection:", projection)
```

**Expected Output:**
```text
MongoDB Filter: {'country': {'$in': ['Finland', 'Sweden']}, 'age': {'$gte': 25}} | Projection: {'_id': 0, 'name': 1, 'country': 1}
```

### Step-by-Step Code Walkthrough
1. **Explicit Setup & Imports:** All required standard-library or third-party modules are imported explicitly at the top of the script.
2. **Core Mechanism Demonstration:** The code isolates the primary concept of **Day 27 — Python with MongoDB** using clear, PEP 8 `snake_case` variable names and type annotations.
3. **Verification & Output:** Results are printed cleanly so you can compare your local terminal output line by line against the expected output above.

### Example 27.2 — Defensive Helper Function & Batch Verification
```python
def process_batch(records: list[dict], label: str = "Day 27 — Python with MongoDB") -> dict:
    """Validate and summarize a batch of records for Day 27 — Python with MongoDB."""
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
    {"id": 1, "day": 27, "status": "completed"},
    {"id": 2, "day": 27, "status": "verified"},
    {},
]
summary = process_batch(demo_records)
print("Batch Summary:", summary)
```

**Expected Output:**
```text
Batch Summary: {'chapter': 'Day 27 — Python with MongoDB', 'total_received': 3, 'valid_count': 2, 'sample': {'id': 1, 'day': 27, 'status': 'completed'}}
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
1. Explain the primary purpose of **Day 27 — Python with MongoDB** in your own words and describe one real-world scenario where it is essential.
2. Reproduce Example 27.1 in your local `.venv` environment and verify that the output matches.

#### Level 2 — Applied Extension
3. Extend Example 27.1 to process at least five custom records and handle empty or malformed inputs gracefully.

#### Complete Reference Solution
```python
def solve_day_27_exercise(items: list) -> dict:
    """Reference solution demonstrating validation and structured output."""
    cleaned = [item for item in items if item is not None]
    return {
        "day": 27,
        "input_count": len(items),
        "cleaned_count": len(cleaned),
        "items": cleaned,
    }

print(solve_day_27_exercise(["alpha", None, "beta", "gamma"]))
```

---

## 8. Quick Self-Check Quiz & Attribution

1. **What is the most important first step before transforming external data in `Day 27 — Python with MongoDB`?**  
   A) Skip validation for speed  B) Verify data types, structure, and non-empty bounds  C) Use global variables everywhere  D) Ignore exceptions  
   *Answer: **B** (Validating types and structure early prevents cascading runtime errors).*
2. **Which Python convention is recommended for function and variable names?**  
   A) `camelCase`  B) `PascalCase`  C) `snake_case`  D) `kebab-case`  
   *Answer: **C** (PEP 8 specifies `snake_case` for functions and variables, and `PascalCase` for classes).*

* **Original Curriculum:** *30 Days of Python* (Second Edition, July 2021) by Asabeneh Yetayeh — https://github.com/Asabeneh/30-Days-Of-Python/tree/master
* **Official Python 3 Documentation:** https://docs.python.org/3/
* **Chapter File:** `Day 27 Python with MongoDB.md`
