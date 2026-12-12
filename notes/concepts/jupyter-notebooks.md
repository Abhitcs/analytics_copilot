# Jupyter Notebooks — Survival Guide

> Everything I learned about working with Jupyter notebooks in Cursor.
> Reference this when notebooks act weird or you need shortcuts.

---

## 🎯 What a Notebook Actually Is

> A notebook is an **interactive Python session** with cells you can re-run
> in any order, plus markdown for documentation between code.

It's NOT a regular Python file. Two key differences:

```
.py file              .ipynb file (notebook)
────────              ──────────────────────
Runs top-to-bottom     Run cells in ANY order
One output at end      Each cell shows its own output
Just code              Code + markdown + outputs
Saved as text          Saved as JSON
```

This flexibility is powerful but creates unique quirks.

---

## 🔧 The Kernel — The Notebook's Brain

A **kernel** is the running Python process that executes your cells.

```
You write code in cells
   ↓
Kernel runs the code
   ↓
Kernel sends output back to display
   ↓
Kernel REMEMBERS variables for next cells
```

**Critical concept:** Variables stay in memory across cells. If you define
`x = 5` in Cell 3, it's still `x = 5` in Cell 7.

### The Right Kernel Matters

For our project, you ALWAYS want:

```
.venv (Python 3.12.12)
```

This is your project's virtual environment with all packages installed.

**NOT the system Python** — it has no packages and imports will fail.

### How to Select Kernel in Cursor

```
Top right of notebook → click kernel name → pick .venv option
```

---

## 🆘 The #1 Notebook Survival Skill — Restart the Kernel

> When in doubt, restart the kernel. This fixes 80% of weird notebook problems.

### When to Restart

```
Symptoms that mean "restart the kernel":
  ✓ Imports hang for more than 30 seconds
  ✓ Code that worked before suddenly fails
  ✓ Module changes aren't being picked up
  ✓ Mysterious errors appearing
  ✓ Variables holding stale values
  ✓ Memory usage climbing too high
```

### Method 1 — Restart Button (Easiest)

At the top of your notebook, look for the **🔄 Restart** button (curved arrow icon).

```
1. Click Restart
2. Confirm "Yes, restart"
3. Wait 5 seconds for kernel to come back up
4. Re-run cells as needed
```

### Method 2 — Command Palette

If you don't see the button:

```
1. Press Ctrl + Shift + P
2. Type: Jupyter: Restart Kernel
3. Press Enter
4. Confirm restart
```

### Method 3 — Nuclear Option

If restart doesn't help:

```
1. Close the notebook tab completely
2. Reopen the notebook file
3. Re-select kernel: .venv (Python 3.12.12)
4. Try cells again
```

### Why Restart Fixes Things

```
The kernel accumulates state over time:
  - Cached module imports
  - Variable values
  - Library connections
  - Memory allocations

Restart = fresh Python process = clean slate
```

Senior engineers default to this fix BEFORE deep debugging.

---

## 📝 Cell Types — Markdown vs Code

Notebooks have two cell types — using the wrong one is a common confusion.

### Code Cells

```
What:     Cells where you write Python
Symbol:   [number] indicator on left  
Runs:     When you press Shift+Enter
Errors:   If Python syntax is wrong
```

### Markdown Cells

```
What:     Cells for text, headers, formatting
Symbol:   No number indicator
Renders:  When you press Shift+Enter
Errors:   None — it's just formatted text
```

### Common Trap — Writing Markdown in a Code Cell

```python
## My Project              ← Python sees ## as comment, OK
The summarize() function   ← SYNTAX ERROR!
accepts custom prompts.
```

You'll see: `SyntaxError: unterminated string literal`

**The fix:** Convert the cell to Markdown (see shortcuts below).

### How to Tell Them Apart

```
Code cell rendered:
  ┌─────────────────────────────┐
  │ [3] >  print("hello")        │
  └─────────────────────────────┘
            ↑ gray code background

Markdown cell rendered:  
  ## My Project                  ← styled text
                                   no background, no [number]
```

