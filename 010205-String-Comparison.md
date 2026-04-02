# String Comparison

---

## 1. String Comparison Operators Overview

**String comparison operators** are special operators used to compare strings in ABAP. Unlike standard relational operators (`=`, `<>`, `<`, `>`), these operators perform **character-level or substring-level comparisons** and are specifically designed for character data types.

### Compatible Data Types

String comparison operators are applicable to data objects of the following types:

| Data Type | Name |
|---|---|
| `C` | Character |
| `N` | Numeric Character |
| `D` | Date |
| `T` | Time |
| `STRING` | Variable-length String |

### The 8 String Comparison Operators

| Operator | Full Name |
|---|---|
| `CO` | Contains Only |
| `CN` | Contains Not Only |
| `CA` | Contains Any |
| `NA` | Contains Not Any |
| `CS` | Contains String |
| `NS` | Contains No String |
| `CP` | Contains Pattern |
| `NP` | Contains No Pattern |

> **Real-World Use Case:** String comparison operators are extremely useful for **input validation** — for example, checking that a password contains at least one special character, one digit, and one uppercase letter.

---

## 2. Role of SY-FDPOS

`SY-FDPOS` is a system variable that plays a central role in string comparison operations. After every string comparison, SAP sets `SY-FDPOS` to a value that provides positional information about the result.

| Scenario | SY-FDPOS value |
|---|---|
| Condition is **TRUE** | Offset (position) of the first relevant character found |
| Condition is **FALSE** | Length of `V1` (acts as a sentinel value indicating no match) |

> **Note:** The exact meaning of `SY-FDPOS` varies per operator — whether the condition is true or false determines what position it points to. Each operator's section below specifies exactly what `SY-FDPOS` returns in both cases.

> **Offset is zero-indexed** — position `0` is the first character of the string.

---

## 3. Operators – Detailed Reference

---

### CO – Contains Only

**Checks whether `V1` contains *only* characters that are present in `V2`.**

- Every single character in `V1` must exist somewhere in `V2`.
- Order and repetition do not matter — it is purely a character membership check.
- **Case-sensitive.**

```abap
IF V1 CO V2.
  " Every character in V1 is present in V2
ENDIF.
```

| Condition | Result | SY-FDPOS |
|---|---|---|
| TRUE | V1 only contains characters that are in V2 | Length of V1 |
| FALSE | V1 contains at least one character not in V2 | Offset of first character in V1 that is **not** in V2 |

**Example:**
```abap
DATA: lv_v1 TYPE STRING VALUE 'abc',
      lv_v2 TYPE STRING VALUE 'abcdef'.

IF lv_v1 CO lv_v2.
  WRITE 'True: all chars of V1 are in V2'.  " This executes
ENDIF.
" SY-FDPOS = 3 (length of V1)
```

---

### CN – Contains Not Only

**Checks whether `V1` contains at least one character that is *not* in `V2`.**

- This is the logical inverse of `CO`.
- True when `V1` has at least one character outside the character set of `V2`.
- **Case-sensitive.**

```abap
IF V1 CN V2.
  " V1 has at least one character not present in V2
ENDIF.
```

| Condition | Result | SY-FDPOS |
|---|---|---|
| TRUE | V1 contains a character not in V2 | Offset of first character in V1 that is **not** in V2 |
| FALSE | V1 only contains characters that are in V2 | Length of V1 |

**Example:**
```abap
DATA: lv_v1 TYPE STRING VALUE 'abcX',
      lv_v2 TYPE STRING VALUE 'abcdef'.

IF lv_v1 CN lv_v2.
  WRITE: 'True. First foreign char at offset:', SY-FDPOS.
  " Output: True. First foreign char at offset: 3  (X is at position 3)
ENDIF.
```

---

### CA – Contains Any

**Checks whether `V1` contains *at least one* character that is present in `V2`.**

- Only one matching character is needed for the condition to be true.
- **Case-sensitive.**

```abap
IF V1 CA V2.
  " V1 has at least one character from V2
ENDIF.
```

| Condition | Result | SY-FDPOS |
|---|---|---|
| TRUE | At least one character of V2 is found in V1 | Offset of the first character in V1 that is in V2 |
| FALSE | No character of V2 is found in V1 | Length of V1 |

**Example:**
```abap
DATA: lv_v1 TYPE STRING VALUE 'Hello123',
      lv_v2 TYPE STRING VALUE '0123456789'.  " digit set

IF lv_v1 CA lv_v2.
  WRITE: 'Contains a digit at offset:', SY-FDPOS.
  " Output: Contains a digit at offset: 5  ('1' is the first digit)
ENDIF.
```

> **Tip:** `CA` is perfect for checking if a string contains any digit, any special character, or any character from a defined set.

---

### NA – Contains Not Any

**Checks whether `V1` does *not* contain any character from `V2`.**

