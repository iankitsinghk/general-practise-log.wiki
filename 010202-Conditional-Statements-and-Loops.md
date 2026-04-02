# Conditional Statements and Loop

---

## 1. Conditional Statements

Conditional statements allow the program to **execute a specific block of code** based on whether a condition evaluates to true or false. They control the flow of logic in a program.

ABAP provides two types of conditional statements:
- `IF` statement
- `CASE` statement

---

### 1.1 IF Statement

The `IF` statement evaluates one or more conditions sequentially. Only the block corresponding to the **first true condition** is executed.

- Use `ELSEIF` to check additional conditions.
- Use `ELSE` as a fallback when none of the conditions are satisfied.
- Every `IF` block must be closed with `ENDIF`.

**Syntax:**
```abap
IF <condition1>.
  <statement block 1>
ELSEIF <condition2>.
  <statement block 2>
ELSEIF <condition3>.
  <statement block 3>
ELSE.
  <default statement block>
ENDIF.
```

**Example:**
```abap
DATA lv_score TYPE I VALUE 75.

IF lv_score >= 90.
  WRITE 'Grade: A'.
ELSEIF lv_score >= 75.
  WRITE 'Grade: B'.
ELSEIF lv_score >= 60.
  WRITE 'Grade: C'.
ELSE.
  WRITE 'Grade: F'.
ENDIF.
```

---

### 1.2 CASE Statement

The `CASE` statement evaluates a **single variable or expression** and directly jumps to the matching `WHEN` block.

- Use `WHEN OTHERS` as the fallback if no condition matches (equivalent to `ELSE` in IF).
- Every `CASE` block must be closed with `ENDCASE`.

**Syntax:**
```abap
CASE <variable>.
  WHEN <value1>.
    <statement block 1>
  WHEN <value2>.
    <statement block 2>
  WHEN OTHERS.
    <default statement block>
ENDCASE.
```

**Example:**
```abap
DATA lv_day TYPE I VALUE 2.

CASE lv_day.
  WHEN 1.
    WRITE 'Monday'.
  WHEN 2.
    WRITE 'Tuesday'.
  WHEN 3.
    WRITE 'Wednesday'.
  WHEN OTHERS.
    WRITE 'Other Day'.
ENDCASE.
```

---

### 1.3 IF vs CASE – Comparison

| Feature | IF Statement | CASE Statement |
|---|---|---|
| Condition type | Any logical expression | Equality check on a single variable |
| Evaluation method | Checks each condition **one by one** sequentially | **Directly jumps** to the matching condition |
| Performance | Slower when many conditions exist | Faster — more performance-efficient |
| Flexibility | High — supports ranges, complex expressions | Limited to value matching |
| Fallback keyword | `ELSE` | `WHEN OTHERS` |
| Closing keyword | `ENDIF` | `ENDCASE` |

> **Performance Tip:** When you have multiple equality checks on the same variable, always prefer `CASE` over `IF`. The system directly jumps to the matching block in `CASE`, whereas `IF` evaluates every condition one by one until a true condition is found. This makes `CASE` significantly more efficient in such scenarios.

---

## 2. Loops

A **loop** allows a group of statements to be executed **repeatedly**, either a fixed number of times or as long as a condition holds true.

ABAP provides three types of loops:

| Loop Type | Category | Used For |
|---|---|---|
| `DO` | Unconditional | Fixed number of repetitions |
| `WHILE` | Conditional | Repeat while a condition is true |
| `LOOP AT <itab>` | Internal Table | Iterating over rows of an internal table |

---

### 2.1 DO Loop

The `DO` loop is also called an **unconditional loop** because it does not require a condition to execute. It repeats the statement block either a **fixed number of times** or indefinitely (until an `EXIT` is encountered).

- Every `DO` loop must be closed with `ENDDO`.
- The system variable `SY-INDEX` holds the current iteration count.

**Syntax:**
```abap
DO <n> TIMES.
  <statement block>
ENDDO.
```

**Example – Fixed Iterations:**
```abap
DO 5 TIMES.
  WRITE: / 'Iteration:', SY-INDEX.
ENDDO.
```

