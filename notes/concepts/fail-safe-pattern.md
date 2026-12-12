# Fail Safe Pattern

## What it is

When something goes wrong, **keep the system running** with a safe default
or degraded experience instead of crashing.

The opposite philosophy of fail-fast — but equally important to know.

## The Two Philosophies Side-by-Side

```
FAIL-FAST                       FAIL-SAFE
─────────                       ─────────
Crash immediately               Continue running
Force the bug to be fixed       Hide the bug, keep working
"Stop! Something is wrong!"     "Something is wrong, but we'll cope"

Best for:                       Best for:
  - Payment processing            - Video streaming
  - Data pipelines                - Dashboards
  - APIs                          - Games
  - Build systems                 - Recommendation engines
```

## Real-World Examples

### Example 1 — YouTube Video Quality

```
HD video stream fails
   ↓
FAIL-FAST  →  Black screen, error message ❌ (bad UX)
FAIL-SAFE  →  Drop to 480p, keep playing ✓ (good UX)
```

YouTube uses fail-safe here. User keeps watching, even if quality drops.

### Example 2 — Recommendation System

```
Personalization service is down
   ↓
FAIL-FAST  →  "Recommendations unavailable" ❌
FAIL-SAFE  →  Show generic popular items ✓
```

Netflix shows you popular content if their personalization breaks.
You don't even know something failed.

### Example 3 — Payment Flow (different choice!)

```
Credit card validation fails
   ↓
FAIL-FAST  →  Stop, show clear error ✓
FAIL-SAFE  →  Process anyway with defaults ❌ (DANGEROUS!)
```

Here fail-fast is correct. You should NEVER charge cards silently.

## Code Example

### Fail-Fast Approach (Crash on Error)

```python
def get_user_preferences(user_id: str) -> dict:
    response = requests.get(f"https://api.example.com/users/{user_id}")
    response.raise_for_status()  # Crash if anything fails
    return response.json()
```

### Fail-Safe Approach (Default to Sensible Values)

```python
def get_user_preferences(user_id: str) -> dict:
    DEFAULT_PREFS = {
        "theme": "light",
        "language": "en",
        "notifications": True
    }
    
    try:
        response = requests.get(
            f"https://api.example.com/users/{user_id}",
            timeout=5
        )
        response.raise_for_status()
        return response.json()
    
    except (requests.RequestException, ValueError):
        # API is down? Use defaults — user can still use the app
        log.warning(f"Could not load prefs for {user_id}, using defaults")
        return DEFAULT_PREFS
```

The second version is fail-safe. **The user never sees the error.**

## When to Use Each

```
USE FAIL-FAST when:
  ✓ Bad data corrupts everything downstream
  ✓ Silent failures cause real damage (money, security)
  ✓ You're in development (catch bugs!)
  ✓ The operation MUST succeed or not happen at all

USE FAIL-SAFE when:
  ✓ Continuing is safer than stopping
  ✓ Users prefer degraded experience over no experience
  ✓ One feature failing shouldn't take down the whole app
  ✓ You can serve "good enough" content
```

## 🧠 Practice Exercise — 5 Real Scenarios

Test your judgment! For each scenario, decide: fail-fast or fail-safe?

### Scenario 1 — Spotify playlist won't load

**Answer: Fail-Safe**

User wants music. Show alternatives (recently played, recommendations).
Don't crash the whole app over one playlist.

### Scenario 2 — Bank app: balance check fails during $1000 withdrawal

**Answer: Fail-Fast (CRITICAL!)**

Money MUST be tracked correctly. Silent failure = bank loses money,
account goes negative, regulatory issues. Always crash here.

### Scenario 3 — Weather widget can't fetch today's forecast

**Answer: Fail-Safe**

Weather is informational. Show cached data, last update timestamp,
or generic message. Keep the rest of the dashboard working.

### Scenario 4 — AI summarizer: OpenAI API is down ⚠️ NUANCED

**Answer: Both can be defended!**

