# Internal Table & Work Area Basics

---

## 1. Internal Tables Overview

An **internal table** is a temporary storage area on the **application layer** (not the database layer). It holds any number of records **at runtime** — meaning the data exists only while the program is executing. Once the program ends or the output is displayed, the internal table is cleared from memory.

### How Internal Tables Fit in the Flow

```
Database Table (DB Layer)
        │
        │  SELECT statement
        ▼
Internal Table (Application Layer - Runtime)
        │
        │  Program processes / formats data
        ▼
      Output
        │
        ▼
Internal Table is emptied (runtime ends)
```

> **Key Point:** Data is never processed directly from the database. It is first fetched into an internal table on the application layer, processed there, and then displayed. The internal table acts as a temporary in-memory buffer.

### Key Characteristics

- Temporary — exists only at runtime, not persisted anywhere
- Can hold **any number of rows**
- Primarily used for **storing and formatting data** fetched from a database table
- Lives on the **application layer** (not the database)

---

## 2. Work Area (WA)

A **Work Area** is also a temporary storage area on the application layer, but unlike an internal table, it holds only **a single row of data** at a time.

### Purpose

The work area is used to **process data from an internal table one row at a time**. Think of it as a staging area — you read one row from the internal table into the work area, process it, and then move to the next.

```
Internal Table (many rows)
┌──────────────────────┐
│  Row 1               │  ──► Work Area processes Row 1
│  Row 2               │  ──► Work Area processes Row 2
│  Row 3               │  ──► Work Area processes Row 3
│  ...                 │
└──────────────────────┘
```

### Internal Table vs Work Area

| Property | Internal Table | Work Area |
|---|---|---|
| Rows | Multiple | Single |
| Purpose | Store a collection of records | Process one record at a time |
| Declaration keyword | `TYPE TABLE OF` (structure) or `TYPE` (table type) | `TYPE` (always — never `TYPE TABLE OF`) |
| Can use table type? | Yes | **No — golden rule** |

---

## 3. Scope of Declaration

Both internal tables and work areas can be declared in two scopes:

| Scope | Where Defined | How Referenced |
|---|---|---|
| **Local** | Inside the ABAP program itself using `TYPES` / `DATA` | Only within that program |
| **Global** | In **SE11** (ABAP Dictionary) as a Structure or Table Type object | Reusable across multiple programs |

> **Why use global scope?** If the same structure is needed across multiple programs, defining it once in SE11 ensures consistency and avoids duplication. Any changes to the SE11 object automatically reflect in all programs referencing it.

---

## 4. Declaring Internal Tables and Work Areas

Both **Structure Type** and **Table Type** are **complex data types** — they are combinations of elementary data types (`C`, `N`, `I`, `D`, etc.).

---

### 4.1 Using Structure Type – Local Scope

A structure is defined locally in the program using `TYPES: BEGIN OF ... END OF`.

```abap
*--- Define a local structure type
TYPES : BEGIN OF lty_data,
          carrid TYPE s_carr_id,
          connid TYPE s_conn_id,
          fldate TYPE s_date,
        END OF lty_data.

*--- Declare internal table using structure type → TYPE TABLE OF
DATA : lt_data  TYPE TABLE OF lty_data.

*--- Declare work area using structure type → TYPE (NOT TYPE TABLE OF)
DATA : lwa_data TYPE lty_data.
```

> **Note:** The internal table uses `TYPE TABLE OF lty_data` while the work area uses just `TYPE lty_data`. Both reference the same structure, but the table holds multiple rows and the WA holds one.

---

### 4.2 Using Structure Type – Global Scope

A structure is created in **SE11** and referenced directly in the program by its name.

```abap
*--- Internal table using SE11 structure (ZAKS_AP_ITAB_STR_010206)
DATA : lt_data2  TYPE TABLE OF zaks_ap_itab_str_010206.

*--- Work area using SE11 structure
DATA : lwa_data2 TYPE zaks_ap_itab_str_010206.
```

