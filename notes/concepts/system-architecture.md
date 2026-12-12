# System Architecture & Design Thinking

> How to think about structuring a system BEFORE writing code.
> The skill that separates "code that works" from "systems that last."

---

## 🎯 The Core Habit — Draw Before You Build

> For any non-trivial feature, sketch the architecture FIRST. Then verify
> unknowns. Then write code.

```
1. Architecture sketch    →  "what are the pieces and how do they connect?"
2. Verify unknowns         →  "do the APIs actually work how I assume?"
3. Then build              →  "now I write code with confidence"
```

### Why Architecture Comes BEFORE API Verification

This order surprises people. The reason:

```
Draw first  →  the diagram TELLS you what questions to ask the docs
Verify first →  you don't yet know what you're looking for
```

The diagram generates your research checklist. Juniors verify random things,
build, then redraw three times. Seniors draw, *then* know exactly what to look up.

### Why This Matters for Your Career

```
Architecture diagrams are HUGE in:
  ✓ System design interviews (FAANG core skill!)
  ✓ Design docs at work
  ✓ Explaining your system to teammates
  ✓ Catching design flaws BEFORE writing code
```

A diagram is just **decisions made visible**. Making the diagram forces you
to make the decisions.

---

## 🔑 Mechanism vs Policy — The Most Important Distinction

> Separate "what the system CAN do" from "what it SHOULD do right now."

### The Restaurant Analogy

```
MECHANISM = the kitchen equipment    "I CAN cook any dish"
POLICY    = the head chef's menu      "TODAY we serve the salmon"
```

The oven doesn't decide the menu. It cooks whatever it's told. The chef
decides. If you wired "decide the menu" into the oven, every menu change
would mean rewiring the oven. Insane.

### In Code

```
MECHANISM  →  "I CAN call OpenAI, Gemini, or Ollama"      (plumbing)
POLICY     →  "For THIS task, use Gemini because it's cheap"  (decision)
```

### The Rule

```
Plumbing stays DUMB.
The intelligence lives one layer up.
```

The moment plumbing starts making policy choices ("I'll pick the cheapest"),
you've buried business logic inside infrastructure. Cost rules tangled with
API calls = nightmare to change.

---

## 🔧 Key Terms (Explained Simply)

### Dumb Plumbing

A nickname for **mechanism**. Plumbing carries water wherever directed —
it doesn't *decide* where water should go.

```
DUMB plumbing:   chat("gemini", messages) → always calls Gemini, predictable
SMART plumbing:  chat(messages) → "I'll pick whoever I feel like" → chaos!
```

"Dumb" is a **compliment** — it means predictable and reusable. You want
boring, trustworthy plumbing. Intelligence lives elsewhere.

### Encapsulation

Sealing messy details inside, exposing a clean surface.

```
A car: you turn the key (clean interface).
       Combustion, fuel injection, timing (messy details) — HIDDEN.
       You don't need to understand the engine to drive.
```

Real example from the multi-LLM build — three providers, different backends
(two clouds + one local), all hidden behind one `chat()` that returns a
clean string. The caller never knows OpenAI is in a datacenter, Gemini is at
Google, and Ollama is running on localhost. The mess is *encapsulated* in
one place (`llm_client`).

### Orchestration

Coordinating multiple simple operations into a bigger one.

```
A single instrument plays one note.      →  chat() — one provider, one answer
A conductor coordinates the orchestra.   →  compare() — calls chat() three times
```

The conductor doesn't play violin — they direct the violinists. `compare()`
doesn't call an API directly; it coordinates three calls to `chat()`. That's
orchestration. Built ON TOP of the simple operation, never replacing it.

### Lazy Initialization (+ Caching)

Create things only when first needed, then remember them. (Full pattern in
the dedicated section below.)

```
EAGER:  Walk in → ALL ovens fire up (even if nobody ordered)
LAZY:   Someone orders pizza → THEN pizza oven fires up
        Second pizza → oven already hot, reuse it (cached)
```

Benefit: a user with only an OpenAI key never triggers the Claude/Ollama
"oven," so they never need those keys.

---

## 🔁 Lazy Initialization + Caching — The Real Pattern

> Build expensive things only when first needed, then remember them so you
> never rebuild.

Learned by building `llm_client._get_client()`. This is the actual code
pattern behind the term defined above.

