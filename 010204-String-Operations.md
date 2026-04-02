# String Operations

---

## 1. Strings in ABAP

A **string** is a collection/sequence of characters. In ABAP, `STRING` is an **elementary data type of variable length** — meaning its size adjusts dynamically based on the content it holds, unlike fixed-length types like `C`.

### Data Types Compatible with String Operations

String operations in ABAP are **not limited to the `STRING` type alone**. They are applicable to any data object of the following types:

| Data Type | Name |
|---|---|
| `C` | Character |
| `N` | Numeric Character |
| `D` | Date |
| `T` | Time |
| `STRING` | Variable-length String |

> **Important:** String operations are **only** applicable to character/non-numeric data types listed above. Numeric types like `I`, `P`, and `F` do not support string operations.

### STRING vs C – Key Difference

| Property | `C` (Character) | `STRING` |
|---|---|---|
| Length type | Fixed (defined at declaration) | Variable (adjusts dynamically) |
| Declaration | `DATA lv_name(25) TYPE C.` | `DATA lv_name TYPE STRING.` |
| Memory | Always occupies declared length | Occupies only as much as needed |
| Trailing spaces | Padded with spaces to fill length | No trailing space padding |

---

## 2. String Operations Overview

ABAP provides a rich set of built-in string operations:

| # | Operation | Purpose |
|---|---|---|
| 1 | `CONCATENATE` | Combine multiple strings into one |
| 2 | `SPLIT` | Divide a string into parts using a separator |
| 3 | `CONDENSE` | Remove leading/trailing spaces and compress internal spaces |
| 4 | `STRLEN` | Get the length of a string |
| 5 | `FIND` | Search for a pattern within a string |
| 6 | `TRANSLATE` | Convert case or replace characters using a pattern |
| 7 | `SHIFT` | Shift string content left, right, or circularly |
| 8 | Substring | Extract or manipulate a part of a string |

---

## 3. CONCATENATE

**Purpose:** Combine two or more strings into a single result string.

### Syntax

```abap
CONCATENATE <c1> <c2> ... <cn> INTO <c> SEPARATED BY <s>.
```

| Part | Role |
|---|---|
| `CONCATENATE` | Keyword |
| `<c1> ... <cn>` | Individual source strings to be joined |
| `INTO` | Keyword |
| `<c>` | Target variable that holds the final combined string |
| `SEPARATED BY` | Keyword (optional) |
| `<s>` | Separator inserted between each string |

### Examples

```abap
DATA: lv_first  TYPE STRING VALUE 'Hello',
      lv_second TYPE STRING VALUE 'World',
      lv_result TYPE STRING.

" Without separator
CONCATENATE lv_first lv_second INTO lv_result.
WRITE lv_result.  " Output: HelloWorld

" With separator (space)
CONCATENATE lv_first lv_second INTO lv_result SEPARATED BY ' '.
WRITE lv_result.  " Output: Hello World

" With a custom separator
CONCATENATE lv_first lv_second INTO lv_result SEPARATED BY '-'.
WRITE lv_result.  " Output: Hello-World
```

> **Note:** If `SEPARATED BY` is omitted, the strings are joined directly without any separator. `SY-SUBRC` is set to `0` if the operation is successful.

---

## 4. SPLIT

**Purpose:** Divide a string into multiple parts using a defined separator.

- A **recognizable separator** is mandatory — it must actually exist within the string.
- If there are more parts than target variables, the remaining content is placed into the last variable.
- If there are fewer parts than target variables, the remaining variables are cleared.

### Syntax

```abap
SPLIT <string> AT <separator> INTO <f1> <f2> <f3> ...
```

| Part | Role |
|---|---|
| `SPLIT` | Keyword |
| `<string>` | The source string to be split |
| `AT` | Keyword |
| `<separator>` | The delimiter character or string |
| `INTO` | Keyword |
| `<f1> <f2> <f3>...` | Target variables that receive each split part |

### Example

```abap
DATA: lv_str TYPE STRING VALUE 'Hi.Hello.Welcome.Namaste',
      lv_p1  TYPE STRING,
      lv_p2  TYPE STRING,
      lv_p3  TYPE STRING,
      lv_p4  TYPE STRING.

SPLIT lv_str AT '.' INTO lv_p1 lv_p2 lv_p3 lv_p4.

WRITE: / lv_p1,   " Output: Hi
       / lv_p2,   " Output: Hello
       / lv_p3,   " Output: Welcome
       / lv_p4.   " Output: Namaste
```

> **Tip:** You can also split into an internal table if the number of parts is unknown at design time:
> ```abap
> SPLIT lv_str AT '.' INTO TABLE lt_parts.
> ```

---

## 5. CONDENSE

**Purpose:** Clean up unwanted spaces within a string.

- Removes **leading** (before the first character) and **trailing** (after the last character) spaces.
- Compresses any **sequence of internal spaces** into a single space.

### Syntax

```abap
CONDENSE <c>.
```

