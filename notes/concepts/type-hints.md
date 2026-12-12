# Type Hints

## What it is

Annotations in Python that describe what types a function expects and returns.

```python
def fetch_website(url: str, timeout: int = 10) -> str:
    ...
```

Reads as: "url is a string, timeout is an integer (default 10), returns a string."

## Why it matters

Python doesn't enforce type hints at runtime — but they're powerful because:

- **Cursor/IDE** uses them for smart autocomplete
- **You (future)** instantly understand the function
- **Linters** (mypy, pyright) catch bugs before runtime
- **Teammates** know what to pass without reading the function body

## When to use

- ✅ Every function in production code
- ✅ Module-level constants for clarity
- ⚠️ Less critical in throwaway notebooks/scripts

## Common Type Hints

```python
def example(
    name: str,                    # text
    age: int,                     # whole number
    height: float,                # decimal
    is_active: bool,              # True/False
    tags: list[str],              # list of strings
    config: dict[str, int],       # dict mapping str -> int
    callback: callable,           # a function
) -> None:                        # returns nothing
    ...
```

## Real-World Connection

> Modern Python codebases at FAANG companies use type hints religiously.
> Tools like `mypy` are part of CI/CD pipelines, blocking merges if types are wrong.

## Related Concepts

- [Single Responsibility Principle](single-responsibility.md)
- [Defensive Programming](defensive-programming.md)