### The Pattern — Build / Cache / Return + the Top Check

```python
_clients = {}   # module-level cache: provider name → client

def _get_client(provider):
    # 1. TOP CHECK — already built? return the cached one, skip everything
    if provider in _clients:
        return _clients[provider]

    # 2. ... figure out this provider's key + base_url ...

    # 3. BUILD  — the expensive step (only runs on a cache miss)
    client = OpenAI(api_key=api_key, base_url=base_url)

    # 4. CACHE  — remember it for next time
    _clients[provider] = client

    # 5. RETURN
    return client
```

The two halves that make it work:

```
TOP CHECK (step 1)  →  "is it already built? then reuse, don't rebuild"
BUILD + CACHE (3,4) →  "not built yet? build it once, remember it"
```

Neither half works alone. The cache line stores; the top check retrieves.
Together: **build once, reuse forever.**

### Tracing It (first call vs second call)

```
FIRST call _get_client("openai"):
  1. "openai" in _clients? → empty {} → NO
  2. figure out key/url
  3. BUILD the client        ← expensive step happens
  4. CACHE → {"openai": <client>}
  5. RETURN

SECOND call _get_client("openai"):
  1. "openai" in _clients? → YES → return it immediately
     → BUILD never runs again. Same client reused.
```

The insight only appears when you trace the SAME call twice: first is cold
(build), second is warm (reuse). The difference is the whole point.

### Why lazy? (the "only when needed" half)

The client is built only when a provider is first *asked for*. Call
`chat("openai", ...)` but never `chat("gemini", ...)`? Then a Gemini client
is never built, and Gemini's key is never checked. That's why a user with
only one provider's key isn't forced to supply all three. Lazy = don't do
the work (or the validation) until it's actually needed.

### Cache at the RIGHT layer — not every layer

The most important lesson. Three functions, three different caching answers:

```
_get_client  →  builds a CLIENT (expensive + stable)  →  CACHE it
chat         →  makes a CALL (fresh result each time) →  DON'T cache
compare      →  orchestrates chat() x3                →  DON'T cache
```

Rule: **cache things that are expensive to create AND don't change. Never
cache things whose whole purpose is fresh output.**

- Client = infrastructure, same every time → cache.
- Chat response = a result, different every time → never cache (caching it
  would return stale answers, defeating the point).
- `compare` = pure orchestration, nothing of its own to cache.

The elegant payoff: cache once at the bottom layer (`_get_client`), and
*every* layer above benefits for free. When `compare()` runs, it calls
`chat()` three times, which calls `_get_client()` three times — and on a
second `compare()`, all three clients are already cached and reused, while
the answers stay fresh. One cache, at the right spot, speeds up the whole
stack above it.

### The Restaurant Analogy

```
Building the client   =  firing up the pizza oven (expensive)
The top check         =  "is the oven already hot?"

First pizza order  → oven cold → fire it up (build), leave it on (cache)
Second pizza order → oven hot  → skip straight to cooking (return cached)
```

You don't rebuild the oven per pizza. Heat once, reuse.

### One Subtle Detail — Cache Lives at Module Level

`_clients = {}` sits at the TOP of the file, outside any function. This is
necessary: if it lived *inside* `_get_client`, it would be recreated empty on
every call and the cache would never persist. Module level means it survives
between calls — which is the entire point.

---

## 🏛️ Worked Example — Multi-LLM Architecture

The system built for routing requests to OpenAI / Gemini / Ollama.

### The Layers (top to bottom = request flow)

```
summarizer.py     →  the TASK. "I want a summary." Names a provider.
                     (knows nothing about HOW providers work)
       ↓
policy.py         →  the DECISION. "Use Gemini for this." (DEFERRED to v2 —
                     in v1 there's no real choice to make, so it isn't built)
       ↓
llm_client.py     →  the MECHANISM (dumb plumbing).
                     chat(provider, model, messages) → one provider, one answer
                     compare(messages)               → orchestrates chat() x3
                     _get_client(provider)           → lazy, cached, fail-fast
       ↓
OpenAI / Gemini / Ollama   →  the providers (uniform via OpenAI-compatible)

config.py         →  feeds keys/models INTO llm_client (lazy validation)
```

### The Design Decisions (and the principles behind them)

