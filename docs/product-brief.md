# Analytics Copilot: Product Brief

What we are building, who it is for, and what it does. `copilot-map.md` covers
how and in what order it gets built; this file covers what the product is.

---

## 1. One-line description

A chat assistant that answers questions about web analytics data: it writes and
runs SQL for questions about numbers, looks up documentation for questions
about definitions, and shows its work in both cases.

## 2. The problem

Getting an answer from analytics data today takes someone who knows SQL, knows
the tables, and knows how each metric is defined. Everyone else waits for that
person. Two things go wrong:

- **Access:** simple questions queue behind an analyst.
- **Trust:** two people compute "conversion rate" differently and get
  different numbers.

## 3. Who it is for

| User | What they ask |
|---|---|
| Business user (marketing, sales) | "How did organic traffic do last month?" |
| Analyst | "Give me sessions and revenue by channel, weekly, for Q3" |
| New team member | "What counts as a bounce? How is it calculated?" |

## 4. What it does

| Capability | Example | Built in |
|---|---|---|
| Answer data questions with SQL | "Sessions by channel last week" returns a table, plus the SQL used | Stage 1 |
| Hold a conversation | "Now only mobile" refines the previous answer | Stage 1 |
| Explain metrics from documentation | "How is bounce rate defined?" returns the definition with its source | Stage 3 |
| Combine both | "Which channel converts best, and how is conversion rate defined here?" | Stage 4 |
| Remember context | Recalls preferences or facts from earlier sessions | Stage 4 |
| Stay safe | Read-only queries; asks before anything risky; refuses off-topic requests | Stage 5 |

Every answer shows its evidence: the SQL that ran, or the document passage it
came from. An answer the user can't check is treated as a defect.

## 5. What it does not do

- It does not modify data. Queries are read-only.
- It does not build dashboards or charts (a possible later addition).
- It does not forecast or detect anomalies; those are separate ML work.
- It does not answer questions outside the dataset and its documentation.
  When it can't answer, it says so.

## 6. How it works

Each part is tagged with the stage that builds it.

```
User question
   |
Chat UI                                              [Stage 1]
   |
Agent  (an LLM running tools in a loop)              [Stage 1, upgraded in Stage 4]
   |-- run_sql      -> the analytics dataset -> rows       [Stage 1]
   |-- search_docs  -> metric documentation  -> passages   [Stage 3]
   |
Answer + evidence (SQL shown, sources cited)

Beside the product:
   Eval harness  scores the agent on a fixed test set      [Stage 2]

Around the whole product:                                   [Stage 5]
   Tracing       records each request: prompts, tool calls, cost, latency
   Guardrails    block unsafe SQL and off-topic requests
```

- Stage 2 never answers a user. It scores the agent, and keeps scoring through
  stages 3, 4, and 5.
- Stage 4 adds no new part. It upgrades the Stage 1 agent to choose between the
  two tools and keep memory.

The agent decides which tool a question needs. The tools do the work. The LLM
never touches the data directly; it asks for a query and the code runs it.

## 7. Data

- **Analytics data:** the public Google Analytics sample dataset.
- **Documentation:** metric definitions and a description of the tables,
  written or collected for the project.

## 8. How we know it works

Quality is measured, not judged by eye. Targets get set once the first
baseline numbers exist (Stage 2); until then these are the measures:

| Question | Measure |
|---|---|
| Does it pick the right tool? | Tool-call correctness |
| Is the final answer right? | Task success rate on the golden test set |
| Does retrieval find the right passage? | Recall@K, Precision@K, MRR |
| Is the answer supported by its sources? | Faithfulness |
| Is it fast and affordable? | P95 latency, cost per question |
| Is it safe? | Pass rate on unsafe-SQL and prompt-injection test cases |

## 9. Open decisions

Made at the start of Stage 1, discussion first:

1. Which Google Analytics sample dataset to use
2. Which local SQL engine to query it with
3. Repository name and folder structure

## 10. Stages

| Stage | Deliverable |
|---|---|
| 1 | Conversational Analytics Agent: questions answered by SQL |
| 2 | Eval harness |
| 3 | Metrics Knowledge Assistant: answers from documentation |
| 4 | Analytics Copilot: one agent using both |
| 5 | Production hardening: tracing, guardrails, MCP, Azure |

Each stage is a working product on its own. Details and the concept map are in
`copilot-map.md`.
