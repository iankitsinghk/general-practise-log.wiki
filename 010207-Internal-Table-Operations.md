# Internal Table Operations

---

## 1. Internal Table Operations Overview

Once an internal table is declared and populated, ABAP provides a set of dedicated statements to **insert, read, modify, delete, and manage** the data within it.

| Operation | Statement | Purpose |
|---|---|---|
| Insert | `APPEND` | Add a row at the end |
| Delete | `DELETE` | Remove rows by condition or index |
| Modify | `MODIFY` | Update existing rows |
| Read all | `LOOP AT` | Iterate over rows one by one |
| Read one | `READ TABLE` | Read a specific row by key or index |
| Clear | `CLEAR` / `REFRESH` | Empty the internal table or work area |
| Aggregate | `COLLECT` | Sum numeric fields grouped by character fields |
| Sort | `SORT` | Sort rows ascending or descending |
| Count | `DESCRIBE TABLE` | Get the number of rows |

---

## 2. APPEND

**Purpose:** Insert a row **at the end** of an internal table.

The typical pattern is: populate the work area fields → `APPEND` to the internal table → `CLEAR` the work area for reuse.

### Syntax

```abap
APPEND <wa> TO <itab>.
```

### Example

```abap
TYPES : BEGIN OF lty_fl_data,
          carrid TYPE s_carr_id,
          connid TYPE s_conn_id,
          fldate TYPE s_date,
        END OF lty_fl_data.

DATA : lt_fl_data  TYPE TABLE OF lty_fl_data,
       lwa_fl_data TYPE lty_fl_data.

lwa_fl_data-carrid = 'AKS'.
lwa_fl_data-connid = '1267'.
lwa_fl_data-fldate = '20261025'.
APPEND lwa_fl_data TO lt_fl_data.
CLEAR lwa_fl_data.              " Always CLEAR the WA after APPEND

lwa_fl_data-carrid = 'SS'.
lwa_fl_data-connid = '1433'.
lwa_fl_data-fldate = '20230312'.
APPEND lwa_fl_data TO lt_fl_data.
CLEAR lwa_fl_data.
```

**Result — lt_fl_data:**

| # | CARRID | CONNID | FLDATE |
|---|---|---|---|
| 1 | AKS | 1267 | 20261025 |
| 2 | SS | 1433 | 20230312 |

> **Best Practice:** Always `CLEAR` the work area after every `APPEND`. If you skip it, leftover values from the previous row will bleed into the next entry.

---

## 3. DELETE

**Purpose:** Remove one or more rows from an internal table.

Two approaches are available — by condition (`WHERE`) or by position (`INDEX`).

### 3.1 DELETE using WHERE

Deletes **all rows** that match the condition.

```abap
DELETE <itab> WHERE <condition>.
```

```abap
DELETE lt_fl_data WHERE fldate = '20261005'.
" Removes every row where fldate equals 20261005
```

### 3.2 DELETE using INDEX

Deletes the row at a **specific position** in the table.

```abap
DELETE <itab> INDEX <n>.
```

```abap
DELETE lt_fl_data INDEX 2.
" Removes the 2nd row from the table
```

### WHERE vs INDEX

| Variant | Deletes | Use when |
|---|---|---|
| `WHERE` | All matching rows | Condition-based removal |
| `INDEX` | Exactly one row at a specific position | Position-based removal |

---

## 4. MODIFY

**Purpose:** Update the contents of an existing row in the internal table.

The typical pattern is: loop over the table → find the row to change → update the work area → `MODIFY` back using `TRANSPORTING` to specify which field(s) to update.

### Syntax

```abap
MODIFY <itab> FROM <wa> TRANSPORTING <field1> <field2> ...
```

| Part | Role |
|---|---|
| `MODIFY` | Keyword |
| `<itab>` | The internal table to update |
| `FROM <wa>` | Work area containing the new values |
| `TRANSPORTING` | Keyword — specifies which fields to update (others untouched) |

### Example

```abap
LOOP AT lt_fl_data INTO lwa_fl_data.
  IF lwa_fl_data-carrid = 'AKS'.
    lwa_fl_data-connid = '7777'.
    MODIFY lt_fl_data FROM lwa_fl_data TRANSPORTING connid.
  ENDIF.
ENDLOOP.
" Only the 'connid' field is updated for rows where carrid = 'AKS'
```

> **Note:** `TRANSPORTING` limits the update to only the listed fields. Without it, the entire row would be replaced — which could accidentally overwrite fields you didn't intend to change.

---

## 5. LOOP AT

**Purpose:** Read and process **every row** of an internal table one at a time, moving each row into the work area for processing.

- `SY-INDEX` does **not** apply inside `LOOP AT` — use `SY-TABIX` instead (it holds the current row index).
- Every `LOOP AT` must be closed with `ENDLOOP`.

### Syntax

