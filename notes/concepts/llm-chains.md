# LLM Chains — Multi-Step Workflows

> How to build a workflow where multiple LLM calls do different jobs, glued
> together by code. Learned building the v2 digest chain (URL → markdown
> digest about Raj Comics characters).

---

## The Core Idea — A Chain

A chain is a **fixed sequence of steps** where an LLM call's output, acted on
by code, becomes the input to the next step. The v2 digest chain:

```
URL
 → scrape page + extract links        (code)
 → CALL 1: filter links → JSON         (LLM: cheap model)
 → parse + validate the JSON           (code — the load-bearing joint)
 → scrape the selected pages           (code)
 → build combined context              (code)
 → CALL 2: write digest → markdown      (LLM: strong model)
```

Two LLM calls doing **genuinely different jobs**, with code acting in
between. Call 1's output (chosen links), scraped by Python, becomes Call 2's
input (the context). *That interleaving is the chain.*

---

## Why Two Calls, Not One?

A single LLM call can't go fetch web pages mid-thought. The model can't say
"I should read the Nagraj page now" and browse to it — only *code* can
scrape. So the chain alternates:

```
LLM judges → code acts (scrapes) → LLM judges again
```

The LLM provides **judgment**; the code provides the ability to **act** on
that judgment (fetch pages, parse). Neither could do the whole job alone.

**Chain vs agent:** this is a *chain* (code decides the fixed sequence of
steps; the LLM makes decisions *within* a step). An *agent* would decide its
own next step. The v2 digest is a chain — an early taste of agentic patterns,
not a full agent.

---

## JSON as Glue (machine interface vs human interface)

The two calls return different formats, and the reason is *who consumes the
output*:

```
CALL 1 → JSON      because PYTHON consumes it (loops the URLs, scrapes them)
CALL 2 → Markdown  because a HUMAN reads it (the final digest)
```

This is the key distinction:

```
JSON     = machine-readable   (interface between LLM and code)
Markdown = human-readable      (interface between LLM and user)
```

Call 1 returns JSON *specifically because* the code between the calls needs
to act on it programmatically. If Call 1 returned prose ("I think Nagraj and
Doga are relevant..."), the code couldn't reliably extract URLs. The JSON is
the **glue** that lets code act between two LLM calls.

### Constraining JSON output — the reliability ladder

Getting valid JSON out of an LLM has levels of enforcement:

```
1. Prompt "return JSON"        weakest — model may add prose or ```fences
2. JSON mode                    response_format={"type":"json_object"}
   {"type":"json_object"}       → a STRONG HINT, valid JSON usually, NOT guaranteed
3. Structured outputs           response_format with a json_schema
   (json_schema)                → schema-enforced, 100% valid + right shape
```

Verified reality (from Gemini's own docs): JSON mode without a schema is
"only a strong hint and doesn't ensure 100% valid JSON." Through the
OpenAI-compatibility layer, schema mode support is shaky. So JSON mode gets
you *usually-valid* JSON — which is *why the code must parse defensively*
(below), and why native structured outputs are a future (v3) upgrade.

---

## Defensive Parsing & Validation — Don't Trust LLM Output

The joint where Call 1's JSON becomes code is **load-bearing**: if it fails,
the whole downstream chain dies. So the code treats LLM output as *untrusted
input* and defends at that boundary. Two defenses:

### Layer 1 — request it properly
Set `response_format={"type":"json_object"}` — the strong hint that gets
valid JSON most of the time.

### Layer 2 — parse defensively anyway
Even with the hint, the model might wrap JSON in ` ```json ` fences or add
prose. So strip fences before `json.loads()`:

```python
cleaned = raw.strip()
if cleaned.startswith("```"):
    cleaned = cleaned.split("```")[1]
    if cleaned.startswith("json"):
        cleaned = cleaned[4:]
return json.loads(cleaned.strip())
```

### Then validate the CONTENT
Valid format ≠ correct content. A model can return perfect JSON full of wrong
data — it may pick items that weren't even in the input. So validate against
what you know is true:

```python
allowed = set(original_links)
return [c for c in characters if c.get("url") in allowed]
```

Keep only items whose URL was actually in the list we gave it. This is
defensive programming at the LLM boundary: the LLM provides judgment, but
code verifies the judgment stayed in bounds.

> Key insight: **valid format is a PARSING concern; correct content is a
> MODEL-QUALITY concern.** Defensive parsing fixes format. It cannot fix a
> weak model's judgment — only a better model (or validation that drops bad
> picks) does that.

---

## Context Building — Curation, Not Concatenation

Before the final call, you assemble the context it reasons over. This is
*not* "dump everything in" — it's curation, because context has real costs:

```
Too much context → expensive (pay per token), slow, may exceed the limit,
                    and DILUTES signal (model wades through noise)
```

Three curation moves used in the chain:

1. **Clean the source** — strip boilerplate (nav menus, citations) so you're
   not paying tokens for "Main menu / Contact us" junk. Extract the real
   content (e.g. article paragraphs), not the whole raw page.
2. **Cap the length** — take the first N chars of each page. A Wikipedia
   article's *lead section* holds the dense, useful summary; the long tail is
   minutiae a digest doesn't need. Capping bounds cost and keeps signal high.
3. **Label the sections** — stitch with clear markers (`## Name`, dividers) so
   the model sees structured context and can write structured output.

> Garbage in, garbage (and expensive) out. Good context is curated, bounded,
> and labeled — not just concatenated.

---

## Model-per-Task

Different steps have different difficulty, so they deserve different models:

```
CALL 1 (filter links)   → EASY  → cheap model (don't waste tokens)
CALL 2 (write digest)    → HARD  → strong model (quality matters)
```

This decision lives in a **policy** layer, not hardcoded in the task
functions. (See the policy two-layer design: task→tier→provider.) The task
function just asks "who handles a filter task?" — policy decides.

---

## Concepts Checklist (Week 1)

Built in the v2 chain:
- Multi-step LLM workflow (the chain)
- Prompt design (system prompts per call)
- One-shot prompting (a JSON example in Call 1's prompt → model imitates it)
- JSON output (machine interface)
- Context building (curation + capping)
- Markdown generation (human interface)
- Streaming (see [Generators & Streaming](generators-and-streaming.md))
- Model-per-task (policy routing)

---

## Related

- [Generators & Streaming](generators-and-streaming.md) — yield, streaming the output
- [Three Kinds of Noise](noise-types-in-pipelines.md) — filtering the links cleanly
- [Defensive Programming](defensive-programming.md) — validating at boundaries
- [System Architecture](system-architecture.md) — mechanism vs policy, orchestration