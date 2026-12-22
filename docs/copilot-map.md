# Analytics Copilot: Plan and Vocabulary Map

One project, built in stages. Every term from the 8-week LLM Engineering course
(plus what the course leaves out) is mapped to the place it gets built and the
proof that it works.

**Rule:** a term is Done only when the "Where it lives" and "Proof" columns are
both filled with something real: a file and function, and a result you can show.

**Status values:** Not started / In progress / Done / Gap (built but can't yet
explain it in two sentences without notes)

---

## 1. The project

An Analytics Copilot over the public Google Analytics sample dataset: a chat
assistant that answers questions by running SQL on the data and by retrieving
metric definitions from documentation, with evals measuring both.

| Stage | Deliverable | Works on its own as |
|---|---|---|
| 0 | Close out `v1_llm_engineering` (Raj Comics) | Finished Week 1 demo |
| 1 | Conversational Analytics Agent: questions answered by SQL | Agent with tools |
| 2 | Eval harness | Agent with measured quality |
| 3 | Metrics Knowledge Assistant: RAG over metric docs | RAG with retrieval metrics |
| 4 | Analytics Copilot: one agent routing between SQL and docs | The flagship |
| 5 | Production hardening | Deployable, observable system |

Decisions still open (make them at the start of Stage 1, discussion first):
- Which GA sample dataset, and which local SQL engine to query it with
- Repo name (suggested: `analytics-copilot`)

---

## 2. Stage 0: close out Raj Comics (done)

- [x] `git status`, then commit the half-built tool work as WIP
      (`tools.py`, `assistant.py`, `chat_with_tools`, the policy "agent" line)
- [x] Confirm the docs batch is committed (llm-chains, generators-and-streaming,
      session 05, index)
- [x] Short README: what the digest chain does, how to run it, what it shows
- [x] Note known debt in the README: dead `extract_text`, rename `extract_text_v1`
- [x] `git tag v2-digest-chain` and push with tags

Carry into the new repo: `config.py`, `llm_client.py`, `policy.py`, and `notes/`.

---

## 3. Already built in `v1_llm_engineering`

Before ticking these, do the two-sentence check on each. Anything shaky is a Gap.

| Term | Where it lives | Proof | Status |
|---|---|---|---|
| System / user prompt | `summarizer.py`, prompts in `digest.py` | Summaries and digest generated | Done, check |
| One-shot prompting | `CALL1_SYSTEM_PROMPT` in `digest.py` | Model returns the example's JSON shape | Done, check |
| Streaming | `llm_client.chat_stream`, `digest.write_digest_stream` | Digest prints chunk by chunk | Done, check |
| JSON mode | `chat(response_format=...)`, `pick_characters` | Parseable JSON from Call 1 | Done, check |
| Markdown output | `write_digest` | Rendered digest | Done, check |
| Multi-provider via `base_url` | `config.PROVIDERS`, `llm_client._get_client` | `compare()` answers from 3 providers | Done, check |
| Model-per-task routing | `policy.py` (task to tier to provider) | Filter on cheap tier, generate on strong | Done, check |
| LLM chain | `digest.digest()` | URL in, digest out | Done, check |
| Defensive parsing and validation | `parse_json`, `validate_characters` | Fenced JSON parsed; out-of-list URLs dropped | Done, check |
| Context building | `scrape_characters`, `build_context` | Capped, labelled context string | Done, check |
| Function calling (the "ask" half) | `tools.py` schema, `chat_with_tools` | LLM requested `get_character_info("Nagraj")` | In progress |

---

## 4. Tier 1: build in the project

"Where it lives" paths below are proposals until the code exists.

### Stage 1: Conversational Analytics Agent

