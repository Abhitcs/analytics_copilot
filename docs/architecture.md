# Architecture

**Goal:** a chat assistant that answers web analytics questions with SQL and
metric documentation, and shows its evidence.

- What the product is: [product-brief.md](product-brief.md)
- Stages, terms and status: [copilot-map.md](copilot-map.md)

## You are here

**Stage 1, building `config.py`** (updated 2026-12-22)

Next: `llm_client.py` → `policy.py` → GA4 data → tool round trip → `run_sql` → agent loop

## Product flow

```mermaid
flowchart TD
    User([User question]) --> UI[Chat UI<br/>Stage 1]
    UI --> Agent[Agent: tool loop<br/>Stage 1, upgraded in Stage 4]
    Agent --> SQL[run_sql<br/>Stage 1]
    Agent --> Docs[search_docs<br/>Stage 3]
    SQL --> DB[(GA4 data in DuckDB)]
    Docs --> MD[(Metric docs)]
    Agent --> LLM[LLM layer<br/>Stage 1]
    Evals[Eval harness<br/>Stage 2] -.scores.-> Agent

    classDef now fill:#ffd966,stroke:#333,color:#000
    class LLM now
```

Yellow = being built now. Stage 5 (tracing, guardrails) wraps the whole flow.

## Inside the LLM layer

| File | Its one job |
|---|---|
| `policy.py` | Task → tier → (provider, model) |
| `llm_client.py` | Makes the call |
| `config.py` | Each provider's key and base URL |