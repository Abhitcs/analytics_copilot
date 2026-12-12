# Web Technology Fundamentals

> Everything I learned about how the web actually works — from HTTP requests
> to bot detection. The foundation of all web scraping and API work.

---

## 🌐 The Internet Basics

### Client and Server

```
CLIENT                        SERVER
──────                        ──────
Your computer/browser         A computer somewhere in a data center
Asks for things               Responds with data
Examples:                     Examples:
  Chrome browser                google.com
  Python script                 api.openai.com
  Mobile app                    netflix.com
```

The web is just two computers talking to each other.

### How a URL Becomes a Webpage

```
1. You type:        google.com
2. DNS lookup:      "Where does google.com live?"
                    → Returns IP: 142.250.80.46
3. Browser sends:   HTTP request to that IP
4. Server returns:  HTML response
5. Browser renders: Pretty webpage on screen
```

---

## 🏗️ Frontend vs Backend

```
FRONTEND                          BACKEND
────────                          ───────
What you SEE                      What you DON'T see
Buttons, colors, animations       Databases, business logic, APIs
Lives in: browser                 Lives in: servers
Built with: HTML, CSS, JS         Built with: Python, Java, Node, etc.

Example:                          Example:
  Login button                    Validates password
                                  Stores user session
                                  Logs the activity
```

### The Restaurant Analogy

```
Frontend = Dining area     (what customers see)
Backend  = Kitchen         (where actual work happens)
Database = Pantry/storage  (where ingredients are kept)
API      = Waiter          (carries requests between them)
```

---

## 🔌 APIs (Application Programming Interface)

> An API is a door between two programs with rules about how to knock.

### How APIs Work

```
Your code            →  "GET https://api.weather.com/london"
Weather API server   →  "Sure! Here: { temp: 15, rain: true }"
Your code            →  uses the data
```

### Types of APIs

```
REST APIs    →  Standard HTTP-based (most common)
GraphQL      →  Newer, more flexible queries
WebSocket    →  Real-time bidirectional (chats, live data)
gRPC         →  Fast, used between microservices
```

For our work, we use REST APIs (OpenAI, scraping endpoints).

---

## 📨 HTTP Requests — The Heart of the Web

Every web interaction is an HTTP request.

### HTTP Methods (Verbs)

```
GET     →  "Give me this resource"           (read)
POST    →  "Here's some data, save it"       (create)
PUT     →  "Replace this resource"           (update)
PATCH   →  "Modify part of this resource"    (partial update)
DELETE  →  "Remove this resource"            (delete)
```

We mostly use GET when scraping, POST when calling APIs like OpenAI.

### Anatomy of an HTTP Request

```
GET https://example.com/page HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64)...
Accept-Language: en-US
Cookie: session_id=abc123
```

Three parts:
1. **Method + URL** — what you want
2. **Headers** — metadata about the request
3. **Body** — (for POST/PUT) the actual data

---

## 📋 HTTP Headers — The Metadata

Headers are key-value pairs that describe your request.

### Common Request Headers

```
User-Agent       →  Who is asking? (browser, bot, script)
Accept           →  What format do I want? (HTML, JSON, image)
Accept-Language  →  What language?
Cookie           →  Session/auth tokens
Authorization    →  Bearer tokens, API keys
Content-Type     →  What kind of body am I sending?
Referer          →  Which page sent me here?
```

### Common Response Headers

```
Content-Type     →  What format is the response?
                    text/html, application/json, image/png
Content-Length   →  How big is the response in bytes?
Set-Cookie       →  Server tells browser to save a cookie
Cache-Control    →  How long can browser cache this?
Server           →  What server software (nginx, Apache)
```

### Why Headers Matter for Scraping

```python
# Default Python — looks like a bot!
requests.get(url)
# Sends: User-Agent: python-requests/2.33.1
# Server: "BLOCKED - obvious bot"

# Browser-like — looks legit!
requests.get(url, headers={
    "User-Agent": "Mozilla/5.0 (Windows NT 10.0...)"
})
# Server: "Looks like Chrome, allow it"
```

---

