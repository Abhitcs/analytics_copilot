# Generators & Streaming

> `yield` and generators — a Python concept where a function produces values
> one at a time instead of returning them all at once. Learned building
> streaming into the v2 digest chain (watching the digest "type" itself out).

---

## The Problem Streaming Solves

Normally, an LLM call waits until the *entire* response is generated, then
returns it all at once. For a digest that takes 5-10 seconds, the user stares
at a blank screen, then the whole thing appears.

**Streaming** shows the text *as it's generated* — token by token, appearing
gradually like someone typing.

```
Normal:     wait............ → whole answer appears at once
Streaming:  answer appears gradually, piece by piece as generated
```

Key point: it's purely a **user-experience** thing. The LLM generates tokens
one at a time *regardless*. Streaming just lets you *show* them as they
arrive instead of hiding them until done. Same total time — but the user sees
progress immediately instead of waiting at a blank screen.

---

## Generators — the Python Concept Underneath

Streaming works because of **generators**: functions that produce values one
at a time, on demand, instead of computing everything and returning it all.

The signal is `yield` instead of `return`:

```python
def chat_stream(provider, model, messages):
    stream = _get_client(provider).chat.completions.create(
        model=model, messages=messages, stream=True,
    )
    for chunk in stream:
        content = chunk.choices[0].delta.content
        if content:
            yield content          # ← yields ONE piece, then continues
```

### return vs yield

```
return  → compute everything, hand back the whole result, function ENDS
yield   → hand back ONE value, PAUSE, resume from here when asked for the next
```

A function with `yield` is a **generator**. It doesn't run to completion and
return — it produces a value, pauses, and continues from that spot the next
time a value is requested.

### Mental model — the sushi conveyor belt

```
Normal function = ordering a pizza:  wait, then get the WHOLE pizza
Generator       = sushi conveyor:    pieces come one at a time, take each
                                       as it arrives
```

`yield content` puts one piece on the belt. The caller grabs it, then the
function resumes to the next `yield`.

---

## How You USE a Generator

You don't get a value back — you **loop over it**, pulling pieces as they
arrive:

```python
for piece in chat_stream("openai", model, messages):
    print(piece, end="", flush=True)
```

- `end=""` — no newline between pieces, so they join into flowing text
- `flush=True` — display each piece immediately, don't buffer

The result: text appears gradually, like typing. Each loop iteration pulls
the next `yield`ed piece.

---

## Where Streaming Lives — Two Layers

Streaming is a *mechanism* concern (how you talk to the API), so it touches
the plumbing — but the task layer gets a streaming variant too. Mirrors the
non-streaming pair:

```
MECHANISM (llm_client):  chat()         → returns a string
                         chat_stream()  → yields chunks (generator)

TASK (digest):           write_digest()        → uses chat()
                         write_digest_stream()  → uses chat_stream()
```

`chat_stream` is generic (streams any conversation, any provider — knows
nothing about digests). `write_digest_stream` is digest-specific (adds the
prompt/context, picks the provider via policy) and *returns the generator*
`chat_stream` produces — passing the live stream up to its caller to consume.

### Why a separate chat_stream() instead of a stream=True flag on chat()?

Because a streaming call has a genuinely different **return type**: `chat()`
returns a *string*, but a streaming call returns a *generator* (you loop over
it). A `stream=True` flag would make one function return two different
things depending on the flag — messy, hard to type-hint honestly. Different
shapes deserve different functions. (Same reason `compare()` is separate from
`chat()`.)

---

## Streaming Chunk Details

Each streamed chunk carries a `delta` — the *new* bit of text since the last
chunk, not the whole thing so far:

```python
content = chunk.choices[0].delta.content   # delta = the NEW piece
if content:                                 # some chunks (first/last) carry none
    yield content                           # skip the empty ones
```

The `if content:` guard matters — the opening and closing chunks often carry
no text, so you skip them rather than yielding `None`.

---

## Generators Beyond Streaming

`yield`/generators are a general Python tool, not just for LLMs. They're
useful whenever you want to produce a sequence lazily (one at a time) rather
than building a whole list in memory — reading a huge file line by line,
paginating an API, generating an infinite sequence. Streaming LLM output is
just one natural fit: the tokens arrive one at a time, so a generator that
yields them one at a time matches perfectly.

---

## Quick Reference

```
yield             makes a function a GENERATOR (produces values one at a time)
return vs yield   return ends & hands back everything; yield pauses & hands
                  back one value, resumes next time
use it            loop over it: for piece in gen(): ...
streaming = UX    same total time, but show tokens as they arrive
stream=True       the API flag that makes the response come in chunks
delta.content     each chunk's NEW text (guard against empty chunks)
```

---

## Related

- [LLM Chains](llm-chains.md) — the digest chain streaming plugs into
- [System Architecture](system-architecture.md) — mechanism vs task layers;
  why chat_stream is separate (different shape = different function)