| Term | Where it lives | Proof | Status |
|---|---|---|---|
| Tool schema | `tools.py` | LLM requests the right tool with valid arguments | Not started |
| Function calling (full round trip) | `assistant.py: handle_tool_calls` | Tool result returned with matching `tool_call_id` | Not started |
| Tool loop / agent | `assistant.py: run_agent` | A question needing 2 tool calls is answered | Not started |
| Text-to-SQL | `tools.py: run_sql` | Correct result for a set of known questions | Not started |
| Structured outputs | SQL request and answer schemas | Output always matches the schema | Not started |
| Conversation history | `assistant.py` message list | Follow-up question uses earlier context | Not started |
| Chat UI | `app.py` (Gradio) | Working chat in the browser, streamed | Not started |
| Model choice, cost vs quality | `policy.py` "agent" task | Same eval set run on 2 models, compared | Not started |

### Stage 2: Eval harness

| Term | Where it lives | Proof | Status |
|---|---|---|---|
| Golden test set | `evals/golden.jsonl` | Questions with reference answers and expected SQL | Not started |
| Tool-call correctness | `evals/agent.py` | Share of cases with the right tool and arguments | Not started |
| Task success rate | `evals/agent.py` | Share of cases with the right final answer | Not started |
| LLM-as-a-judge | `evals/judge.py` | Judge scores agree with your own on a sample | Not started |
| Regression run | `evals/run.py` | Before and after numbers for one prompt change | Not started |
| pass@K | `evals/agent.py` | Share of cases solved in at least 1 of K runs | Not started |

### Stage 3: Metrics Knowledge Assistant (RAG)

| Term | Where it lives | Proof | Status |
|---|---|---|---|
| Embeddings / encoder | `rag/embed.py` | Similar texts score closer than unrelated ones | Not started |
| Chunking | `rag/chunk.py` | Two strategies compared on the test set | Not started |
| Vector store | `rag/store.py` | Top-K chunks returned for a query | Not started |
| Hybrid search | `rag/retrieve.py` | Keyword plus vector vs vector only, measured | Not started |
| Metadata filtering | `rag/retrieve.py` | Query restricted by a metadata field | Not started |
| Re-ranking | `rag/rerank.py` | Retrieval metric before and after | Not started |
| Query rewriting / expansion | `rag/query.py` | Retrieval metric before and after | Not started |
| Recall@K, Precision@K | `evals/retrieval.py` | Numbers on the test set | Not started |
| MRR, nDCG | `evals/retrieval.py` | Numbers on the test set | Not started |
| Citations | `rag/answer.py` | Every answer names the chunk it came from | Not started |
| Faithfulness (factuality) | `evals/judge.py` | Share of answers supported by the retrieved context | Not started |

### Stage 4: Analytics Copilot

| Term | Where it lives | Proof | Status |
|---|---|---|---|
| Agentic RAG / routing | `assistant.py` with SQL and docs tools | Agent picks the right source per question | Not started |
| Memory | `memory.py` | Fact from an earlier session is used later | Not started |
| Context engineering | `context.py` | Long chat stays under a token budget | Not started |
| Prompt caching | `llm_client.py` | Cached tokens visible in usage, cost drop measured | Not started |
| Planning | `assistant.py` | Multi-step question broken into steps and answered | Not started |

### Stage 5: Production hardening

| Term | Where it lives | Proof | Status |
|---|---|---|---|
| Tracing / observability | `tracing.py` | One request's full trace: prompts, tool calls, timings | Not started |
| Cost and latency tracking | `tracing.py` | Cost per request; P95 and P99 latency reported | Not started |
| Human-in-the-loop | `guardrails.py` | Risky action pauses for approval; escalation rate reported | Not started |
| Retries and provider fallback | `llm_client.py` | Simulated outage handled without a crash | Not started |
| Guardrails | `guardrails.py` | Write/delete SQL blocked; off-topic refused | Not started |
| Prompt injection | `evals/security.py` | Injection test cases and the pass rate | Not started |
| MCP | `mcp_server.py` | Tools callable from an MCP client | Not started |
| Azure mapping | `docs/azure-mapping.md` | Each component mapped to its Azure equivalent; one run on Azure OpenAI | Not started |

---

## 5. Tier 2: understand well, one small notebook each