## 🔢 HTTP Status Codes

The server's "answer" is always a 3-digit code.

### The Five Categories

```
1xx  →  Informational (rare)
2xx  →  SUCCESS ✓
3xx  →  Redirection (go look elsewhere)
4xx  →  Client error (YOUR fault)
5xx  →  Server error (THEIR fault)
```

### The Most Important Codes

```
200 OK                  →  Everything worked
201 Created             →  Your POST created something
204 No Content          →  Worked but nothing to return

301 Moved Permanently   →  URL changed forever
302 Found               →  Temporary redirect

400 Bad Request         →  Your request was malformed
401 Unauthorized        →  Need to login
403 Forbidden           →  Logged in but not allowed (or bot detection!)
404 Not Found           →  This page doesn't exist
429 Too Many Requests   →  Rate limited (slow down!)

500 Internal Server     →  Server crashed
502 Bad Gateway         →  Proxy/load balancer issue
503 Service Unavailable →  Server overloaded or maintenance
504 Gateway Timeout     →  Server too slow to respond
```

### What to Do for Each

```
200       →  Use the data
301/302   →  Follow the redirect (most libraries do automatically)
401       →  Add auth credentials
403       →  Add browser headers, try fewer requests
404       →  URL is wrong, check it
429       →  Wait and retry (use exponential backoff)
500-504   →  Server problem, retry later
```

---

## 🤖 Bot Detection — Why Sites Block You

Companies don't want bots scraping their content. They detect bots by:

### Signal 1 — User-Agent String

```
Looks like:
  python-requests/2.33.1     →  obviously a bot, BLOCK
  Mozilla/5.0 Chrome/120     →  looks like browser, ALLOW
```

This is the easiest to fake (and most basic detection).

### Signal 2 — Request Patterns

```
A real human:
  Reads page for 10 seconds
  Clicks a link
  Reads next page for 8 seconds
  
A bot:
  Hits 1000 pages in 60 seconds  ← suspicious!
```

Solution: Add delays between requests.

### Signal 3 — Missing Headers

Real browsers send 10+ headers. Scripts often only send User-Agent.

```python
# Bot-like (suspicious)
headers = {"User-Agent": "Mozilla/5.0..."}

# More browser-like
headers = {
    "User-Agent": "Mozilla/5.0...",
    "Accept": "text/html,application/xhtml+xml...",
    "Accept-Language": "en-US,en;q=0.9",
    "Accept-Encoding": "gzip, deflate",
    "Connection": "keep-alive",
}
```

### Signal 4 — JavaScript Execution

Many anti-bot systems serve a JS challenge. Real browsers run it; scripts don't.

```
First response: HTML with JavaScript challenge
Real browser:   runs JS, gets cookie, refetches
Python script:  doesn't run JS, fails challenge
```

Solution: Use Playwright or Selenium (real browser automation).

### Signal 5 — IP Reputation

```
Cloud server IPs (AWS, Azure)  →  often pre-flagged as bots
Residential IPs (your home)    →  trusted
```

Solution: Use residential proxies (advanced topic).

### Signal 6 — Rate Limits

Even allowed scrapers must respect:

```
ratelimit-limit:      100      (max requests)
ratelimit-remaining:  87       (you have 87 left)
ratelimit-reset:      1641234  (when counter resets)
```

If `429 Too Many Requests` → back off!

---

## 🌐 Static vs Dynamic Websites — A Key Distinction

### Static (Server-Side Rendered) Sites

```
You request URL
   ↓
Server sends FULL HTML with all content
   ↓
BeautifulSoup reads it ✓ EASY
```

**Examples:** books.toscrape.com, Wikipedia, blogs

### Dynamic (Client-Side Rendered) Sites

```
You request URL
   ↓
Server sends EMPTY HTML shell + JavaScript
   ↓
Browser runs JS
   ↓
JS makes API calls to backend
   ↓
JS builds the page
   
BeautifulSoup sees only the empty shell ❌
```

**Examples:** Modern React apps, single-page applications

### How to Tell Which

Open DevTools → Network tab → Reload page:

