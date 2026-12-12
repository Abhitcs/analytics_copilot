# Module Structure Pattern

## The Standard Layout

Every well-written Python module follows this order:

```python
"""
Module-level docstring.
Describes what this file does in 1-3 lines.
"""

# 1. Standard library imports
import os
import sys

# 2. Third-party imports
import requests
from bs4 import BeautifulSoup

# 3. Local imports (your own code)
from src.config import OPENAI_API_KEY

# 4. Module-level constants (UPPERCASE)
DEFAULT_TIMEOUT = 10
DEFAULT_HEADERS = {}

# 5. Helper functions (private, prefix with _)
def _format_url(url: str) -> str:
    pass

# 6. Public functions (the API of your module)
def fetch_website(url: str) -> str:
    """Public function - users call this."""
    pass

# 7. (If using classes) Class definitions
class WebScraper:
    pass

# 8. (Optional) Main guard for direct execution
if __name__ == "__main__":
    # Test code here, runs only if file executed directly
    print(fetch_website("https://example.com"))
```

## Why this order?

- Imports first → easy to scan dependencies
- Constants next → see configuration upfront
- Helpers before publics → foundation before public API
- Main guard last → optional self-test code

## The "Public API" mindset

Functions starting with `_` are PRIVATE (don't import from outside).
Functions without `_` are PUBLIC (your module's contract with users).

```python
def fetch_website(url):    # public — others can import this
    return _do_actual_fetch(url)

def _do_actual_fetch(url): # private — internal use only
    pass
```

## Real-World Connection

This structure is standard at FAANG. Code reviews will reject PRs
that don't follow this layout in many large codebases.