# Modular Code

## What it is

Splitting code into separate, focused files (modules) instead of
one huge file or notebook.

## Why it matters

```
ONE BIG FILE (or notebook)
  ❌ Hard to find things
  ❌ Hard to test one piece
  ❌ Hard to reuse
  ❌ Multiple devs can't work in parallel
  ❌ Bugs hide easily

MANY FOCUSED MODULES  
  ✅ Each file's purpose is obvious
  ✅ Test individual pieces
  ✅ Import where needed
  ✅ Multiple devs work without conflict
  ✅ Bugs are localized
```

## Real Example — Our Project

### Before (everything in notebook)

```
scrape_and_summarize.ipynb (300 lines, 20 cells)
  - imports
  - load API key
  - fetch website
  - parse HTML
  - call OpenAI
  - print results
```

### After (modular)

```
src/
    config.py        ← API key (10 lines)
    scraper.py       ← fetching (40 lines)
    parser.py        ← parsing (30 lines)
    summarizer.py    ← OpenAI (40 lines)

scrape_and_summarize.ipynb (clean, just imports + experiments)
```

## The __init__.py Magic

A folder becomes a Python package when it has `__init__.py` inside.

```python
# Without __init__.py — fails!
from src.scraper import fetch_website   # ImportError

# With __init__.py — works!  
from src.scraper import fetch_website   # ✓
```

The file can be empty. Its existence is the signal.

## When to start splitting

Rule of thumb:

- **Less than 50 lines** → keep in one file
- **100+ lines** → start thinking about modules
- **300+ lines** → definitely split it

## Real-World Connection

Every professional Python project uses modules:

- Django apps split into models/views/urls
- FastAPI projects split routes/services/schemas
- ML projects split data/models/training

## Related

- [Single Responsibility Principle](single-responsibility.md)
- [Module Structure Pattern](../patterns/module-structure.md)