```
STATIC site:
  index.html arrives → already has content ✓
  
DYNAMIC site:
  index.html arrives → mostly empty
  Multiple Fetch/XHR calls follow → that's where content is
```

### Solutions for Dynamic Sites

```
Option 1: Find the hidden API
  → Inspect Network tab, find the JSON calls
  → Call those endpoints directly (fastest!)

Option 2: Use a real browser
  → Selenium or Playwright
  → Slow but works on anything

Option 3: Look for SSR (server-side rendering)
  → Many modern sites use Next.js with SSR
  → BeautifulSoup might still work!
```

---

## 🍪 Cookies and Sessions

### What is a Cookie?

A small piece of data the server tells your browser to remember.

```
Server response:    Set-Cookie: session_id=abc123
Browser stores it:  cookie saved
Future requests:    automatically includes session_id=abc123
```

### Why Cookies Matter for Scraping

```
LOGGED-OUT request:  basic content visible
LOGGED-IN request:   personalized/private content visible
                     (because session cookie identifies you)
```

If you need to scrape behind a login:

```python
session = requests.Session()
session.post(login_url, data={"user": "x", "pass": "y"})  # logs in
session.get(private_url)  # session cookie auto-included
```

---

## 🔍 The DevTools Network Tab — Your X-Ray Vision

This is the #1 tool for understanding any website.

### What to Inspect

```
Open: F12 → Network tab → Reload page

Each row = one HTTP request the browser made

Important columns:
  Name        →  the URL/file
  Status      →  HTTP status code
  Type        →  document, script, image, fetch, xhr
  Size        →  bytes downloaded
  Time        →  how long it took
```

### Useful Filters

```
All       →  every request
Doc       →  HTML pages only
Fetch/XHR →  AJAX/API calls (THE GOLD MINE for dynamic sites)
JS        →  JavaScript files
CSS       →  Stylesheets
Img       →  Images
```

### What I Use It For

```
1. Understanding site architecture (static vs dynamic)
2. Finding hidden APIs (filter Fetch/XHR)
3. Debugging failed requests (check status codes)
4. Reverse-engineering data flow (what calls what)
5. Inspecting headers/cookies
```

---

## 💡 Real-World Scraping Decision Framework

When given a URL to scrape, ask in order:

```
1. Is the content in the HTML response?
   YES → use requests + BeautifulSoup ✓
   NO  → continue

2. Is there a hidden API I can call?
   YES → call API directly (cleanest, fastest) ✓
   NO  → continue

3. Do I need real JavaScript execution?
   YES → use Playwright or Selenium
   
4. Is there bot detection?
   YES → add browser headers, use proxies, slow down
```

---

## 🛡️ Ethical Scraping Rules

```
✓ Check robots.txt    → site's official scraping rules
✓ Read Terms of Service
✓ Respect rate limits  → don't hammer servers
✓ Identify yourself    → User-Agent with contact info
✓ Don't scrape private data
✓ Don't resell scraped copyrighted content
✓ Cache data           → don't re-fetch unnecessarily
```

To check a site's rules:
```
https://example.com/robots.txt
```

---

## 🎓 Interview-Ready Knowledge

I should be able to confidently discuss:

- ✅ Client-server architecture
- ✅ HTTP methods and what each does
- ✅ Status codes and their categories (2xx, 4xx, 5xx)
- ✅ Headers and User-Agent
- ✅ Bot detection mechanisms
- ✅ Static vs JavaScript-rendered websites
- ✅ Why DevTools Network tab is essential
- ✅ When to use direct API vs scraping
- ✅ Ethical scraping principles

---

## 🚀 The Senior Mindset

```
Junior     →  "Let me write a scraper"
Senior     →  "Let me first FETCH the page and INSPECT what we got.
              Static or dynamic? Hidden API? Bot detection?
              THEN I'll write the right kind of scraper."
```

**Investigation before code. Always.**

---

## Related

- [Environment Variables](environment-variables.md) — for API keys
- [Defensive Programming](defensive-programming.md) — handling failures
- [Fail Fast Pattern](fail-fast-pattern.md) — validating responses