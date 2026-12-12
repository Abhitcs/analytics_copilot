# Error Handling Pattern

## The Three-Layer Approach

Real-world error handling has three layers:

```
Layer 1: PREVENT     →  validate inputs (fail fast)
Layer 2: HANDLE      →  catch known errors, recover gracefully  
Layer 3: ESCALATE    →  let unknown errors bubble up
```

## Code Example — All Three Layers

```python
def fetch_website(url: str, timeout: int = 10) -> str:
    # LAYER 1 — Prevent: validate inputs
    if not url.startswith(("http://", "https://")):
        raise ValueError(f"Invalid URL: {url}")
    
    try:
        # The risky operation
        response = requests.get(url, timeout=timeout)
        response.raise_for_status()
        return response.text
    
    # LAYER 2 — Handle: catch specific known errors
    except requests.Timeout:
        raise TimeoutError(f"Site took too long: {url}")
    
    except requests.HTTPError as e:
        if e.response.status_code == 403:
            raise PermissionError(
                f"Site blocked us: {url}. Try changing User-Agent."
            )
        raise  # re-raise other HTTP errors
    
    # LAYER 3 — Escalate: anything else bubbles up naturally
```

## When to catch vs when to let it raise

```
CATCH it if:
  ✓ You can recover (retry, use default, log and continue)
  ✓ You can give a better error message
  ✓ You need to clean up resources

LET IT RAISE if:
  ✓ You don't know how to handle it
  ✓ The caller knows better what to do
  ✓ It's a programming bug (let it crash for visibility)
```

## Anti-pattern: Catching everything

```python
# ❌ NEVER do this
try:
    do_something()
except:    # catches EVERYTHING including KeyboardInterrupt!
    pass   # silently ignores errors → bugs hide
```

This is "the swallowing exception anti-pattern". Hides real bugs.

## The Better Default

```python
try:
    do_something()
except SpecificException as e:
    # Handle the specific case I know about
    log.error(f"Specific error: {e}")
    raise              # re-raise for callers
```

## Real-World Connection

Production systems use detailed error handling for observability.
Tools like Sentry, DataDog rely on proper exception propagation.