| Part | Role |
|---|---|
| `CONDENSE` | Keyword |
| `<c>` | The string to be condensed |

### Example

```abap
DATA lv_text TYPE STRING VALUE '   Hello    World   '.

CONDENSE lv_text.
WRITE lv_text.  " Output: 'Hello World'
```

---

### 5.1 CONDENSE NO-GAPS

**Purpose:** Remove **all** spaces from the string entirely — including internal spaces.

### Syntax

```abap
CONDENSE <c> NO-GAPS.
```

### Example

```abap
DATA lv_text TYPE STRING VALUE '   Hello    World   '.

CONDENSE lv_text NO-GAPS.
WRITE lv_text.  " Output: 'HelloWorld'
```

### CONDENSE vs CONDENSE NO-GAPS

| Variant | Leading/Trailing Spaces | Internal Spaces |
|---|---|---|
| `CONDENSE` | Removed | Compressed to single space |
| `CONDENSE NO-GAPS` | Removed | All removed entirely |

---

## 6. STRLEN

**Purpose:** Return the **number of characters** in a string (its length).

- Returns the count of characters excluding trailing spaces for fixed-length types (`C`).
- For `STRING` type, returns the actual content length.

### Syntax

```abap
<len> = STRLEN( <string> ).
```

| Part | Role |
|---|---|
| `<len>` | Target variable (type `I`) that stores the returned length |
| `STRLEN` | Predefined built-in function |
| `<string>` | The string whose length is to be calculated |

> **Syntax Note:** There must be a **space** between `STRLEN` and the opening parenthesis `(`, and between the string and the closing parenthesis `)`.

### Example

```abap
DATA: lv_text TYPE STRING VALUE 'SAP ABAP',
      lv_len  TYPE I.

lv_len = STRLEN( lv_text ).
WRITE: / 'Length:', lv_len.  " Output: Length: 8
```

---

## 7. FIND

**Purpose:** Search for a specific pattern (substring) within a string.

- Sets `SY-SUBRC = 0` if the pattern is found, non-zero if not found.
- The search is **case-sensitive by default**.

### Syntax

```abap
FIND <pattern> IN <str>.
```

| Part | Role |
|---|---|
| `FIND` | Keyword |
| `<pattern>` | The sequence of characters to search for |
| `IN` | Keyword |
| `<str>` | The string being searched |

### Syntax – Case-Insensitive Search

```abap
FIND <pattern> IN <str> IGNORING CASE.
```

### Examples

```abap
DATA lv_text TYPE STRING VALUE 'Hello World'.

" Case-sensitive find
FIND 'World' IN lv_text.
IF SY-SUBRC = 0.
  WRITE 'Found!'.   " Output: Found!
ENDIF.

" This will NOT find because case differs
FIND 'world' IN lv_text.
IF SY-SUBRC <> 0.
  WRITE 'Not Found (case-sensitive)'.
ENDIF.

" Case-insensitive find
FIND 'world' IN lv_text IGNORING CASE.
IF SY-SUBRC = 0.
  WRITE 'Found (case-insensitive)!'.  " Output: Found (case-insensitive)!
ENDIF.
```

> **Case Sensitivity Rule in ABAP:**
> - **Keywords and variable names** → case-insensitive (ABAP editor treats `write` and `WRITE` the same)
> - **Values / string content** → always **case-sensitive** (`'Hello'` ≠ `'hello'`)

---

## 8. TRANSLATE

**Purpose:** Convert a string to uppercase or lowercase, or replace characters based on a pattern.

---

### 8.1 TRANSLATE to UPPER/LOWER CASE

### Syntax

```abap
TRANSLATE <string> TO UPPER CASE.
TRANSLATE <string> TO LOWER CASE.
```

| Part | Role |
|---|---|
| `TRANSLATE` | Keyword |
| `<string>` | The string to be converted |
| `TO` | Keyword |
| `UPPER CASE` / `LOWER CASE` | Target case keyword |

### Example

```abap
DATA lv_text TYPE STRING VALUE 'Hello World'.

TRANSLATE lv_text TO UPPER CASE.
WRITE lv_text.   " Output: HELLO WORLD

TRANSLATE lv_text TO LOWER CASE.
WRITE lv_text.   " Output: hello world
```

---

### 8.2 TRANSLATE USING Pattern

**Purpose:** Replace specific characters in a string based on **letter pairs** defined in a pattern.

- The pattern consists of character pairs: the **first character** of each pair is replaced by the **second character**.
- Pairs are read left to right: position 1→2, 3→4, 5→6, etc.

### Syntax

```abap
TRANSLATE <string> USING <pattern>.
```

### Example

```abap
DATA: lv_text    TYPE STRING VALUE 'ABAP',
      lv_pattern TYPE STRING VALUE 'AaBy'.  " A→a, B→y

TRANSLATE lv_text USING lv_pattern.
WRITE lv_text.   " Output: ayay
                 " A replaced by a, B replaced by y
```

