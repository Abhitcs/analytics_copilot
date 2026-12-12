# Python Idioms — The Patterns You'll See Everywhere

> A reference for "weird-looking" Python syntax you encounter constantly.
> Concepts you don't memorize but recognize.

---

## 🎯 The Mindset

Python has many compact ways to write things. They look confusing at first,
but they appear EVERYWHERE in real code. The goal isn't to memorize syntax —
it's to **recognize patterns**.

> "I don't memorize syntax. I recognize patterns and Google specifics."

---

## 1. List Comprehensions — The #1 Pattern

Build a list in ONE line instead of a loop.

### Template
```python
[expression for variable in collection]
[expression for variable in collection if condition]
```

### Examples

```python
# Boring way
doubled = []
for num in [1, 2, 3]:
    doubled.append(num * 2)

# Pythonic way
doubled = [num * 2 for num in [1, 2, 3]]
# Result: [2, 4, 6]
```

### Real-World Examples

```python
# Uppercase all names
names = ["alice", "bob"]
upper = [name.upper() for name in names]
# ["ALICE", "BOB"]

# Filter even numbers
evens = [x for x in [1, 2, 3, 4, 5] if x % 2 == 0]
# [2, 4]

# Extract data from objects
prices = [book.price for book in books]

# Clean strings — common pattern
clean = [line.strip() for line in raw_text.splitlines() if line.strip()]
```

### How to Read It

```python
[line.strip() for line in lines if line]
   ↓             ↓        ↓        ↓
"do this"   "each line"  "from"  "filter"
```

In English: "Strip each line from lines, if line is not empty"

---

## 2. isinstance() — Type Checking

Check if a variable is a specific type.

```python
isinstance(x, str)        # is x a string?
isinstance(x, int)        # is x an integer?
isinstance(x, list)       # is x a list?
isinstance(x, dict)       # is x a dictionary?
isinstance(x, (int, float))  # is x int OR float?
```

### Fail-Fast Pattern Usage

```python
def process(data):
    if not isinstance(data, str):
        raise TypeError(f"Expected str, got {type(data).__name__}")
    # ...continue with confidence
```

### Why not `type(x) == str`?

```python
type(x) == str         # works but limited
isinstance(x, str)     # better — handles class inheritance
```

**Rule:** Use `isinstance()` for type checks. Always.

---

## 3. .strip() — Cleaning Strings

Removes whitespace from BOTH ends of a string.

```python
"  hello  ".strip()       # "hello"
"\n\t hi \n".strip()      # "hi"
"hello".strip()           # "hello" (nothing to remove)
"   ".strip()             # "" (only whitespace becomes empty!)
```

### Why It Matters for Validation

```python
if not html.strip():
    raise ValueError("Empty!")
```

This catches sneaky whitespace-only inputs:
```python
process("   ")      # would silently pass without .strip()!
```

### Related Variants

```python
"  hello  ".lstrip()      # "hello  " (only left)
"  hello  ".rstrip()      # "  hello" (only right)
"###hello###".strip("#")  # "hello" (strip specific chars)
```

---

## 4. F-Strings — String Formatting

The modern way to embed values in strings.

```python
name = "Alice"
age = 30

# Old way (ugly)
msg = "Hello " + name + ", you are " + str(age)

# Old-old way
msg = "Hello %s, you are %d" % (name, age)

# F-string (modern, beautiful)
msg = f"Hello {name}, you are {age}"
```

### Power Features

```python
# Math inside braces
f"Total: {price * 1.08}"

# Format specifiers
f"Price: ${price:.2f}"        # 2 decimal places
f"Count: {count:>10}"          # right-aligned, width 10
f"Hex: {num:08x}"              # padded hex

# Calling methods
f"Name: {name.upper()}"

# Debugging (Python 3.8+)
f"{value=}"                    # prints: value=42
```

---

## 5. String Slicing — Getting Parts

Get substrings using `[start:end:step]`.

```python
text = "Hello World"

text[0]           # "H"     — first character
text[-1]          # "d"     — last character
text[0:5]         # "Hello" — chars 0 to 4
text[:5]          # "Hello" — same, start defaults to 0
text[6:]          # "World" — from 6 to end
text[-5:]         # "World" — last 5 chars
text[::2]         # "HloWrd" — every 2nd char
text[::-1]        # "dlroW olleH" — REVERSED
```

### Real-World Examples

