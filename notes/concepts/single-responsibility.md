# Single Responsibility Principle (SRP)

## What it is

Each function, file, or class should do ONE thing — and do it well.

> "A module should have one, and only one, reason to change."
> — Robert C. Martin

## Why it matters

```
ONE function doing 3 things:
  fetch_and_parse_and_summarize(url)
  → hard to test (can't test each step alone)
  → hard to reuse (always does all 3)
  → hard to fix (bug could be anywhere)

THREE functions doing 1 thing each:
  fetch_website(url)
  parse_html(html)
  summarize_text(text)
  → testable in isolation
  → composable (mix and match)
  → bugs are easy to locate
```

## Code Example — Before and After

### ❌ Violates SRP

```python
def do_everything(url):
    # Fetch
    response = requests.get(url)
    # Parse
    soup = BeautifulSoup(response.text)
    titles = soup.find_all('h3')
    # Summarize
    client = OpenAI(...)
    summary = client.chat.completions.create(...)
    return summary
```

### ✅ Follows SRP

```python
# scraper.py
def fetch_website(url):
    return requests.get(url).text

# parser.py  
def extract_titles(html):
    soup = BeautifulSoup(html)
    return [h3.text for h3 in soup.find_all('h3')]

# summarizer.py
def summarize(text):
    return client.chat.completions.create(...)
```

## How to recognize SRP violations

Ask: **"What's this function/class for?"**

```
"It fetches data and parses it"          ❌ uses "and"
"It fetches HTML"                        ✅ one job
"It manages users and sends emails"      ❌ uses "and"
"It manages users"                       ✅ one job
```

If you say "and" — split it.

## Real-World Connection

Every well-designed system at scale uses SRP. Microservices architecture
is essentially SRP applied at the service level — each service does one thing.

## Related

- [Modular Code](modular-code.md)
- [Module Structure Pattern](../patterns/module-structure.md)