**Output:**
```
Iteration: 1
Iteration: 2
Iteration: 3
Iteration: 4
Iteration: 5
```

**Example – Infinite Loop with EXIT:**
```abap
DO.
  IF SY-INDEX > 3.
    EXIT.
  ENDIF.
  WRITE: / 'Count:', SY-INDEX.
ENDDO.
```

> **Note:** If `<n>` is omitted, the loop runs indefinitely. Always ensure there is an `EXIT` condition to prevent infinite loops.

---

### 2.2 WHILE Loop

The `WHILE` loop is a **conditional loop** — it continues executing the statement block **as long as the specified condition remains true**. The condition is checked **before each iteration**.

- Every `WHILE` loop must be closed with `ENDWHILE`.
- The system variable `SY-INDEX` also tracks the iteration count here.
- If the condition is false from the very beginning, the loop body is **never executed**.

**Syntax:**
```abap
WHILE <condition>.
  <statement block>
ENDWHILE.
```

**Example:**
```abap
DATA lv_counter TYPE I VALUE 1.

WHILE lv_counter <= 5.
  WRITE: / 'Counter:', lv_counter.
  lv_counter = lv_counter + 1.
ENDWHILE.
```

**Output:**
```
Counter: 1
Counter: 2
Counter: 3
Counter: 4
Counter: 5
```

> **Note:** Always ensure the condition in a `WHILE` loop will eventually become false, otherwise you will have an infinite loop.

---

### DO vs WHILE – Comparison

| Feature | DO Loop | WHILE Loop |
|---|---|---|
| Type | Unconditional | Conditional |
| Condition required | No | Yes |
| Minimum executions | At least once (if `n >= 1`) | Zero (if condition is false initially) |
| Closing keyword | `ENDDO` | `ENDWHILE` |
| Best used when | Number of iterations is known | Iterations depend on a runtime condition |

---

## 3. Loop Control Statements

These are **common control statements** that can be used inside **any** type of ABAP loop (`DO`, `WHILE`, or `LOOP AT`). They give you fine-grained control over loop execution.

| Statement | Purpose |
|---|---|
| `EXIT` | Immediately **exits** the loop and resumes execution after the closing keyword (`ENDDO` / `ENDWHILE` / `ENDLOOP`) |
| `CONTINUE` | **Skips** the remaining statements in the current loop pass and moves to the **next iteration** |
| `CHECK <condition>` | If the condition is **false**, skips the current loop pass and moves to the next iteration. If true, continues normally |

---

### EXIT

Terminates the loop entirely. Execution continues with the statement **after** the loop's closing keyword.

```abap
DO 10 TIMES.
  IF SY-INDEX = 5.
    EXIT.   " Loop stops at iteration 5
  ENDIF.
  WRITE: / SY-INDEX.
ENDDO.
" Continues here after EXIT
```

---

### CONTINUE

Skips the rest of the current iteration and jumps directly to the **next loop pass**.

```abap
DO 5 TIMES.
  IF SY-INDEX = 3.
    CONTINUE.   " Skips iteration 3, jumps to iteration 4
  ENDIF.
  WRITE: / SY-INDEX.
ENDDO.
" Output: 1, 2, 4, 5  (3 is skipped)
```

---

### CHECK

Acts as a conditional `CONTINUE`. If the condition is **false**, the current pass is skipped. If the condition is **true**, execution continues normally.

```abap
DO 5 TIMES.
  CHECK SY-INDEX <> 3.   " Skip if index equals 3
  WRITE: / SY-INDEX.
ENDDO.
" Output: 1, 2, 4, 5  (3 is skipped)
```

> **CHECK vs CONTINUE:** `CHECK` is essentially a shorthand for `IF NOT <condition>. CONTINUE. ENDIF.` — use `CHECK` for cleaner, more readable code when the skip logic is simple.

---

### Summary – Loop Control

```
Inside any Loop
├── EXIT      → Break out of the loop entirely
├── CONTINUE  → Skip current iteration, go to next
└── CHECK     → Skip current iteration IF condition is false
```