---

## ⌨️ Essential Keyboard Shortcuts

These will speed up your work 5x. Two modes:

### Command Mode (press Esc first)

You'll see a **blue border** around the cell — you're in command mode.

```
M      →  change cell to Markdown
Y      →  change cell to coDe (Python)
A      →  add cell Above current
B      →  add cell Below current
D, D   →  Delete cell (press D twice quickly)
Z      →  undo last cell deletion
C      →  Copy cell
V      →  paste cell (V for paste, mnemonic: Velocity?)
X      →  cut cell
Shift+M → Merge cell with cell below
```

### Edit Mode (default when typing in cell)

You'll see a **green border** — you're editing the cell content.

```
Shift + Enter   →  run cell, move to next
Ctrl + Enter    →  run cell, STAY on it
Alt + Enter     →  run cell, insert new cell below

Esc             →  exit edit mode (switch to command mode)
Tab             →  autocomplete (super useful!)
Shift + Tab     →  show docstring of function under cursor
```

### The Lifesaver — Quick Conversion

When you accidentally write markdown in a code cell:

```
1. Press Esc      →  exits edit mode
2. Press M        →  converts to markdown
3. Press Enter    →  enter edit mode to fix content
4. Shift + Enter  →  render
```

4 keystrokes. Memorize this — you'll use it constantly.

---

## 🎬 Common Notebook Workflows

### Workflow 1 — Adding Cells

```
Option A — Click + Code or + Markdown buttons at top
Option B — Press Esc, then A (above) or B (below)
```

### Workflow 2 — Running Cells

```
Shift + Enter        →  run THIS cell, move to next
Ctrl + Enter         →  run THIS cell, stay here
Run > Run All        →  run EVERY cell top to bottom
Run > Run All Above  →  run cells before the current one
Run > Run All Below  →  run cells from current downward
```

### Workflow 3 — Inspecting Output

After running a cell, you see output below it. Output types:

```
Print statements        →  shown as plain text
Last expression value   →  shown automatically (no print needed)
Plots/images            →  rendered inline
Errors                  →  red traceback
```

Example:
```python
x = 5         # no output (assignment doesn't display)
x             # output: 5 (last expression auto-displays)
print(x * 2)  # output: 10
```

---

## ⚠️ Notebook Gotchas (Save Time!)

### Gotcha 1 — Out-of-Order Execution

You can run cells in any order. Variables persist. This causes confusion:

```
Run Cell 3:  x = 5
Run Cell 5:  print(x)        → prints 5
Run Cell 3 again: x = 10
Run Cell 5: print(x)         → prints 10

You forget you ran Cell 3 again. Now Cell 5 mysteriously shows different output.
```

**Fix:** Periodically restart kernel and Run All to verify everything works
top to bottom.

### Gotcha 2 — Stale Module Imports

If you edit `src/scraper.py`, then re-run a cell that uses it:

```python
from src.scraper import fetch_website   # uses CACHED old version!
```

The notebook caches imports. Your changes won't be seen.

**Fix:** Restart kernel after editing modules. Or use `autoreload`:

```python
# Add this at the top of your notebook (ONCE)
%load_ext autoreload
%autoreload 2
```

Now changes to `.py` files are auto-detected. **Pro tip!**

### Gotcha 3 — Saving Doesn't Mean Saved Output

```
Ctrl + S saves the notebook file
But outputs only save if cells were RUN before saving
```

If you change code and save without running, the OLD outputs are still in
the file. Always run before saving important state.

### Gotcha 4 — Forgetting to Save Variables

If you spent 5 minutes building a complex dictionary in memory:

```python
big_data = build_huge_thing()  # took 5 minutes
```

If you restart the kernel, `big_data` is GONE. Have to rebuild.

**Fix:** Save important state to disk if it took time to build:

```python
import json
with open("cache.json", "w") as f:
    json.dump(big_data, f)
```

---

## 🛠️ Cursor-Specific Notebook Features