```
Decision                          Principle
────────                          ─────────
Caller names the provider         Mechanism vs Policy (plumbing stays dumb)
Clients created lazily + cached   Lazy init (one key, not three, required)
Missing key → crash loudly        Fail-fast (setup error, not runtime)
compare() separate from chat()    Single Responsibility (one job each)
Response shape hidden in client   Encapsulation (hide it in one place)
policy.py deferred to v2          Don't build a layer until it has a real job
```

### Fail-Fast vs Fail-Safe — The Subtle Trap Here

Two DIFFERENT failure scenarios, OPPOSITE answers:

```
Scenario A: Provider NOT CONFIGURED (no key in .env)
  → SETUP/DEVELOPER error
  → FAIL FAST. "GEMINI_API_KEY not found."
  → Silence here = silently broken product

Scenario B: Provider configured but API is DOWN at runtime
  → RUNTIME degradation
  → FAIL SAFE makes sense (fall back to another provider)
```

Missing config → fail fast. Live outage → fail safe. Same instinct, but you
have to aim it at the right scenario.

Note: the fail-fast check RELOCATED. With one provider it lived in config
(crash at import). With three providers that's wrong — it would force a user
with one key to supply all three. So it moved to point-of-use in
`_get_client`, firing per-provider only for the provider actually used.

### A Provider That Breaks the Pattern — Ollama

OpenAI and Gemini are cloud APIs needing real keys. Ollama runs LOCALLY:

```
- The "key" is a placeholder ("ollama") — required by the SDK, ignored.
- The failure mode isn't "missing key" — it's "is the server running?"
- Needs Ollama installed + model pulled + server running BEFORE any call.
```

It still fits the uniform chat() interface (OpenAI-compatible base_url at
localhost), but its failure is a connection error, not an auth error. Good
reminder: "provider" isn't one shape — cloud vs local differ in setup and
failure, even behind a uniform call.

---

## 🧩 How to Think in Components

When designing any system, ask these in order:

```
1. What are the distinct JOBS?        → each job = a potential module
2. What's mechanism vs policy?        → keep them in separate layers
3. Where does the MESS live?          → encapsulate it in ONE place
4. What's the clean INTERFACE?        → the function signature others call
5. What can FAIL, and how?            → fail-fast (setup) vs fail-safe (runtime)
6. What can be added LATER?           → leave room without building it now
```

### "Build for today, leave room for tomorrow"

The senior move: architect so future features are *easy to add* — but don't
build them yet.

```
Today:  caller picks provider (simple, teaches the abstraction)
Later:  fallback + cost-routing build ON TOP of this cleanly
        (because policy is already a planned, separated layer)
```

Over-engineering = building tomorrow's features today.
Good architecture = making tomorrow's features cheap to add.

---

## 🎓 Interview-Ready Knowledge

I should be able to confidently discuss:

- ✅ Why you sketch architecture before writing code
- ✅ Why architecture comes before API verification
- ✅ Mechanism vs policy separation
- ✅ Encapsulation (hiding mess behind a clean interface)
- ✅ Orchestration (coordinating simple operations)
- ✅ Lazy initialization + caching, and caching at the right layer
- ✅ Single Responsibility applied at the module level
- ✅ Fail-fast (config errors) vs fail-safe (runtime outages)
- ✅ "Build for today, leave room for tomorrow"

---

## 🚀 The Senior Mindset

```
Junior:  "Let me start coding and figure out structure as I go."
Senior:  "Let me sketch the pieces, decide mechanism vs policy,
          find where the mess lives, THEN code with confidence."

Junior:  "I'll make the plumbing smart so it picks the best provider."
Senior:  "Plumbing stays dumb and predictable. Smarts live in a
          policy layer I can change without touching the plumbing."
```

A diagram is decisions made visible. Make the diagram, make the decisions.

---

## Related

- [Single Responsibility Principle](single-responsibility.md) — one job per module
- [Modular Code](modular-code.md) — splitting into files/packages
- [Fail Fast Pattern](fail-fast-pattern.md) — config errors crash loudly
- [Fail Safe Pattern](fail-safe-pattern.md) — runtime outages degrade gracefully
- [Defensive Programming](defensive-programming.md) — validating at boundaries
- [Data Structures in Practice](data-structures-in-practice.md) — the client cache is a dict