```abap
LOOP AT <itab> INTO <wa>.
  <statement block>
ENDLOOP.
```

### Example — Displaying all rows

```abap
LOOP AT lt_fl_data INTO lwa_fl_data.
  WRITE : / lwa_fl_data-carrid, lwa_fl_data-connid, lwa_fl_data-fldate.
ENDLOOP.
```

### Example — Conditional processing inside a loop

```abap
LOOP AT lt_fl_data INTO lwa_fl_data.
  IF lwa_fl_data-carrid = 'SS'.
    WRITE : / 'Found SS at row:', SY-TABIX.
  ENDIF.
ENDLOOP.
```

> **Tip:** `EXIT`, `CONTINUE`, and `CHECK` (from note 02) all work inside `LOOP AT` for controlling iteration flow.

---

## 6. READ TABLE

**Purpose:** Read **only the first matching row** from the internal table into the work area.

- Always check `SY-SUBRC` after `READ TABLE` — `0` means found, non-zero means not found.
- `SY-TABIX` is set to the index of the found row (useful for subsequent `MODIFY` or `DELETE INDEX`).

### 6.1 READ TABLE WITH KEY

Searches for the first row where the specified field matches the given value.

```abap
READ TABLE <itab> INTO <wa> WITH KEY <field> = <value>.
```

```abap
READ TABLE lt_fl_data INTO lwa_fl_data WITH KEY carrid = 'SS'.
IF sy-subrc = 0.
  WRITE : / lwa_fl_data-carrid, lwa_fl_data-connid, lwa_fl_data-fldate.
ELSE.
  WRITE : / 'No matching record found'.
ENDIF.
```

### 6.2 READ TABLE INDEX

Reads the row at a specific position.

```abap
READ TABLE <itab> INTO <wa> INDEX <n>.
```

```abap
READ TABLE lt_fl_data INTO lwa_fl_data INDEX 3.
IF sy-subrc = 0.
  WRITE : / lwa_fl_data-carrid, lwa_fl_data-connid, lwa_fl_data-fldate.
ELSE.
  WRITE : / 'No matching record found'.
ENDIF.
```

### WITH KEY vs INDEX

| Variant | Reads | Use when |
|---|---|---|
| `WITH KEY` | First row matching a field value | Content-based lookup |
| `INDEX` | Row at a specific position | Position-based access |

> **Important:** `READ TABLE` always reads only the **first** matching record. If multiple rows match the key, the others are ignored. Use `LOOP AT ... WHERE` if you need all matching rows.

---

## 7. CLEAR and REFRESH

**Purpose:** Empty the contents of a work area or internal table.

### Syntax

```abap
CLEAR  : <itab_or_wa>.    " Works on both WA and internal table
REFRESH : <itab>.          " Works on internal table only
```

### Example

```abap
CLEAR   : lwa_fl_data.     " Clears the work area (single row)
CLEAR   : lt_fl_data.      " Clears all rows of the internal table
REFRESH : lt_fl_data.      " Same effect as CLEAR for internal tables
```

### CLEAR vs REFRESH

| Statement | Works on WA | Works on Itab | Effect on Itab |
|---|---|---|---|
| `CLEAR` | ✅ Yes | ✅ Yes | Removes all rows |
| `REFRESH` | ❌ No | ✅ Yes | Removes all rows |

> **Note:** For internal tables, `CLEAR` and `REFRESH` produce the same result — both remove all rows. The difference is that `CLEAR` is more versatile since it also works on work areas and individual variables. `REFRESH` is explicit — using it makes the intent (clearing a table) immediately clear to anyone reading the code.

---

## 8. COLLECT

**Purpose:** Aggregate (sum) **numeric field values** grouped by **unique character field combinations**.

`COLLECT` reads a work area and checks the target internal table for an existing row with matching **character (non-numeric) field values**. If found, it **adds** the numeric field values to the existing row. If not found, it **inserts** a new row.

### Data Type Classification for COLLECT

| Category | Types | COLLECT behavior |
|---|---|---|
| **Character (non-numeric)** | `C`, `N`, `D`, `T`, `STRING` | Used as **grouping key** — must match for aggregation |
| **Numeric** | `I`, `P`, `F` | Values are **summed** when keys match |

### Syntax

```abap
COLLECT <wa> INTO <itab>.
```

### Example