> **Pattern Logic:** `'AaBb'` means replace `A` with `a` and `B` with `b`. Each pair is exactly 2 characters.

---

## 9. SHIFT

**Purpose:** Shift the content of a string by a specified number of places in a given direction.

- Default direction is **LEFT** if no mode is specified.
- Characters shifted off one end are either lost (LEFT/RIGHT) or moved to the other end (CIRCULAR).

### Syntax

```abap
SHIFT <string> BY <n> PLACES <mode>.
```

| Part | Role |
|---|---|
| `SHIFT` | Keyword |
| `<string>` | The string to be shifted |
| `BY` | Keyword |
| `<n>` | Number of places to shift |
| `PLACES` | Keyword |
| `<mode>` | Direction: `LEFT` (default), `RIGHT`, or `CIRCULAR` |

### Modes Explained

| Mode | Behavior |
|---|---|
| `LEFT` | Shifts content to the left; characters falling off the left are lost, right is padded with spaces |
| `RIGHT` | Shifts content to the right; characters falling off the right are lost, left is padded with spaces |
| `CIRCULAR` | Characters shifted off one end wrap around to the other end — no data is lost |

### Examples

```abap
DATA lv_text TYPE C LENGTH 10 VALUE 'ABCDEFGHIJ'.

" Shift LEFT by 2
SHIFT lv_text BY 2 PLACES LEFT.
WRITE lv_text.  " Output: CDEFGHIJ  (AB is lost)

" Shift RIGHT by 2
lv_text = 'ABCDEFGHIJ'.
SHIFT lv_text BY 2 PLACES RIGHT.
WRITE lv_text.  " Output:   ABCDEFGH (IJ is lost, left padded with spaces)

" Shift CIRCULAR by 3
lv_text = 'ABCDEFGHIJ'.
SHIFT lv_text BY 3 PLACES CIRCULAR.
WRITE lv_text.  " Output: DEFGHIJABC (ABC moves to the end)
```

---

## 10. Substring Processing

**Purpose:** Extract or reference a **specific portion** of a string based on a starting position and length.

- A **substring** is a smaller set of characters taken from within a larger string.
- Positions in ABAP strings are **zero-indexed** (first character is at position `0`).

### Syntax

```abap
<target_variable> = <source_variable>+<starting_position>(<length>).
```

| Part | Role |
|---|---|
| `<target_variable>` | Variable that stores the extracted substring |
| `<source_variable>` | The source string |
| `+<starting_position>` | Offset from the beginning (0 = first character) |
| `(<length>)` | Number of characters to extract |

### Examples

```abap
DATA: lv_source TYPE STRING VALUE 'SAP ABAP Programming',
      lv_sub    TYPE STRING.

" Extract 'ABAP' — starts at position 4, length 4
lv_sub = lv_source+4(4).
WRITE lv_sub.   " Output: ABAP

" Extract 'SAP' — starts at position 0, length 3
lv_sub = lv_source+0(3).
WRITE lv_sub.   " Output: SAP

" Extract 'Programming' — starts at position 9, length 11
lv_sub = lv_source+9(11).
WRITE lv_sub.   " Output: Programming
```

> **Use Case:** Substring processing is commonly used to extract fixed-format fields from a string — for example, parsing a date stored as `'20260331'` to extract year (`+0(4)`), month (`+4(2)`), and day (`+6(2)`).

---

## 11. Quick Reference Table

| Operation | Syntax | Purpose |
|---|---|---|
| `CONCATENATE` | `CONCATENATE c1 c2 INTO c SEPARATED BY s.` | Join strings |
| `SPLIT` | `SPLIT str AT sep INTO f1 f2 ...` | Divide string by separator |
| `CONDENSE` | `CONDENSE c.` | Remove leading/trailing spaces, compress internals |
| `CONDENSE NO-GAPS` | `CONDENSE c NO-GAPS.` | Remove all spaces entirely |
| `STRLEN` | `len = STRLEN( str ).` | Get string length |
| `FIND` | `FIND pattern IN str.` | Search for a pattern; check `SY-SUBRC` |
| `FIND IGNORING CASE` | `FIND pattern IN str IGNORING CASE.` | Case-insensitive search |
| `TRANSLATE UPPER` | `TRANSLATE str TO UPPER CASE.` | Convert to uppercase |
| `TRANSLATE LOWER` | `TRANSLATE str TO LOWER CASE.` | Convert to lowercase |
| `TRANSLATE USING` | `TRANSLATE str USING pattern.` | Replace characters via pair pattern |
| `SHIFT LEFT` | `SHIFT str BY n PLACES LEFT.` | Shift left, lose left characters |
| `SHIFT RIGHT` | `SHIFT str BY n PLACES RIGHT.` | Shift right, lose right characters |
| `SHIFT CIRCULAR` | `SHIFT str BY n PLACES CIRCULAR.` | Rotate — no data loss |
| Substring | `target = source+pos(len).` | Extract part of a string |