```
Fail-Fast view:
  "We promised AI-powered summary. Without AI, we have nothing
   to offer. Tell the user clearly and let them try later."

Fail-Safe view:
  "Provide a basic algorithmic summary (first 3 sentences) with
   a note saying AI is temporarily unavailable."
```

**Key insight:** Depends on what value was promised to the user!
The senior engineer makes this choice DELIBERATELY, not by accident.

### Scenario 5 — GitHub: commit message validation fails

**Answer: Fail-Fast**

Repo integrity matters. Bad commit messages pollute history forever.
Better to reject and force the dev to fix it now.

## The Decision Framework You Just Built

```
Will silent failure CAUSE HARM?
  ↓ YES → Fail-fast
  
Can we provide DEGRADED VALUE?
  ↓ YES → Fail-safe
  
Is this our CORE PROMISE?
  ↓ YES → Fail-fast
```

## The Most Important Lesson

> Senior engineers don't pick ONE philosophy.
> They use BOTH — strategically — based on what's failing.

The wisdom is in knowing **which to apply where**.

## Real System Example — A Single App Uses Both

Imagine a food delivery app like DoorDash:

```
User searches for restaurants
   ↓
Restaurant API fails
   ↓
FAIL-SAFE → Show popular restaurants instead ✓


User adds items to cart
   ↓
Inventory API fails
   ↓
FAIL-SAFE → Allow add, verify at checkout ✓


User places final order
   ↓
Payment API fails
   ↓
FAIL-FAST → Stop! Don't fake the order! ✓
```

**Same app. Three different decisions. Each one correct for its context.**

## Common Fail-Safe Techniques

### 1. Default Values

```python
config = load_config() or DEFAULT_CONFIG
```

### 2. Fallback Services

```python
try:
    return primary_database.get(key)
except DatabaseError:
    return cache.get(key)  # Slower but works
```

### 3. Graceful Degradation

```python
try:
    return get_personalized_results(user)
except Exception:
    return get_popular_results()  # Generic but reliable
```

### 4. Circuit Breakers

If a service keeps failing, stop calling it temporarily — return defaults
until it recovers. Protects you from cascading failures.

## The Anti-Pattern to Avoid

❌ **Don't fail-safe everywhere blindly!**

```python
# DANGEROUS — hides real bugs
try:
    process_payment(amount)
except:
    pass  # "Oh well, payment failed but we'll keep going"
```

This is fail-safe gone wrong. Bugs hide, users lose money, you have no idea.

**Fail-safe should be a deliberate choice, not a lazy escape hatch.**

## The Mental Framework

Before applying fail-safe, ask:

```
1. What goes wrong if I continue with bad/default data?
2. Is "degraded but working" better than "crashed but loud"?
3. Will I know about the failure (logging, metrics)?
4. Can the user/admin recover later?
```

If all answers are "we're fine" → fail-safe is correct.
If any answer is "users get hurt" → use fail-fast.

## Real-World Connection

Resilience engineering is a HUGE topic at FAANG companies:

- **Netflix's "Chaos Monkey"** — randomly kills services to test fail-safe
- **AWS regions** — automatic fallback when one region fails
- **Google Search** — degrades gracefully when components fail
- **Stripe** — fails-fast on payments, fails-safe on analytics

Understanding when to crash vs continue is a **senior-level skill**.

## Quick Decision Tree

```
Something failed in your code. Should you fail-fast or fail-safe?

Is silent failure DANGEROUS?
  YES → fail-fast (crash with clear error)
  NO ↓

Can you provide a sensible default?
  YES → fail-safe (use default, log warning)
  NO ↓

Is there a fallback service/data source?
  YES → fail-safe (try the fallback)
  NO  → fail-fast (better to crash than corrupt)
```

## The Mantra

> "Fail loudly when silence is dangerous.
> Fail quietly when continuity matters more."

## Related

- [Fail Fast Pattern](fail-fast-pattern.md) — the opposite philosophy
- [Defensive Programming](defensive-programming.md) — both pair with this
- [Error Handling Pattern](../patterns/error-handling.md) — implementation details