- True only when there is absolutely no overlap between the characters of `V1` and `V2`.
- This is the logical inverse of `CA`.
- **Case-sensitive.**

```abap
IF V1 NA V2.
  " V1 has no character from V2 at all
ENDIF.
```

| Condition | Result | SY-FDPOS |
|---|---|---|
| TRUE | No character of V2 is found in V1 | Length of V1 |
| FALSE | At least one character of V2 is found in V1 | Offset of first character in V1 that is in V2 |

**Example:**
```abap
DATA: lv_v1 TYPE STRING VALUE 'HelloWorld',
      lv_v2 TYPE STRING VALUE '0123456789'.

IF lv_v1 NA lv_v2.
  WRITE 'No digits found in V1'.  " This executes
ENDIF.
```

---

### CS – Contains String

**Checks whether `V1` contains the entire string `V2` as a contiguous substring.**

- `V2` must appear as a complete, unbroken sequence within `V1`.
- **Case-insensitive** — `'hello'` and `'HELLO'` are treated as the same.
- Trailing spaces in `V2` are ignored.

```abap
IF V1 CS V2.
  " V2 appears as a substring inside V1
ENDIF.
```

| Condition | Result | SY-FDPOS |
|---|---|---|
| TRUE | V2 is found as a substring in V1 | Offset of the first character of V2 within V1 |
| FALSE | V2 is not found in V1 | Length of V1 |

**Example:**
```abap
DATA: lv_v1 TYPE STRING VALUE 'SAP ABAP Programming',
      lv_v2 TYPE STRING VALUE 'abap'.   " lowercase - still found due to case-insensitivity

IF lv_v1 CS lv_v2.
  WRITE: 'Found at offset:', SY-FDPOS.
  " Output: Found at offset: 4
ENDIF.
```

---

### NS – Contains No String

**Checks whether `V1` does *not* contain the string `V2` as a substring.**

- This is the logical inverse of `CS`.
- **Case-insensitive.**

```abap
IF V1 NS V2.
  " V2 does not appear anywhere in V1
ENDIF.
```

| Condition | Result | SY-FDPOS |
|---|---|---|
| TRUE | V2 is not found in V1 | Length of V1 |
| FALSE | V2 is found as a substring in V1 | Offset of the first character of V2 within V1 |

**Example:**
```abap
DATA: lv_v1 TYPE STRING VALUE 'Hello World',
      lv_v2 TYPE STRING VALUE 'SAP'.

IF lv_v1 NS lv_v2.
  WRITE 'SAP not found in V1'.  " This executes
ENDIF.
```

---

### CP – Contains Pattern

**Checks whether `V1` matches the pattern defined in `V2`, which can include wildcard and escape characters.**

