# System Variables

---

## 1. System Variables Overview

**System variables** are **predefined variables** in SAP ABAP that are automatically populated and maintained by the SAP runtime environment. You do not declare or set them manually — SAP fills them in based on system state, user actions, and the result of operations.

Key characteristics:
- Always available in every ABAP program — no declaration needed.
- Their values are updated automatically after each ABAP statement or operation.
- Accessed using the prefix `SY-` followed by the field name.
- Defined as fields within the `SYST` structure.

---

## 2. SYST Structure

All system variables in ABAP belong to a single global structure called **`SYST`**.

- Every system field can be accessed using `SY-<fieldname>` (shorthand) or `SYST-<fieldname>` (full form).
- In practice, `SY-` is universally used and preferred.

```abap
" Both of these are equivalent:
WRITE SY-UNAME.
WRITE SYST-UNAME.
```

> **Note:** You should treat system variables as **read-only** in most cases. Modifying them directly can lead to unpredictable program behavior.

---

## 3. Common System Variables

---

### SY-SUBRC – Return Code

`SY-SUBRC` is one of the most frequently used system variables. It holds the **return code** of the last executed ABAP statement or operation, indicating whether it was successful or not.

| Value | Meaning |
|---|---|
| `0` | Operation was **successful** |
| Non-zero (e.g. `4`, `8`) | Operation was **not successful** |

**Common operations that set SY-SUBRC:**

| Operation | SY-SUBRC = 0 when... |
|---|---|
| `SELECT` | At least one record was found |
| `READ TABLE` | Entry was found in the internal table |
| `FIND` / `SEARCH` | Pattern was found in string |
| `CALL FUNCTION` | Function module executed without exception |
| `OPEN DATASET` | File opened successfully |

**Example:**
```abap
SELECT SINGLE * FROM mara INTO @DATA(ls_mara)
  WHERE matnr = '000000000000000001'.

IF SY-SUBRC = 0.
  WRITE 'Material found!'.
ELSE.
  WRITE 'Material not found.'.
ENDIF.
```

> **Best Practice:** Always check `SY-SUBRC` immediately after operations like `SELECT`, `READ TABLE`, or `CALL FUNCTION` to handle success and failure scenarios gracefully.

---

### SY-INDEX – Loop Index

`SY-INDEX` holds the **current iteration number** of a `DO` or `WHILE` loop. It starts at `1` and increments by `1` with each pass.

- Resets to `1` at the start of each new loop.
- Only relevant inside `DO` and `WHILE` loops.

**Example:**
```abap
DO 4 TIMES.
  WRITE: / 'Current SY-INDEX:', SY-INDEX.
ENDDO.
```

**Output:**
```
Current SY-INDEX: 1
Current SY-INDEX: 2
Current SY-INDEX: 3
Current SY-INDEX: 4
```

> **Note:** Do not confuse `SY-INDEX` with `SY-TABIX`. `SY-INDEX` is for `DO`/`WHILE` loops; `SY-TABIX` is for `LOOP AT <itab>`.

---

### SY-TABIX – Internal Table Row Index

`SY-TABIX` holds the **current row index** when iterating over an internal table using a `LOOP AT` statement. It reflects the line number of the row currently being processed.

- Starts at `1` for the first row.
- Also updated after `READ TABLE` — it holds the index of the found entry.

**Example:**
```abap
LOOP AT lt_employees INTO ls_employee.
  WRITE: / 'Row:', SY-TABIX, '| Name:', ls_employee-name.
ENDLOOP.
```

**Output:**
```
Row: 1 | Name: Ankit
Row: 2 | Name: Priya
Row: 3 | Name: Rahul
```

---

### SY-DATUM – Current Date

`SY-DATUM` returns the **current system date** in SAP's internal format.

| Property | Detail |
|---|---|
| Internal format | `YYYYMMDD` |
| Data type | `D` (Date) |
| Display format | Depends on user profile / locale settings |

> **Important:** SAP **always stores** dates in `YYYYMMDD` format internally, regardless of regional settings. The display format (e.g. `DD.MM.YYYY` or `MM/DD/YYYY`) is controlled by the user's profile and does not affect the stored value.

**Example:**
```abap
WRITE: / 'Today''s Date:', SY-DATUM.
" Output (internal): 20260331
" Display may show: 31.03.2026 or 03/31/2026 depending on user settings
```

---

### SY-UZEIT – Current Time

`SY-UZEIT` returns the **current system time** in SAP's internal format.

| Property | Detail |
|---|---|
| Internal format | `HHMMSS` |
| Data type | `T` (Time) |

**Example:**
```abap
WRITE: / 'Current Time:', SY-UZEIT.
" Output: 143025  (represents 14:30:25)
```

---

### SY-UNAME – Logged-In User

`SY-UNAME` returns the **SAP logon name** of the user currently executing the program.

- Useful for logging, authorization checks, and personalizing output.
- The value is set at logon and does not change during the session.

**Example:**
```abap
WRITE: / 'Logged in as:', SY-UNAME.
" Output: ANKITKS
```

---

### SY-UCOMM – User Command

`SY-UCOMM` holds the **function code** triggered by the user's last action on a screen — such as clicking a button, pressing a function key, or selecting a menu item.

- Commonly used in **PAI (Process After Input)** modules of Screen Painter programs (Module Pool).
- The value corresponds to the **function code** assigned to the UI element in the screen layout.

**Example:**
```abap
CASE SY-UCOMM.
  WHEN 'SAVE'.
    PERFORM save_data.
  WHEN 'BACK'.
    LEAVE TO SCREEN 0.
  WHEN 'EXIT'.
    LEAVE PROGRAM.
ENDCASE.
```

> **Note:** `SY-UCOMM` is most relevant in **module pool / dialog programming**. In report programs, it is less commonly used.

---

## 4. Quick Reference Table

| System Variable | Description | Internal Format | Typical Use |
|---|---|---|---|
| `SY-SUBRC` | Return code of last operation | `0` = success, other = fail | Error handling after DB/table operations |
| `SY-INDEX` | Current loop counter in `DO` / `WHILE` | Integer starting at `1` | Tracking iterations in unconditional/conditional loops |
| `SY-TABIX` | Current row index in `LOOP AT <itab>` | Integer starting at `1` | Tracking position while processing internal tables |
| `SY-DATUM` | Current system date | `YYYYMMDD` | Date calculations, logging, time-stamping |
| `SY-UZEIT` | Current system time | `HHMMSS` | Time calculations, logging, time-stamping |
| `SY-UNAME` | Logon name of current user | Character string | Authorization checks, audit logs, personalization |
| `SY-UCOMM` | Function code from last user action | Character string | Handling button clicks / user interactions in screens |

---

## 5. Usage Examples

### Logging with System Variables

```abap
DATA: lv_log TYPE STRING.

CONCATENATE 'User:' SY-UNAME
            '| Date:' SY-DATUM
            '| Time:' SY-UZEIT
            INTO lv_log SEPARATED BY ' '.

WRITE: / lv_log.
" Output: User: ANKITKS | Date: 20260331 | Time: 143025
```

---

### SY-SUBRC After READ TABLE

```abap
READ TABLE lt_employees INTO ls_employee
  WITH KEY empid = '1001'.

IF SY-SUBRC = 0.
  WRITE: / 'Found at row:', SY-TABIX.
ELSE.
  WRITE: / 'Employee not found.'.
ENDIF.
```

> **Note:** After `READ TABLE`, both `SY-SUBRC` (success/failure) and `SY-TABIX` (row index of the found entry) are updated simultaneously.