### IntelliSense / Autocomplete

```
Type a few letters → Tab          →  see suggestions
Inside a function → Shift+Tab     →  see docstring
```

### Variable Inspector

Some Cursor versions have a "Variables" panel that shows current values
of all variables in memory. Useful for debugging.

### Run Cell vs Run All

```
Run This Cell    →  fast, just this one
Run All          →  reproduces entire notebook from scratch
Run All Above    →  set up state for current cell
```

### Cell Numbers in Brackets

```
[1]  →  this cell ran 1st
[15] →  this cell ran 15th
[*]  →  this cell is RUNNING right now
[ ]  →  this cell has never run (or was cleared)
```

The numbers show **execution order**, not file order. Useful for spotting
out-of-order execution.

---

## 🔍 Reading Error Messages in Notebooks

### Error Output Structure

```python
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
Cell In[5], line 3                       ← the cell + line
      1 def summarize(text):
      2     # No type check
----> 3     return client.summarize(text)
      4 
      5 summarize(123)                    ← arrow shows current location

TypeError: text must be str, got int     ← the actual error
```

### What to Look At

```
Last line of error      →  the ACTUAL error message  
"Cell In[N], line X"    →  WHERE the error happened
Arrow "---->"           →  which line specifically
```

### Common Errors and Fixes

```
ModuleNotFoundError       →  wrong kernel OR missing pip install
NameError                  →  forgot to define a variable (or ran cells out of order)
TypeError                  →  passing wrong type to function
ValueError                 →  passing wrong value to function
SyntaxError                →  Python can't parse your code
                              (often: markdown in code cell)
```

---

## 🎓 Notebook Best Practices

### 1. Clear Structure

```
✓ Markdown cells explain WHAT each section does
✓ Code cells have ONE clear purpose
✓ Don't write 50 lines in one cell
```

### 2. Linear Storytelling

```
Cell 1: Setup / imports
Cell 2: Load data
Cell 3: Transform data
Cell 4: Analyze
Cell 5: Visualize

Run Top → Bottom should always work.
```

### 3. Periodic Health Check

Once a session:
```
1. Restart kernel
2. Run All
3. Confirm everything still works
4. Save
```

This catches bugs introduced by out-of-order execution.

### 4. Don't Commit Output for Big Notebooks

If output is huge (images, lots of data), consider clearing before commit:
```
Cell menu → Clear All Output → save → commit
```

Smaller diffs, cleaner Git history. (For learning portfolio notebooks
with small outputs — keeping outputs is fine and shows what runs.)

---

## ⚡ Quick Cheat Sheet

```bash
# Kernel management
Restart kernel          →  click 🔄 button (fixes 80% of issues!)
Select kernel           →  top right of notebook

# Adding cells  
+ Code button           →  add Python cell
+ Markdown button       →  add text cell
Esc + A                 →  add cell above
Esc + B                 →  add cell below

# Cell type conversion
Esc + M                 →  convert to Markdown
Esc + Y                 →  convert to Code

# Running cells
Shift + Enter           →  run + move to next
Ctrl + Enter            →  run + stay
Run All                 →  run entire notebook

# Deletion  
Esc + D, D              →  delete cell
Esc + Z                 →  undo delete

# Auto-reload modules (add to top cell)
%load_ext autoreload
%autoreload 2
```

---

## 🚀 The Senior Mindset

```
Junior:   "Notebook is broken! Code worked yesterday!"
Senior:   "Let me restart the kernel and try again."
          (works 80% of the time)
          
Junior:   "I'll just keep running cells until it works"
Senior:   "I'll periodically Restart + Run All to verify 
           my notebook is reproducible from scratch."

Junior:   "Why is this variable wrong?"
Senior:   "I probably ran cells out of order. 
           Let me check the [N] execution numbers."
```

**A good notebook tells a story when run top to bottom.**

---

## Related

- [Python Idioms](python-idioms.md) — Python patterns used inside cells
- [Modular Code](modular-code.md) — extracting cell logic into .py modules