- The most powerful string comparison operator — supports **pattern matching**.
- **Case-insensitive.**
- Supports three special characters in the pattern (see [Section 4](#4-wildcard-and-escape-characters-cp--np)).

```abap
IF V1 CP V2.
  " V1 matches the pattern in V2
ENDIF.
```

| Condition | Result | SY-FDPOS |
|---|---|---|
| TRUE | V1 matches the pattern in V2 | Offset of the first character of the match in V1 |
| FALSE | V1 does not match the pattern | Length of V1 |

**Example:**
```abap
DATA: lv_v1 TYPE STRING VALUE 'Hello World',
      lv_v2 TYPE STRING VALUE 'H*World'.   " * matches any sequence

IF lv_v1 CP lv_v2.
  WRITE 'Pattern matched!'.  " This executes
ENDIF.
```

---

### NP – Contains No Pattern

**Checks whether `V1` does *not* match the pattern defined in `V2`.**

- The logical inverse of `CP`.
- **Case-insensitive.**
- Supports the same wildcard and escape characters.

```abap
IF V1 NP V2.
  " V1 does not match the pattern in V2
ENDIF.
```

| Condition | Result | SY-FDPOS |
|---|---|---|
| TRUE | V1 does not match the pattern | Length of V1 |
| FALSE | V1 matches the pattern in V2 | Offset of the first character of the match in V1 |

---

## 4. Wildcard and Escape Characters (CP / NP)

The `CP` and `NP` operators support three special characters within the pattern (`V2`):

| Character | Name | Behavior |
|---|---|---|
| `*` | Wildcard – Multiple | Matches **any sequence of characters** (including empty) |
| `+` | Wildcard – Single | Matches **exactly one** character (any character) |
| `#` | Escape Character | Treats the **next character literally** — disables its special meaning |

### Escape Character `#` – When to Use It

`#` (the escape character) is used when you need to search for a literal `*`, `+`, or `#` inside a string — characters that would otherwise be treated as wildcards.

It can also be used to make a specific character **case-sensitive** within an otherwise case-insensitive search.

Three things `#` can escape:
1. A literal `*` (to search for an actual asterisk)
2. A literal `+` (to search for an actual plus sign)
3. A literal `#` (to search for an actual hash symbol)

### Examples

```abap
DATA: lv_v1 TYPE STRING,
      lv_v2 TYPE STRING.

" * matches any sequence
lv_v1 = 'SAPProgramming2026'.
lv_v2 = 'SAP*2026'.
IF lv_v1 CP lv_v2.
  WRITE 'Matched with *'.   " Executes — * covers 'Programming'
ENDIF.

" + matches exactly one character
lv_v1 = 'SAP'.
lv_v2 = 'S+P'.
IF lv_v1 CP lv_v2.
  WRITE 'Matched with +'.   " Executes — + covers 'A'
ENDIF.

" # escapes the next character (search for literal *)
lv_v1 = '100*200'.
lv_v2 = '100#*200'.          " #* means literal asterisk
IF lv_v1 CP lv_v2.
  WRITE 'Found literal *'.   " Executes
ENDIF.
```

---

## 5. Quick Reference Table

| Operator | Full Name | True When | Case Sensitive | SY-FDPOS (True) | SY-FDPOS (False) |
|---|---|---|---|---|---|
| `CO` | Contains Only | All chars in V1 are in V2 | Yes | Length of V1 | Offset of first char in V1 not in V2 |
| `CN` | Contains Not Only | V1 has a char not in V2 | Yes | Offset of first char in V1 not in V2 | Length of V1 |
| `CA` | Contains Any | V1 has at least one char from V2 | Yes | Offset of first matching char in V1 | Length of V1 |
| `NA` | Contains Not Any | V1 has no char from V2 | Yes | Length of V1 | Offset of first matching char in V1 |
| `CS` | Contains String | V2 is a substring of V1 | No | Offset of V2's start in V1 | Length of V1 |
| `NS` | Contains No String | V2 is not a substring of V1 | No | Length of V1 | Offset of V2's start in V1 |
| `CP` | Contains Pattern | V1 matches pattern V2 (`*` `+` `#`) | No | Offset of match start in V1 | Length of V1 |
| `NP` | Contains No Pattern | V1 does not match pattern V2 | No | Length of V1 | Offset of match start in V1 |

> **Pattern:** TRUE and FALSE SY-FDPOS values are always **mirror opposites** for each operator pair (CO/CN, CA/NA, CS/NS, CP/NP).

---

## 6. CO vs CS – Key Distinction

These two are the most commonly confused operators. Here is a clear side-by-side breakdown:

| Feature | `CO` (Contains Only) | `CS` (Contains String) |
|---|---|---|
| What it checks | Individual **character membership** | Entire **substring presence** |
| Order matters? | No — any arrangement of characters | Yes — V2 must appear as a contiguous sequence |
| Case sensitive? | Yes | No |
| Example (True) | `'abc' CO 'abcdef'` — all chars of V1 exist in V2 | `'Hello World' CS 'world'` — 'world' found in V1 |
| Example (False) | `'abcX' CO 'abcdef'` — 'X' is not in V2 | `'Hello' CS 'xyz'` — 'xyz' not found in V1 |

**Mental model:**
- `CO` → *"Is V1 built entirely from the characters available in V2?"* (like a Scrabble tile check)
- `CS` → *"Does the exact sequence V2 appear somewhere inside V1?"* (like a substring search)

---

## 7. Practical Example – Password Validation

A common real-world use of string comparison operators is **password validation**. For example, enforcing that a password must contain:
- At least one **uppercase letter**
- At least one **digit**
- At least one **special character**

```abap
DATA: lv_password   TYPE STRING VALUE 'MyPass@1',
      lv_digits     TYPE STRING VALUE '0123456789',
      lv_specials   TYPE STRING VALUE '!@#$%^&*()_+-=',
      lv_uppercase  TYPE STRING VALUE 'ABCDEFGHIJKLMNOPQRSTUVWXYZ',
      lv_valid      TYPE ABAP_BOOL VALUE ABAP_TRUE.

" Check: contains at least one digit
IF lv_password NA lv_digits.
  WRITE / 'Password must contain at least one digit.'.
  lv_valid = ABAP_FALSE.
ENDIF.

" Check: contains at least one special character
IF lv_password NA lv_specials.
  WRITE / 'Password must contain at least one special character.'.
  lv_valid = ABAP_FALSE.
ENDIF.

" Check: contains at least one uppercase letter
IF lv_password NA lv_uppercase.
  WRITE / 'Password must contain at least one uppercase letter.'.
  lv_valid = ABAP_FALSE.
ENDIF.

IF lv_valid = ABAP_TRUE.
  WRITE / 'Password is valid!'.
ENDIF.
```

> **Output for `'MyPass@1'`:** `Password is valid!`
> — It contains a digit (`1`), a special char (`@`), and an uppercase letter (`M`).

