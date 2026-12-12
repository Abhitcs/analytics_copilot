# Defensive Programming

## What it is

Writing code that **expects things to go wrong** and handles them gracefully,
instead of assuming the happy path.

## The Three Mindsets

```
Optimistic   →  "Inputs will be fine, network will work"
Pessimistic  →  "Things WILL fail, prepare for it"  ← Senior engineer
Paranoid     →  "Everything is hostile" (security/banking)
```

## What can go wrong (real examples)

When making an HTTP request:

- Network is down
- Server is slow (need timeout)
- Server returns 500 error
- Server returns wrong data type
- Response is truncated
- Bot detection blocks you
- Rate limit hit

When parsing HTML:

- Page structure changed
- Element not found
- Element has unexpected format
- Content is in different language

## Code Example

```python
def fetch_website(url: str, timeout: int = 10) -> str:
    # Defense 1 — validate input
    if not url.startswith(("http://", "https://")):
        raise ValueError(f"Invalid URL: {url}")
    
    # Defense 2 — pretend to be a browser (avoid 403)
    headers = {"User-Agent": "Mozilla/5.0..."}
    
    # Defense 3 — never wait forever
    response = requests.get(url, headers=headers, timeout=timeout)
    
    # Defense 4 — check the status before using the data
    response.raise_for_status()
    
    return response.text
```

Each defense covers a different failure mode.

---

## 🚨 Real Failure Scenarios — What Happens Without Defenses

Let's see EXACT failures with vs without defensive checks. This makes the
importance crystal clear.

### The Setup — A Function Without Defenses

```python
def summarize(text):
    # NO isinstance check, no .strip() check!
    messages = [
        {"role": "system", "content": "Summarize this"},
        {"role": "user", "content": text}
    ]
    response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=messages
    )
    return response.choices[0].message.content
```

Now watch what happens with bad inputs...

---

### Scenario 1 — Caller Passes `None`

Common bug: a previous step returns `None` instead of text.

```python
text = extract_text(html)   # returned None (silent failure)
summary = summarize(text)   # ← None gets passed!
```

#### Without Defense

```python
openai.BadRequestError: Error code: 400 - {
  'error': {
    'message': "Invalid type for 'messages[1].content': expected 
                one of a string or array of objects, but got null"
  }
}

Traceback:
  ... 30+ lines deep into OpenAI library ...
```

Problems:
- ❌ Error comes from OpenAI servers (slow + wasted API call cost)
- ❌ Cryptic error mentions "null" not "None"
- ❌ Doesn't tell you WHERE in YOUR code the None came from
- ❌ Stack trace goes deep into library code

#### With Defense

```python
if not isinstance(text, str):
    raise TypeError(f"text must be str, got {type(text).__name__}")
```

Result:
```python
TypeError: text must be str, got NoneType
   at src/summarizer.py:42
```

✓ Clear error. Right line. Zero API cost. 5 seconds to diagnose.

---

### Scenario 2 — Caller Passes Integer

Variable mix-up bug:

```python
user_age = 25
summary = summarize(user_age)   # passed wrong variable!
```

#### Without Defense

```python
openai.BadRequestError: Invalid type for 'messages[1].content': 
expected string, but got an integer instead.
```

- ❌ From OpenAI servers (slow + costs money)
- ❌ Doesn't pinpoint YOUR code

#### With Defense

```python
TypeError: text must be str, got int
```

✓ Immediately obvious where the bug is.

---

### Scenario 3 — Caller Passes a List (WORST CASE)

```python
chunks = ["first part", "second part", "third part"]
summary = summarize(chunks)   # passed whole list, not joined text!
```

#### Without Defense — SILENT FAILURE!

OpenAI might actually accept it and return:
```
"The user has provided multiple text chunks. Each chunk discusses..."
```

