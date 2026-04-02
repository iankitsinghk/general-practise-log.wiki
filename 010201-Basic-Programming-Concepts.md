# Basic Programing Concepts

---

## 1. Introduction to ABAP Editor

The **ABAP Editor** is the primary tool used for writing and managing ABAP code. It is one of the core components of the **ABAP Workbench**.

| Property | Detail |
|---|---|
| Transaction Code | `SE38` |
| Keyword Color | Blue |
| Custom Program Prefix | Must start with `Z` or `Y` |

> **Note:** A **statement** in ABAP is a sequence of words that ends with a **period (`.`)**.

---

## 2. ABAP Editor – Functionalities

### Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Save | `Ctrl + S` |
| Syntax Check | `Ctrl + F2` |
| Activation | `Ctrl + F3` |
| Execute | `F8` |
| Display / Change Mode | `Ctrl + F1` |
| Display Object List | `Ctrl + Shift + F5` |

---

### Pretty Printer

The **Pretty Printer** is used to auto-format ABAP source code, making it cleaner and more readable.

- **Shortcut:** `Shift + F1`
- **Features:**
  - Indentation of code blocks
  - Convert keywords to uppercase or lowercase

---

### Comments

Comments are explanatory notes added to the source code. They are **ignored by the ABAP compiler** during program generation.

| Type | Syntax | Usage |
|---|---|---|
| Full-line comment | `*` at the start of a line | Entire line is treated as a comment |
| Inline comment | `"` anywhere in a line | Everything after `"` on that line is a comment |

**Shortcuts:**

| Action | Shortcut |
|---|---|
| Comment out lines | `Ctrl + ,` |
| Uncomment lines | `Ctrl + .` |

---

## 3. Data Types

A **data type** is a template that defines the technical attributes of data objects. Data types themselves **do not occupy memory** — they are only blueprints.

Data types can be defined:
- Independently within an ABAP program
- In the **ABAP Dictionary** (SE11)

### Categories of Data Types

```
Data Types
├── Elementary Types
│   ├── Fixed Length:  C, N, I, P, F, D, T, X
│   └── Variable Length: STRING, XSTRING
├── Complex Types
│   ├── Structure Type
│   └── Table Type
└── Reference Types
    ├── Data Reference
    └── Object Reference
        ├── Class Reference
        └── Interface Reference
```

---

### Elementary Data Types

These are **predefined** in ABAP and are not composed of other types.

#### Fixed Length Types

| Type | Name | Description |
|---|---|---|
| `C` | Character | Alphanumeric characters |
| `N` | Numeric Character | Digits 0–9 stored as characters |
| `D` | Date | Format: `YYYYMMDD` |
| `T` | Time | Format: `HHMMSS` |
| `I` | Integer | Whole numbers |
| `P` | Packed Decimal | Decimal numbers (used with `DECIMALS`) |
| `F` | Floating Point | Floating-point numbers |
| `X` | Hexadecimal | Raw byte data |

#### Variable Length Types

| Type | Description |
|---|---|
| `STRING` | Variable-length character string |
| `XSTRING` | Variable-length raw byte string |

---

### Complex Data Types

There are **no predefined** complex data types in ABAP. They are built as combinations of elementary types.

| Type | Description |
|---|---|
| **Structure** | A group of fields of different types (like a row in a table) |
| **Table Type** | An internal table — a list of rows of a structure or elementary type |

---

### Reference Data Types

There are **no predefined** reference data types in ABAP. They hold a reference (pointer) to another object.

| Type | Description |
|---|---|
| **Data Reference** | Reference to a data object |
| **Class Reference** | Reference to a class instance |
| **Interface Reference** | Reference to an interface implementation |

**Example:**
```abap
DATA lo_object TYPE REF TO zclass.
```
- `lo_object` — name of the data object
- `TYPE REF TO` — keyword for reference type
- `zclass` — name of an already existing class

---

## 4. Data Objects

A **data object** is an **instance** of a data type. Unlike a data type (which is just a template), a data object:
- Holds actual data/content
- **Occupies memory space** based on its associated data type