```abap
TYPES : BEGIN OF lty_comp_pay,
          company(3)     TYPE c,
          department(10) TYPE c,
          amount         TYPE s_price,       " Numeric — will be summed
        END OF lty_comp_pay.

DATA : lt_comp_data  TYPE TABLE OF lty_comp_pay,   " Source table
       lwa_comp_data TYPE lty_comp_pay,
       lt_comp_data2 TYPE TABLE OF lty_comp_pay.   " Target (aggregated) table

" Source data with duplicate company+department combos:
" ABC | HR       | 12000.00
" ABC | ADMIN    | 11000.00
" ABC | HR       | 10000.95   ← same key as row 1
" ABC | TRAINING | 16000.22
" ABC | ADMIN    |  6000.99   ← same key as row 2

LOOP AT lt_comp_data INTO lwa_comp_data.
  COLLECT lwa_comp_data INTO lt_comp_data2.
ENDLOOP.

" Result in lt_comp_data2:
" ABC | HR       | 22000.95   (12000 + 10000.95)
" ABC | ADMIN    | 17000.99   (11000 + 6000.99)
" ABC | TRAINING | 16000.22
```

> **⚠️ Critical Rule:** Never `COLLECT` into the **same** internal table you are looping over. This causes an infinite loop — the table keeps growing as you loop, and the loop never ends. Always use a **separate target table** for the result.

> **Case Sensitivity:** String values used as keys are **case-sensitive**. `'ADMIN'` and `'admin'` are treated as two different grouping keys — they will not be aggregated together.

---

## 9. SORT

**Purpose:** Sort the rows of an internal table by one or more fields.

- Default sort order is **ascending** if not specified.
- Use `DESCENDING` keyword to sort in descending order.
- Multi-column sort works as a **primary sort + sub-sort**.

### Syntax

```abap
SORT <itab> BY <field1> [ASCENDING|DESCENDING] <field2> [ASCENDING|DESCENDING].
```

### 9.1 Single Column Sort

```abap
SORT lt_fl_data BY connid.              " Ascending (default)
SORT lt_fl_data BY connid DESCENDING.   " Descending
```

### 9.2 Multi-Column Sort (Primary + Sub-sort)

```abap
SORT lt_fl_data BY carrid connid DESCENDING.
```

Here:
- `carrid` is sorted **ascending** (no keyword = default ascending)
- `connid` is sorted **descending**
- The sort of `connid` is applied **within each group of identical `carrid` values** — this is called **sub-sorting**

### Sub-sorting Explained

```
Before sort:           After SORT BY carrid connid DESCENDING:
carrid | connid        carrid | connid
-------|-------        -------|-------
SS     | 1933          AKS    | 7777     ← carrid group AKS
AKS    | 7777          CCF    | 1533     ← carrid group CCF
CCF    | 1533          SS     | 1933     ← carrid group SS, connid desc
SS     | 1433          SS     | 1433
```

> **Note:** The `DESCENDING` keyword only applies to the field it immediately follows. Fields without a keyword default to ascending.

---

## 10. DESCRIBE TABLE

**Purpose:** Return the **number of rows** currently in an internal table.

### Syntax

```abap
DESCRIBE TABLE <itab> LINES <lv_lines>.
```

| Part | Role |
|---|---|
| `DESCRIBE TABLE` | Keyword |
| `<itab>` | The internal table to inspect |
| `LINES` | Keyword |
| `<lv_lines>` | Variable (type `I`) that receives the row count |

### Example

```abap
DATA : lv_lines TYPE i.

DESCRIBE TABLE lt_fl_data LINES lv_lines.
WRITE : / 'Number of records:', lv_lines.
```

> **Use Case:** `DESCRIBE TABLE` is commonly used before loops or validations to check whether an internal table has any data before processing it — avoiding unnecessary processing on empty tables.

---

## 11. Quick Reference Table

| Operation | Statement | Key Rule |
|---|---|---|
| Insert at end | `APPEND lwa TO lt.` | Always `CLEAR` WA after appending |
| Delete by condition | `DELETE lt WHERE <cond>.` | Deletes all matching rows |
| Delete by position | `DELETE lt INDEX <n>.` | Deletes exactly one row |
| Update row | `MODIFY lt FROM lwa TRANSPORTING <fields>.` | Use `TRANSPORTING` to limit updated fields |
| Loop all rows | `LOOP AT lt INTO lwa. ENDLOOP.` | Use `SY-TABIX` for current row index |
| Read first match | `READ TABLE lt INTO lwa WITH KEY f = v.` | Always check `SY-SUBRC` |
| Read by position | `READ TABLE lt INTO lwa INDEX n.` | Always check `SY-SUBRC` |
| Clear WA | `CLEAR lwa.` | Resets all fields to initial values |
| Clear itab | `CLEAR lt.` or `REFRESH lt.` | Both remove all rows |
| Aggregate/sum | `COLLECT lwa INTO lt_target.` | Never collect into the same table you're looping |
| Sort ascending | `SORT lt BY field.` | Default — no keyword needed |
| Sort descending | `SORT lt BY field DESCENDING.` | `DESCENDING` applies to the field it follows |
| Multi-column sort | `SORT lt BY f1 f2 DESCENDING.` | Sub-sort within primary sort groups |
| Row count | `DESCRIBE TABLE lt LINES lv.` | Result stored in a type `I` variable |

