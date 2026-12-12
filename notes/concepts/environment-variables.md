# Environment Variables

## What it is

Settings that live OUTSIDE your code, in the operating system or environment.
Your code READS them but doesn't CONTAIN them.

## The Restaurant Analogy 🍽️

```
Recipe (code)        →  HOW to cook
Pantry (env vars)    →  WHAT ingredients available today
```

Same recipe + different pantry = different result.
Same code + different env vars = adaptable behavior.

## Why they exist

Solves the problem: "Same code, different settings per machine/user."

```
YOUR LAPTOP                    PRODUCTION SERVER
─────────────                  ─────────────────
OPENAI_API_KEY=sk-AAA          OPENAI_API_KEY=sk-BBB
DEBUG=true                     DEBUG=false
DATABASE=localhost             DATABASE=prod.db.aws.com

  ↓ same Python code reads from env  ↓
  
Your dev environment           Production environment
```

## How we use them in Python

```python
import os
from dotenv import load_dotenv

# Step 1: Load .env into the OS environment
load_dotenv()

# Step 2: Read values
api_key = os.getenv("OPENAI_API_KEY")
```

## The .env file

Plain text file in project root:

```
OPENAI_API_KEY=sk-proj-xxxxx
DATABASE_URL=postgres://localhost/mydb
DEBUG=true
```

**MUST be in .gitignore** — never share, never commit!

## getenv vs environ

```python
os.getenv("KEY")          # returns None if missing (safe)
os.environ["KEY"]         # crashes if missing (strict)
```

Use `getenv` for optional values, `environ` for required values.

## Real-World Connection

Environment variables are used in:

- **Docker containers** — config injected at startup
- **AWS/Azure/GCP** — service credentials
- **CI/CD pipelines** — build secrets
- **Kubernetes** — pod configuration

Understanding env vars = understanding 50% of production config.

## Related

- [Modular Code](modular-code.md)