**Example:**
```abap
DATA lv_empid(20) TYPE N.
lv_empid = 10.
```

| Part | Role |
|---|---|
| `DATA` | Keyword to declare a data object |
| `lv_empid` | Name of the data object |
| `(20)` | Length |
| `TYPE` | Keyword |
| `N` | Data type (Numeric Character) |

> **Key Concept:** The data type is only a template and takes no memory. The data object occupies memory based on the data type.

---

## 5. Types of Data Objects

```
Data Objects
├── Literals (Unnamed)
│   ├── Numeric Literals
│   └── Character Literals
└── Named Data Objects
    ├── Variables
    ├── Constants
    └── Text Symbols
```

---

### Literals (Unnamed Data Objects)

Literals have **no name** and are fully defined by their value.

| Type | Description | Examples |
|---|---|---|
| **Numeric Literal** | A sequence of digits | `123`, `-456`, `0` |
| **Character Literal** | Alphanumeric characters in single quotes | `'SAP ABAP'`, `'Test 123'` |

---

### Named Data Objects

#### 1. Variables

Variables are data objects whose **contents can be changed** at runtime.

Declared using: `DATA`, `CLASS-DATA`, `STATICS`, `PARAMETERS`, `SELECT-OPTIONS`, `RANGES`

```abap
DATA lv_empid(20) TYPE N.
lv_empid = 10.   " First assignment
lv_empid = 20.   " Value changed
```

#### 2. Constants

Constants are data objects whose **contents cannot be changed** after declaration.

Declared using: `CONSTANTS`

```abap
CONSTANTS lc_pi TYPE P DECIMALS 3 VALUE '3.141'.
```

#### 3. Text Symbols

- Text symbols are data objects **not declared within the program** itself.
- They are defined as part of the program's **Text Elements** (accessible via `Goto > Text Elements > Text Symbols` in SE38).
- Useful for language-dependent texts and translations.

---

## 6. Character vs Numeric Data Types

### Character (Non-Numeric) Data Types

| Type | Name |
|---|---|
| `C` | Character |
| `N` | Numeric Character |
| `D` | Date |
| `T` | Time |
| `STRING` | Variable-length String |

> **Why is `N` a Character type?**
> Even though `N` only accepts digits 0–9, the system stores them **as characters** internally, not as true numeric values. Arithmetic operations are not possible on `N`.

> **Note:** `STRING` is also classified as a character data type because string operations (concatenation, substring, etc.) are only possible on character/non-numeric types.

### Numeric Data Types

| Type | Name |
|---|---|
| `I` | Integer |
| `F` | Float |
| `P` | Packed Decimal |

### Default Initialization Values

| Category | Initial Value |
|---|---|
| Character types | `' '` (spaces / blank) |
| Numeric types | `0` (zero) |

---

### Program Structure

Every ABAP program has 3 fundamental components:

```
[ Input ]  →  [ Processing Logic ]  →  [ Output ]
(optional)
```

---

## 7. WRITE Statement

The `WRITE` statement is the basic ABAP statement for **displaying data on the screen** (classical reports).

### Syntax

```abap
WRITE <variable | literal>.
```

### Example

```abap
DATA: num  TYPE I       VALUE 1,
      name(25) TYPE C   VALUE 'Leena'.

WRITE: 'The number is', num,
     / 'The name is', name.
```

### Key Formatting Options

| Option | Purpose |
|---|---|
| `/` | Outputs content on a **new line** |
| `(n)` | Defines output field width of `n` characters |

---

## 8. Chain Operator

The **chain operator** (`:`) is used to combine multiple similar statements into a single, more concise chain statement. It avoids repetition of the same keyword.

### Without Chain Operator

```abap
WRITE var1.
WRITE var2.
WRITE var3.
```

### With Chain Operator

```abap
WRITE: var1, var2, var3.
```

The `:` tells ABAP: *"apply the preceding keyword to each of the following comma-separated operands."*

> **Tip:** The chain operator works with many ABAP statements beyond `WRITE`, such as `DATA:`, `MOVE:`, `CLEAR:`, etc.