| Cluster | Terms | Hands-on | Status |
|---|---|---|---|
| Hugging Face | Hub, `transformers`, pipelines, tokenizers, inference | Run one open-source model locally | Not started |
| Fine-tuning | When it helps vs prompting, dataset format, the OpenAI flow | Write a one-page decision rule | Not started |
| Open-source fine-tuning | LoRA, quantization, QLoRA, base model, hyperparameters | One small QLoRA run, or a read-through of one | Not started |
| Multi-agent | Planning agent, agent collaboration | Read one framework example after Stage 4 | Not started |
| Frameworks | LangChain, LangGraph, agent SDKs | Reading level, after building by hand | Not started |
| Deployment | Serverless inference, model behind an API | Covered by Stage 5 for the app itself | Not started |

Training-loop terms (forward pass, loss, backprop, optimization, learning rate,
softmax, cross-entropy) belong to the transformer track, not this project.

---

## 6. Tier 3: definition only

| Term | One line |
|---|---|
| Modal | A serverless platform for running models and code in the cloud; one option among several |
| Leaderboards / arenas | Public rankings of models; useful for a shortlist, but your own eval set decides |
| Graph RAG | Retrieval that follows relationships between documents or entities, not just similarity |
| Hierarchical RAG | Summaries at several levels, so retrieval can work from overview down to detail |
| Synthetic data | Using an LLM to generate training or test data |
| Code generation (Python to C++) | The course's Week 4 demo of LLMs rewriting code for speed |
| Audio transcription, TTS, image generation | Multi-modal inputs and outputs; add only if the project needs them |
| Diarization | Labelling which speaker said what in a transcript |
| OCR | Turning scanned pages or images into text before an LLM reads them |
| Continuous batching | A serving technique: new requests join a running batch instead of waiting for the next one |
| KV caching | Reusing attention computations for tokens already processed, so generation doesn't redo them |

---

## 7. Working order

```
Stage 0  Close out Raj Comics
Stage 1  Tool loop -> text-to-SQL -> structured outputs -> chat UI
Stage 2  Golden set -> agent evals -> judge -> regression run
Stage 3  Embed -> chunk -> store -> retrieve -> measure -> improve
Stage 4  Route between SQL and docs -> memory -> context budget
Stage 5  Tracing -> guardrails -> MCP -> Azure
Tier 2 notebooks: any time between stages
```

## 8. Week targets (first pass)

Pace: one hour a day, six days a week, one day off as buffer. One brick per
session. End every session with a commit and a one-line note of the next step.

| Week | Stage | Done when |
|---|---|---|
| 1 | 0 and 1 | Raj Comics closed; agent answers a question by running SQL |
| 2 | 1 | Follow-up questions and the chat UI work; structured outputs in place |
| 3 | 2 | Golden set of about 30 questions; accuracy number reported |
| 4 | 3 | Docs retrieval works; Recall@K measured; one improvement shown |
| 5 | 4 | One agent uses both tools; memory and context budget in place |
| 6 | 5 | Tracing, read-only SQL guardrail, one run on Azure OpenAI |
| 7 | Buffer | Catch up on anything that slipped; README and demo |

First-pass rules:
- Minimum version of each stage: one working proof per term, then move on.
- Timebox: when the week ends, move to the next stage and note what's open.
- Concept breakdowns stay short, about ten minutes per cluster before building.
- Deferred to a second pass after week 7: MCP, prompt-injection tests,
  prompt caching, pass@K, human-in-the-loop, hybrid search tuning,
  and the Tier 2 notebooks.

---

## 9. Parking list

New project ideas go here. Review only between stages. The test for each:
does it cover a Tier 1 term the copilot can't?

| Idea | Verdict |
|---|---|
| Price predictor (course capstone) | Use a small version as the LoRA/QLoRA notebook |
| Document intelligence pipeline (OCR, contracts) | Parked; structured outputs and validation are already in Stage 1 |
| Conversation intelligence (audio, diarization) | Parked; Tier 3 |
| Sovereign AI system (self-hosted open-weight models) | Covered by the Tier 2 notebooks |

---

For each Tier 1 cluster: a short concept breakdown first (simple meaning,
technical meaning, why it matters, where it's used, example, how it differs
from related terms), then build, then fill in the Proof column.