😱 **No error at all!** But:
- Garbage output (looks like a real summary but isn't)
- Money wasted on the API call
- User receives confusing results
- You have NO IDEA there's a bug

**Silent failures are the WORST kind of bug.**

#### With Defense

```python
TypeError: text must be str, got list
```

✓ Bug caught BEFORE wasting an API call. Loud failure beats silent corruption.

---

### Scenario 4 — Empty String

Parser found nothing — returns `""`:

```python
text = extract_text(empty_html)   # returns ""
summary = summarize(text)
```

#### Without Defense

OpenAI receives an empty message. Returns:
```
"I'm not sure what you'd like me to summarize. Could you provide some text?"
```

- ❌ NO ERROR at all!
- ❌ Wasted API call (costs money)
- ❌ User gets useless "summary"
- ❌ You might not notice for days

#### With Defense

```python
if not text.strip():
    raise ValueError("text cannot be empty")
```

Result:
```python
ValueError: text cannot be empty
```

✓ Loud, clear error BEFORE wasting an API call.

---

### Scenario 5 — Whitespace Only (SNEAKY!)

```python
text = "   \n   \t  "
summary = summarize(text)
```

#### Without .strip() Check

Look closely at this naive check:

```python
if not text:        # "   " is TRUTHY in Python!
    raise ValueError(...)
# Check passes! Bug not caught!
```

The check fails because `"   "` is truthy. Then:
- OpenAI gets whitespace
- Returns garbage
- API call wasted
- User confused

#### With .strip() Check

```python
if not text.strip():    # .strip() removes whitespace
    # "   ".strip() = "" which IS falsy
    raise ValueError("text cannot be empty")
```

✓ Whitespace-only inputs caught!

**This is why we ALWAYS use `.strip()` when validating strings.**

---

## Why `isinstance()` Specifically?

### Alternative 1 — No check
```python
def summarize(text):
    # Trust the caller
```
❌ Vulnerable to all failures above.

### Alternative 2 — `type() == str`
```python
if type(text) != str:
    raise TypeError(...)
```
⚠️ Works but misses subclasses. Less Pythonic.

### Alternative 3 — `isinstance()`  ✅
```python
if not isinstance(text, str):
    raise TypeError(...)
```
✓ Pythonic. Handles inheritance. Industry standard.

---

## Why `.strip()` Specifically?

```python
text = ""       # falsy
text = "   "    # TRUTHY (this is the bug!)
text = "\n\t"   # TRUTHY (also a bug!)

text.strip()     # converts all three to ""
not text.strip() # all three become falsy → check passes
```

`.strip()` normalizes "kinda empty" strings to "actually empty" before checking.

**One small method call catches a whole category of bugs.**

---

## The Cost Comparison

### Without Defenses

```
Step 1: Bad value reaches function     
Step 2: Function builds messages       (data structure created with bad data)
Step 3: HTTP request to OpenAI         (network round-trip)
Step 4: OpenAI parses, validates       (their server detects)
Step 5: HTTP error response            
Step 6: SDK wraps error                
Step 7: Cryptic library stack trace    
Step 8: YOU debug for 30 minutes       😱

Time wasted:  30+ minutes
Money wasted: $0.001+ per failed call
Production impact: Real
```

### With Defenses

```
Step 1: Bad value reaches function     
Step 2: isinstance check fails         (caught immediately!)
Step 3: Clear TypeError raised         
Step 4: YOU fix the bug                ✓

Time wasted:  2 minutes
Money wasted: $0
Production impact: Zero
```

**Same input. 15x faster debugging. No wasted API calls.**

---

## Summary Table — All Bad Inputs

| Bad Input | Without isinstance | With isinstance |
|-----------|-------------------|-----------------|
| `None` | Cryptic OpenAI error after API call | Instant clear `TypeError: NoneType` |
| `int` | Cryptic OpenAI error after API call | Instant clear `TypeError: int` |
| `list` | **Possible silent corruption** | Instant clear `TypeError: list` |
| `dict` | Vague "got an object" error | Instant clear `TypeError: dict` |
| `bool` | **Possible silent garbage** | Instant clear `TypeError: bool` |
| `""` | API call wasted, useless response | Instant clear `ValueError` |
| `"   "` | API call wasted, useless response | Instant clear `ValueError` (with `.strip()`) |

**ONE line of defense protects against ALL of these.**

---

## The Real-World Story

There's a famous bug in Mars Climate Orbiter — a NASA spacecraft. It crashed because:

```
Lockheed Martin sent values in:  pounds-seconds (imperial)
NASA expected:                    newton-seconds (metric)
```

Cost: $327 million spacecraft destroyed.

**A simple type/unit check would have caught it.** This is defensive
programming at the highest stakes.

---

## The Mental Habit

When you write a function, ask:

> "If a malicious enemy gave me the worst possible inputs,
> would my code:
>   A) Crash with a cryptic error deep in a library?
>   B) Silently produce garbage?  
>   C) Fail loudly with a clear message?"

Only **C** is acceptable. Defensive programming is how you get C.

Senior engineers ask this automatically.

---

## A Mental Trick

Whenever you write a function, imagine:

```
You ship this function to your company's API
1000 different developers will use it
They will EVENTUALLY:
  - Pass None
  - Pass empty strings  
  - Pass wrong types
  - Pass malicious inputs
  
What happens then?
```

If your answer is "they get a clear error message and know exactly what's
wrong" → **you're defensive enough**.

If your answer is "they get a cryptic library error" or "the API silently
breaks" → **add more defenses**.

---

## Real-World Connection

Production systems are 70% happy-path code, 30% defensive code.
Hobby code is often 100% happy-path — which is why it breaks in production.

---

## TL;DR

```
Without defensive checks:
  ❌ Bad data travels through your code
  ❌ Wastes API calls (money)
  ❌ Cryptic errors from external libraries
  ❌ Possible silent failures (worst!)
  ❌ 30+ minutes of debugging

With defensive checks:
  ✓ Bad data stops at the door
  ✓ Zero wasted API calls
  ✓ Clear, actionable error messages
  ✓ Loud failure (never silent)
  ✓ 2 minutes of debugging
```

That **one line** (`isinstance` check) protects against 5 categories of bugs.
**Best ROI in software engineering.**

---

## Related

- [Fail Fast Pattern](fail-fast-pattern.md)
- [Type Hints](type-hints.md)
- [Error Handling Pattern](../patterns/error-handling.md)