```python
# Mask sensitive data
api_key = "sk-proj-abc123def456"
masked = f"{api_key[:8]}...{api_key[-4:]}"
# "sk-proj-...f456"

# Get file extension
filename = "document.pdf"
ext = filename[-4:]    # ".pdf"

# Preview text
print(html[:500])      # first 500 chars
```

---

## 6. Context Managers — `with ... as ...:`

Used for files, connections, resources that need cleanup.

```python
# Without context manager (BAD)
file = open("data.txt")
content = file.read()
file.close()    # easy to forget!

# With context manager (GOOD)
with open("data.txt") as file:
    content = file.read()
# file automatically closed here, even if error happens
```

### Why It Matters

The `with` block GUARANTEES cleanup, even when errors occur. This is
critical for files, network connections, database transactions.

### Common Uses

```python
# Files
with open("file.txt") as f:
    data = f.read()

# Multiple files
with open("in.txt") as src, open("out.txt", "w") as dst:
    dst.write(src.read())

# Database transactions
with database.transaction():
    db.update(...)
    db.commit()  # auto-rollback on error
```

---

## 7. Truthiness — What's "Truthy" vs "Falsy"

Python lets you use values as booleans in `if` statements.

### Falsy Values (treated as False)

```python
False
None
0
0.0
""           # empty string
[]           # empty list
{}           # empty dict
set()        # empty set
```

### Everything Else is Truthy

```python
True
"hello"      # any non-empty string
[0]          # any non-empty list (even with falsy items!)
"0"          # string "0" is truthy!
```

### Practical Use

```python
# Pythonic
if not text:
    handle_empty_case()

# Same as
if text == "" or text is None:
    handle_empty_case()
```

⚠️ **Common bug:** `if not text:` catches BOTH `None` AND empty string.
Sometimes that's what you want, sometimes it's not. Be intentional.

---

## 8. Unpacking — Getting Multiple Values at Once

### Basic Unpacking

```python
point = (3, 5)
x, y = point        # x=3, y=5

person = ["Alice", 30, "Engineer"]
name, age, role = person
```

### With Functions

```python
def get_user():
    return "Alice", 30

name, age = get_user()
```

### Star Unpacking

```python
numbers = [1, 2, 3, 4, 5]
first, *rest = numbers
# first = 1
# rest = [2, 3, 4, 5]

*head, last = numbers
# head = [1, 2, 3, 4]
# last = 5
```

---

## 9. Dictionary Patterns

### Getting Values Safely

```python
config = {"theme": "dark", "lang": "en"}

# Crashes if missing
value = config["missing"]    # KeyError!

# Safe — returns None
value = config.get("missing")     # None

# Safe with default
value = config.get("missing", "default")  # "default"
```

### Looping Over Dicts

```python
prefs = {"theme": "dark", "lang": "en"}

# Keys
for key in prefs:
    print(key)

# Values
for value in prefs.values():
    print(value)

# Both
for key, value in prefs.items():
    print(f"{key}: {value}")
```

---

## 10. The Walrus Operator `:=` (Python 3.8+)

Assign AND use a value in one line.

```python
# Without walrus
data = get_data()
if data:
    process(data)

# With walrus
if data := get_data():
    process(data)
```

Less common but you'll see it in modern code.

---

## 🎓 Strategy for Handling Unfamiliar Syntax

When you see code that confuses you:

```
1. Look at the SHAPE (loop? list comp? function call?)
2. Read it OUT LOUD in plain English
3. If still stuck → ask AI to decode it
4. Add to this file if it's new to you
5. Move on — concepts > syntax
```

### Don't Panic Phrases

```
"What does this do?"       →  Decode it line by line
"Is this idiomatic?"       →  Usually yes if seen often
"How do I write this?"     →  Google it, no shame
"Can I write it simpler?"  →  Often yes, but consistency matters
```

---

## 🚀 The Senior Mindset

```
Junior:   "I need to memorize all the syntax"
Senior:   "I recognize patterns. I Google details. 
           I focus on WHY things are written that way."
```

You don't need to memorize Python idioms. You need to **recognize them
and know how to look them up.**

---

## Related

- [Type Hints](type-hints.md) — `isinstance` pairs with type hints
- [Fail Fast Pattern](fail-fast-pattern.md) — uses `isinstance` and `.strip()`
- [Defensive Programming](defensive-programming.md) — truthiness checks