# Fail Fast Pattern

## What it is

Validate inputs at the START of a function. Raise clear errors immediately
instead of letting bad data flow through to cause cryptic failures later.

## Why it matters

```
WITHOUT fail-fast:
  Function A receives bad data
  Passes it to Function B
  B passes to C
  C crashes with cryptic error
  → 30 mins to trace back to the source

WITH fail-fast:
  Function A receives bad data
  IMMEDIATELY raises clear error: "URL must start with http://"
  → Fixed in 30 seconds
```

## Code Example — Real-World Scraper

```python
def fetch_website(url: str) -> str:
    # Fail fast — validate before doing work
    if not url or not url.startswith(("http://", "https://")):
        raise ValueError(
            f"Invalid URL: '{url}'. Must start with http:// or https://"
        )
    
    # Now do the actual work, knowing url is valid
    response = requests.get(url)
    return response.text
```

## Code Example — Voting Eligibility Function

A complete fail-fast implementation showing all 3 layers:

```python
def can_vote(age: int) -> bool:
    """
    Check if a person is eligible to vote in the US (18+).
    
    Raises:
        TypeError: If age is not an integer.
        ValueError: If age is negative or unreasonably high.
    """
    # Layer 1 — Type validation
    if not isinstance(age, int):
        raise TypeError(
            f"age must be int, got {type(age).__name__}: {age!r}"
        )
    
    # Layer 2 — Range validation
    if age < 0:
        raise ValueError(f"age cannot be negative: {age}")
    
    if age > 150:
        raise ValueError(f"age unreasonably high: {age}")
    
    # Layer 3 — Now we KNOW age is valid, do the actual logic
    return age >= 18
```

What each defense catches:

```
can_vote("eighteen")  →  TypeError: age must be int, got str
can_vote(-5)          →  ValueError: age cannot be negative
can_vote(500)         →  ValueError: age unreasonably high
can_vote(17)          →  False
can_vote(18)          →  True
```

## When to apply

- ✅ Function parameters (URLs, IDs, file paths, ages, dates)
- ✅ API responses (check status code immediately)
- ✅ Configuration loading (missing keys, bad values)
- ✅ User input from forms
- ✅ When silent failure would cause real damage (money, security, data corruption)

## The Mantra

> "Make errors loud and early, not silent and late."

## Real-World Connection

Bad error handling is the #1 reason production bugs take so long to debug.
Senior engineers write defensive validation in EVERY public function.

## The Three-Layer Pattern (memorize this!)

Every input-taking function should have:

```
Layer 1 — TYPE check       →  Right kind of data?
Layer 2 — RANGE/format     →  Reasonable value?
Layer 3 — Actual logic     →  Now do the work
```

If you build this habit, your code becomes bulletproof.

## ⚠️ Important — Fail-Fast vs Fail-Safe

Fail-fast is NOT the only philosophy. Its opposite is **Fail-Safe** —
where you keep running with safe defaults instead of crashing.

```
Fail-Fast  →  Crash loudly (best for: payments, data, security)
Fail-Safe  →  Continue gracefully (best for: video, dashboards, UX)
```

Senior engineers use BOTH strategically. Read [Fail Safe Pattern](fail-safe-pattern.md)
to understand when to use each.

## Related

- [Fail Safe Pattern](fail-safe-pattern.md) — the opposite philosophy
- [Defensive Programming](defensive-programming.md)
- [Type Hints](type-hints.md)
- [Error Handling Pattern](../patterns/error-handling.md)