Here `ZAKS_AP_ITAB_STR_010206` is a structure object created in SE11 (ABAP Dictionary). The declaration syntax is identical to local scope — just replace the local type name with the SE11 object name.

---

### 4.3 Using Table Type – Local Scope

A **table type** is a type that is already defined as a table (i.e., `TYPE TABLE OF <structure>`). When you use it to declare an internal table, you use just `TYPE` — not `TYPE TABLE OF` — because the table nature is already baked into the type.

```abap
*--- Define a local table type (already a table of lty_data)
TYPES : ltty_data TYPE TABLE OF lty_data.

*--- Declare internal table using table type → TYPE (not TYPE TABLE OF)
DATA : lt_data3 TYPE ltty_data.
```

> **Why `TYPE` and not `TYPE TABLE OF`?**
> Because `ltty_data` is already a table type. Writing `TYPE TABLE OF ltty_data` would mean "a table of tables" — which is wrong. Since the type itself already describes a table, `TYPE` alone is correct.

---

### 4.4 Using Table Type – Global Scope

A **Table Type** object is created in SE11 (built on top of a structure like `ZAKS_AP_ITAB_STR_010206`) and referenced directly.

```abap
*--- Internal table using SE11 table type (ZAKS_AP_ITAB_TTY_010206)
DATA : lt_data4 TYPE zaks_ap_itab_tty_010206.
```

Here `ZAKS_AP_ITAB_TTY_010206` is a Table Type object in SE11, built using the structure `ZAKS_AP_ITAB_STR_010206`. Again — just `TYPE`, never `TYPE TABLE OF`, because the SE11 object is already a table type.

---

## 5. Structure Type vs Table Type

This is one of the most important conceptual distinctions when working with internal tables.

| Feature | Structure Type | Table Type |
|---|---|---|
| What it defines | A single row (fields and their types) | A collection of rows (a table of a structure) |
| ABAP keyword | `TYPES: BEGIN OF ... END OF` | `TYPES: ltty TYPE TABLE OF <structure>` |
| SE11 object type | Structure | Table Type |
| To declare an itab | `TYPE TABLE OF <structure>` | `TYPE <table_type>` |
| To declare a WA | `TYPE <structure>` | ❌ Not allowed |
| Analogy | A row template | A ready-made table blueprint |

### Visual Analogy

```
Structure Type (lty_data)         Table Type (ltty_data)
┌─────────────────────┐           ┌─────────────────────┐
│ carrid │ connid │ fldate │       │ ← already a table → │
│ (row definition)    │           │  of lty_data rows   │
└─────────────────────┘           └─────────────────────┘
        │                                   │
        ▼                                   ▼
DATA lt TYPE TABLE OF lty_data.   DATA lt TYPE ltty_data.
DATA lwa TYPE lty_data.           ❌ DATA lwa TYPE ltty_data.
```

---

## 6. Golden Rules

> 🔒 **Rule 1:** A Work Area is **never** declared using a Table Type. Always use `TYPE <structure>` for WA.

> 🔒 **Rule 2:** When declaring an internal table using a **Structure Type**, use `TYPE TABLE OF <structure>`.

> 🔒 **Rule 3:** When declaring an internal table using a **Table Type**, use just `TYPE <table_type>` — never `TYPE TABLE OF <table_type>`.

---

## 7. Quick Reference Table

| What to declare | Type used | Syntax | Scope |
|---|---|---|---|
| Internal table | Local structure type | `DATA lt TYPE TABLE OF lty_data.` | Local |
| Work area | Local structure type | `DATA lwa TYPE lty_data.` | Local |
| Internal table | Global structure (SE11) | `DATA lt TYPE TABLE OF zaks_str.` | Global |
| Work area | Global structure (SE11) | `DATA lwa TYPE zaks_str.` | Global |
| Internal table | Local table type | `DATA lt TYPE ltty_data.` | Local |
| Internal table | Global table type (SE11) | `DATA lt TYPE zaks_tty.` | Global |
| Work area | Table type | ❌ Not allowed | — |

