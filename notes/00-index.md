# 📚 My LLM Engineering Knowledge Base

> A personal reference of everything I've learned while building
> AI-powered applications. Concepts > Syntax. Always.

---

## 🎯 How To Use These Notes

- **Concepts** → timeless engineering ideas (read these often)
- **Patterns** → reusable code recipes (copy when needed)
- **Sessions** → daily learning logs (review your journey)

> 💡 Don't memorize syntax. Internalize concepts. Google the rest.

> 🎯 Working agreement: When I hit a problem already covered in these notes,
> Claude refers me to the relevant note instead of explaining again. This
> builds the habit of using my own knowledge base.

---

## 🧠 Core Concepts

### Engineering Fundamentals
- [Type Hints](concepts/type-hints.md) — make Python safer and self-documenting
- [Fail Fast Pattern](concepts/fail-fast-pattern.md) — crash early with clear messages
- [Fail Safe Pattern](concepts/fail-safe-pattern.md) — keep running with safe defaults
- [Defensive Programming](concepts/defensive-programming.md) — assume the worst, prepare for it
- [Single Responsibility Principle](concepts/single-responsibility.md) — one job per function/file
- [System Architecture & Design Thinking](concepts/system-architecture.md) — draw first, mechanism vs policy, lazy-init + caching

- [Three Kinds of Noise](concepts/noise-types-in-pipelines.md) — mechanical/semantic/downstream, and where each gets fixed

### Python-Specific
- [Python Idioms](concepts/python-idioms.md) — list comprehensions, isinstance, f-strings
- [Data Structures in Practice](concepts/data-structures-in-practice.md) — list vs dict vs set vs tuple
- [Modular Code](concepts/modular-code.md) — splitting code + __init__.py + packages
- [Environment Variables](concepts/environment-variables.md) — config outside code

### Web & Tools
- [Web Technology Fundamentals](concepts/web-technology-fundamentals.md) — HTTP, headers, status codes, bot detection
- [Git & GitHub Workflow](concepts/git-workflow.md) — version control, branches, daily commands
- [Jupyter Notebooks Survival Guide](concepts/jupyter-notebooks.md) — kernel, cells, shortcuts, debugging
- [Cloud Development Environments](concepts/cloud-dev-environments.md) — GitHub Codespaces: why, daily routine, secrets


### LLM Engineering
- [LLM Chains](concepts/llm-chains.md) — multi-step LLM workflows, JSON-as-glue, defensive parsing, context building
- [Generators & Streaming](concepts/generators-and-streaming.md) — yield, streaming output as it generates

---

## 🔧 Patterns

- [Error Handling](patterns/error-handling.md)
- [Module Structure](patterns/module-structure.md)

---

## 📖 Session Logs

### Analytics Copilot
| # | Date | What I built | Next step |
|---|------|--------------|-----------|
| 01 | 2026-12-12 | Stage 0 closed; Stage 1 decisions (GA4, DuckDB, repo layout); repo skeleton, gitignore, notes carried over; found PyPI downloads blocked on work laptop (IT policy), moving to GitHub Codespaces | Set up Codespace + secrets, then `uv add` dependencies, then rebuild `config.py` |
| 02 | 2026-12-13 | Codespace set up (secrets, uv, Python 3.12); dependencies added; config.py design decided (no Ollama, frozen dataclass, fail at first use, model choice lives in policy not config) | Concept: dataclasses → build `config.py` (key + base_url only) |

### v1_llm_engineering (archived)
Sessions 01–05 (setup, scraping, modular refactor, summarizer, v2 digest chain)
are in the `v1_llm_engineering` repo under `notes/sessions/`, tagged `v2-digest-chain`.

---

## 🎓 Interview-Ready Knowledge

These are concepts I should be able to discuss confidently:

### Engineering
- ✅ Python type hints
- ✅ Fail-fast vs fail-safe — when to use each
- ✅ Modular code organization
- ✅ Defensive programming mindset
- ✅ Single Responsibility Principle

### Python
- ✅ List comprehensions and idiomatic Python
- ✅ Data structure selection (list/dict/set/tuple) by use case
- ✅ Performance red flags (O(N²), repeated list lookups)
- ✅ "Convert list to set" trick for fast membership checks
- ✅ How __init__.py makes folders into packages
- ✅ Dunder files (__init__, __main__, __name__)

### Web Technology
- ✅ Client-server architecture
- ✅ HTTP methods and status codes (200, 403, 404, 500, 429)
- ✅ Why bot detection exists & how User-Agent works
- ✅ Static vs JavaScript-rendered websites
- ✅ DevTools Network tab inspection
- ✅ Ethical scraping principles

### Tooling
- ✅ Git vs GitHub
- ✅ Daily Git workflow (add, commit, push)
- ✅ .gitignore importance and patterns
- ✅ .gitignore gotcha (doesn't affect already-tracked files)
- ✅ Branch management
- ✅ Atomic commits principle
- ✅ git commit --amend (and when it's risky)
- ✅ Force-push safety rules (solo vs team)
- ✅ Why .env files are used + .gitignore protection
- ✅ Virtual environments and why they exist

### Jupyter Notebooks
- ✅ What a kernel is and why restarts fix most issues
- ✅ Markdown vs Code cells
- ✅ Essential keyboard shortcuts (Esc+M, Esc+B, Shift+Enter)
- ✅ Out-of-order execution gotcha
- ✅ Stale module imports + autoreload
- ✅ How to read notebook error tracebacks

### LLM Engineering
- ✅ Multi-step LLM chains (JSON between steps, Markdown for humans)
- ✅ Model-per-task routing (cheap filter, strong generate) via a policy layer
- ✅ Defensive parsing + validation of LLM output (format ≠ content)
- ✅ Three kinds of pipeline noise (mechanical/semantic/downstream)
- ✅ Streaming + generators (yield)
- ✅ JSON mode vs structured outputs (why schema-enforcement matters)

---

## 🚀 The Mindset

> "Junior engineers ship code that works.
> Senior engineers ship code that's safe, clear, and maintainable."

Every concept here pushes me toward the second category.