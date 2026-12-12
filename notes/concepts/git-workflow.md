# Git & GitHub Workflow

> Everything I learned about version control. The complete reference for
> daily Git work — from setup to professional workflows.

---

## 🎯 What Git Actually Is

> Git is a **time machine** for your code.

Every time you "commit", you take a snapshot. You can travel back to any
snapshot, compare versions, or branch off into parallel timelines.

```
Without Git:
  - Lose 3 hours of work? Gone forever
  - Want to try an idea? Better make a backup copy first
  - Bug appeared? "When did this break?" — no idea

With Git:
  - Every commit is a recoverable point
  - Try anything in a branch, throw it away if bad
  - Bug appeared? "git bisect" finds the exact commit
```

---

## 🏗️ Git vs GitHub — Different Things!

```
GIT                              GITHUB
───                              ──────
The tool                         A website that hosts Git repos
Lives on YOUR computer           Lives in the cloud
Tracks file changes              Adds collaboration features
Free forever                     Free + paid plans
```

You can use Git without GitHub. GitHub is just a popular place to
store your Git repos and collaborate.

---

## 🚀 One-Time Setup Commands

### Configure Your Identity

Git needs to know who you are. Done **once per computer**:

```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

The `--global` flag means "use this for ALL projects on this computer".

### Verify or View Your Settings

```bash
git config --global user.name              # see your name
git config --global user.email             # see your email
git config --global --list                 # see ALL settings
```

### Fix Windows Line Ending Warnings

```bash
git config --global core.autocrlf true
```

This handles the difference between Windows (CRLF) and Linux/Mac (LF)
line endings automatically.

---

## 📁 Starting a New Project

### Method 1 — UV does it for you (recommended)

```bash
uv init my-project
cd my-project
# Git is already initialized!
```

### Method 2 — Manual

```bash
mkdir my-project
cd my-project
git init
```

`git init` creates a hidden `.git/` folder that tracks all history.

---

## 🛡️ The .gitignore File — CRITICAL

> Tells Git which files to NEVER track.

### Why It Matters

```
WITHOUT .gitignore:
  git add .  →  adds .env (with API keys!) → push → key leaked → $$$
  git add .  →  adds .venv (huge!) → repo bloated to 500MB

WITH .gitignore:
  git add .  →  skips .env, .venv automatically → safe ✓
```

### Standard Python .gitignore

```
# Python virtual environment
.venv/
__pycache__/
*.py[oc]

# Secrets - NEVER commit these!
.env
.env.local
*.key

# Jupyter
.ipynb_checkpoints/

# OS files
.DS_Store
Thumbs.db

# IDE
.vscode/
.idea/

# Backup/draft notebooks
*_DRAFT.ipynb
```

### Verify .gitignore Is Working

```bash
git check-ignore -v .env
```

Output should be:
```
.gitignore:9:.env    .env
```

This means: "Line 9 of .gitignore is ignoring .env" ✓

If output is EMPTY → .env is NOT ignored → DANGER!

### ⚠️ Important Gotcha — .gitignore Doesn't Affect Already-Tracked Files

This trips up EVERY developer once. The rule:

```
.gitignore ONLY ignores UNTRACKED files.
If a file is already staged or committed, .gitignore is too late.
```

#### The Problem

```bash
git add .                       # accidentally added DRAFT.ipynb
# Now you realize you don't want DRAFT in Git

# Adding to .gitignore now does NOTHING — file is already tracked
```

#### The Fix — Two Steps

```bash
# Step 1: Unstage the file (or untrack if already committed)
git restore --staged DRAFT.ipynb        # if just staged
# OR
git rm --cached DRAFT.ipynb             # if already committed

# Step 2: NOW add to .gitignore
echo "DRAFT.ipynb" >> .gitignore

# Step 3: Verify
git status                              # file should no longer appear
```

After this, `.gitignore` works as expected for future operations.

---

## 📸 The Daily Workflow — 3 Commands You'll Use Forever

```bash
git add .                       # stage all changes
git commit -m "what I did"      # save snapshot with description
git push                        # upload to GitHub
```

That's 90% of daily Git work. Memorize these three.

### The Mental Model

```
git add     →  pack your bags
git commit  →  label the box ("vacation 2024")
git push    →  ship it to the warehouse (GitHub)
```

---

## 🔍 Checking Status — Your Best Friend

### git status — "What's going on?"

Run this OFTEN. Like, every few minutes.

```bash
git status
```

Possible outputs:

```
"nothing to commit, working tree clean"
   → All saved and pushed. Perfect state.

"Untracked files:"
   → New files Git doesn't know about yet.
   → Run: git add .

"Changes not staged for commit:"
   → Modified files that aren't staged yet.
   → Run: git add .

"Changes to be committed:"
   → Staged files ready to commit.
   → Run: git commit -m "message"

"Your branch is ahead of 'origin/main' by 2 commits"
   → You have local commits that aren't on GitHub.
   → Run: git push
```

---

## ✍️ Writing Good Commit Messages

### The Pattern

```
Short summary line (50 chars max)
[blank line]
Detailed description:
- Bullet point of what changed
- Another change
- Why this matters
```

### Good Examples

```
✓ "Add user authentication with email validation"
✓ "Fix bug where login page crashed on empty password"
✓ "Refactor scraper.py to use type hints"
```

### Bad Examples

```
✗ "stuff"
✗ "fix"
✗ "asdfasdf"
✗ "WIP"
```

### The Multi-Line Format

```bash
git commit -m "Refactor to modular code

- Created src/ folder structure
- Moved scraping logic to scraper.py
- Added comprehensive type hints"
```

In PowerShell, you can press Enter after the opening quote to write
multiple lines. Just close with another quote when done.

### The Editor Method (Easier for Long Messages)

```bash
git commit                    # no -m flag
```

Opens your default editor — write multi-line message comfortably.

---

## 🎯 Atomic Commits — One Commit, One Change

> **Each commit should represent ONE logical change.**

This is one of the most important Git principles for clean history.

### Bad — Mixed Commit

```
"Build parser.py + summarizer.py + update notes + fix typo"
```

What was this commit about? Code? Docs? Bug fix? **Unclear.**

### Good — Atomic Commits

```
commit 1: "Build parser.py and summarizer.py modules"
commit 2: "Expand defensive programming note with failure scenarios"  
commit 3: "Fix typo in README"
```

Each commit has ONE clear purpose. Clean. Reversible. Reviewable.

### Why This Matters

Imagine a bug appears 6 months from now in `parser.py`.

```
WITH atomic commits:
  git log → see "Build parser.py" commit
  → check ONLY those changes
  → find bug in 5 minutes
  
WITHOUT atomic commits:
  git log → see "Build parser + summarizer + update notes + refactor"
  → must dig through ALL changes
  → take 30 minutes to find
```

**Future-you will thank present-you.**

### The Mental Test

Before committing, ask:

> "Can I describe this commit in one short sentence WITHOUT using 'and'?"

If you need "and" → split it into multiple commits.

```
"Build parser.py and update notes"    ❌ uses "and"
"Build parser.py"                     ✓ one job
"Update defensive programming note"   ✓ one job
```

---

## 📜 Viewing History

### See Commit History

```bash
git log                          # full history
git log --oneline                # one line per commit (cleaner)
git log -5                       # last 5 commits
git log --oneline --graph        # visual branch tree
```

Output of `git log --oneline`:
```
def5678 (HEAD -> main) Refactor to modular code
abc1234 Initial project setup
```

That `def5678` is the **commit hash** — a unique fingerprint.

### Pretty Format (My Favorite)

```bash
git log --pretty=format:"%h - %an, %ar : %s"
```

Output:
```
def5678 - Your Name, 2 days ago : Refactor to modular code
abc1234 - Your Name, 1 week ago : Initial project setup
```

### See What Changed in a File

```bash
git diff                         # all unstaged changes
git diff filename.py             # changes in specific file
git diff --staged                # what's staged for next commit
```

### 📌 Pager Tip — Press `q` to Exit

When `git diff` or `git log` shows a lot of output, your terminal enters
"pager mode" — a scrollable viewer.

```
What you see at bottom:  :  (colon)
What it means:           "press a key to scroll or quit"
```

Useful keys:
```
SPACE    →  scroll down one page
ENTER    →  scroll down one line  
q        →  QUIT (most important!)

---

### Bypassing the Pager — --no-pager

Pressing `q` exits the pager, but sometimes you just want the output printed
straight to the terminal without paging at all — especially for short diffs
or logs, and especially inside an editor's embedded terminal (like Cursor's)
where the pager can behave oddly.

```bash
git --no-pager diff pyproject.toml    # print the diff, no pager, no q needed
git --no-pager log --oneline -5       # print the log directly
```

The `--no-pager` flag goes right after `git`, before the subcommand.

When to use which:

```
Long output you want to scroll   →  normal git diff / git log, press q to exit
Short output you just want to see →  git --no-pager diff ... (no q dance)
Embedded terminal acting weird    →  git --no-pager ... (avoids pager quirks)
```

Note: empty output from `git diff` (nothing appears, straight back to the
prompt) does NOT mean the pager ate it — it means there are no *unstaged*
changes to show. If a file shows as modified in `git status` but `git diff`
is empty, the change is probably already **staged** — use `git diff --staged`
to see staged changes.

/text    →  search forward for "text"
```

**Memorize `q`** — without it you'll feel stuck in the diff forever.

### Forensic Search (Verify Sensitive Files Never Committed)

```bash
git log --all --full-history -- .env
```

Empty output → `.env` was NEVER tracked. Your secrets are safe!

---

## 🔎 Searching Your Code with git grep

> `git grep` searches the text of your tracked files. Faster and more
> focused than clicking through files — and it respects `.gitignore`, so it
> won't waste time searching `.venv/` or `__pycache__/`.

### Basic Usage

```bash
git grep "text to find"                 # search all tracked files
git grep -n "text to find"              # -n = show line numbers
git grep -i "text to find"              # -i = case-insensitive
git grep -n -i "text" path/to/file.md   # search one specific file
```

### Why It Beats Ctrl+F

```
Ctrl+F in editor  →  searches ONE open file, one at a time
git grep          →  searches your WHOLE repo at once, with line numbers,
                     skipping ignored files (.venv, __pycache__, etc.)
```

### Real Example — Catching Renames

When renaming something (e.g. swapping a provider "Claude" → "Ollama"), a
naive search for the word misses connected references that don't contain it.

```bash
# Searching the LABEL only finds one spot:
git grep -n -i claude docs/architecture.md
  → docs/architecture.md:68:  CLA["Claude"]

# Searching the ID finds ALL connected references:
git grep -n CLA docs/architecture.md
  → docs/architecture.md:68:  CLA["Claude"]
  → docs/architecture.md:74:  LC --> CLA
  → docs/architecture.md:86:  class OAI,GEM,CLA provider;
```

Lesson: when renaming, search for the **identifier** (the thing code refers
to), not just the human-readable label. The label appears once; the
identifier appears everywhere it's wired up. Miss one and you get a broken
reference (an arrow pointing at a node that no longer exists, a call to a
function that was renamed, etc.).

### Verify a Rename Is Complete

After renaming, re-run the search — an EMPTY result means you got them all:

```bash
git grep -n CLA docs/architecture.md
  → (no output) = clean, every reference updated
```

Empty output as confirmation is a useful pattern: "prove the old name is
gone" rather than "hope I caught them all."

### Handy Variants

```bash
git grep -n "def summarize"             # find where a function is defined
git grep -n "import requests"           # find everywhere a library is used
git grep -c "TODO"                      # -c = count matches per file
git grep -l "OPENAI_API_KEY"            # -l = list only filenames, not lines
```

### Quick Reference

```
git grep -n "text"          search all tracked files, with line numbers
git grep -i "text"          case-insensitive
git grep -l "text"          list matching filenames only
git grep -c "text"          count matches per file
git grep -n "text" file     search one file

When renaming: search the IDENTIFIER, not the label. Re-run to confirm
the old name returns EMPTY.
```
---

## ⏪ Undoing Things — Git's Time Machine Powers

### Discard Uncommitted Changes to a File

```bash
git checkout filename.py         # restore one file to last commit
git checkout .                   # restore everything (CAREFUL!)
```

Use this when you have **unwanted modifications** to a file you haven't
staged yet, and want to throw them away.

**Real-world example:**
```bash
# Accidentally edited a file you didn't mean to
git diff broken_file.md          # see what changed
git checkout broken_file.md      # undo all changes to it
```

### Unstage a Staged File (After git add)

```bash
git restore --staged filename.py    # remove from staging area
git reset filename.py               # same thing, older syntax
git reset                           # unstage everything
```

Use this when you ran `git add` but realize you didn't want THAT file in
the next commit. The file's changes are preserved — it's just no longer
queued for commit.

**Real-world example:**
```bash
git add .                                    # staged everything
git status                                   # oh no, DRAFT file got staged!
git restore --staged DRAFT.ipynb             # unstage it
git status                                   # DRAFT now in "untracked"
```

### Quick Reference — checkout vs restore

```
git checkout file       →  throw away the changes
git restore --staged    →  unstage but keep the changes
```

Both are common operations during refactoring.

### Edit the Last Commit Message

```bash
git commit --amend -m "new message"
```

⚠️ Only do this BEFORE pushing!

### Undo the Last Commit (Keep Changes)

```bash
git reset --soft HEAD~1
```

Commit is gone but your file changes remain.

### Undo the Last Commit (Discard Everything)

```bash
git reset --hard HEAD~1
```

⚠️ DESTRUCTIVE — files are gone forever!

---

## 🔧 Amending Commits — Editing Recent History

> Need to fix a commit message you just made? Use `--amend`.

### Amend the Last Commit Message

```bash
git commit --amend -m "new improved message"
```

### Amend AND Add More Files

```bash
git add forgotten-file.py
git commit --amend -m "same or new message"
```

### Amend Without Editing Message (just adding files)

```bash
git add forgotten-file.py
git commit --amend --no-edit
```

### What --amend Actually Does

```
Before:
  Last commit: "Build parser.py" (short message)

After --amend:
  Last commit: "Build parser.py and summarizer.py modules
                
                - Implement extract_text/title/links
                - Apply 3-layer fail-fast pattern
                - All tested in notebook"
                
                ↑ SAME commit, REWRITTEN message
```

**`--amend` doesn't create a new commit — it rewrites the existing one.**

### ⚠️ The Golden Rule of --amend

```
✓ SAFE:      amend BEFORE pushing
❌ RISKY:    amend AFTER pushing (requires force-push)
```

Why? Because `--amend` creates a NEW commit hash. If GitHub already has the
old one, the histories disagree.

---

## 🚨 Force Pushing — When and When NOT

Sometimes you need to overwrite GitHub with your local history.
This is called **force pushing**.

### The Two Force-Push Commands

```bash
git push --force               # OVERWRITE no matter what (risky)
git push --force-with-lease    # OVERWRITE only if safe (preferred!)
```

### --force-with-lease Explained

```
--force-with-lease checks first:
  "Has anyone else pushed since I last fetched?"
  
  No  →  Proceed with force-push  ✓
  Yes →  REFUSE to overwrite their work
```

This protects you from accidentally erasing someone else's commits.

### When Force-Push Is Safe vs Dangerous

```
SAFE situations:
  ✓ Solo learning project (only you)
  ✓ Your personal feature branch (before merging)
  ✓ Just amended a commit before others pulled it
  
DANGEROUS situations:
  ⚠️ Shared development branch (ask team first!)
  ❌ main/master branch on team project
  ❌ Open-source repo main branches
  ❌ Production deployment branches
```

### The Professional Rule

```
Solo project       →  --force-with-lease is fine
Team's main branch →  NEVER force-push. Use git revert instead.
```

### The Alternative — Just Make a New Commit

If you don't want to force-push (e.g., on a team branch), just commit again:

```bash
git commit --allow-empty -m "Improved description: previous commit
added parser.py and summarizer.py modules with full test coverage"
```

Uglier (extra commit) but **completely safe**. Use this on shared branches.

---

## 🌳 Branches — The Real Power of Git

> A branch is a **parallel timeline** of your code.

### Why Branches Exist

```
Without branches:
  Working on Feature A
  Boss: "URGENT! Fix this bug!"
  But your Feature A is half-done... mess!

With branches:
  Working on Feature A on branch "feature-a"
  Boss: "URGENT! Fix this bug!"
  Switch to a NEW branch "fix-bug"
  Fix it, push it
  Switch back to "feature-a", continue exactly where you left off
```

### Common Branch Names

```
main      →  the official, working code (used to be called "master")
feature-x →  a new feature being built
bugfix-y  →  fixing a specific issue
develop   →  staging/integration branch
hotfix    →  urgent production fix
```

### Branch Commands

```bash
git branch                        # list branches, * shows current
git branch new-feature            # create a new branch
git checkout new-feature          # switch to it
git checkout -b new-feature       # create AND switch in one command

git branch -m old-name new-name   # rename branch
git branch -d branch-name         # delete (safe — checks if merged)
git branch -D branch-name         # force delete
```

### main vs master

```
Old convention:  master
New convention:  main  (since 2020, more inclusive language)

To rename:
  git branch -m master main
```

---

## ☁️ Remote Repositories (GitHub Connection)

### What "remote" means

```
LOCAL                    REMOTE
─────                    ──────
Your laptop              GitHub.com
Your .git/ folder        Their .git folder
```

### Connecting Local to Remote

```bash
git remote add origin https://github.com/username/repo.git
```

`origin` = nickname for the remote. Convention, not required.

### Checking Remotes

```bash
git remote -v
```

Shows:
```
origin  https://github.com/user/repo.git (fetch)
origin  https://github.com/user/repo.git (push)
```

### First Push

```bash
git push -u origin main
```

The `-u` (or `--set-upstream`) tells Git "remember this connection".
After this, just `git push` works.

---


## 🔑 GitHub Authentication — Personal Access Tokens (PATs)

> GitHub stopped accepting account passwords for Git operations in 2021.
> You authenticate with a **Personal Access Token (PAT)** instead.

### The Symptom

```
remote: Invalid username or token. Password authentication is not supported.
fatal: Authentication failed for 'https://github.com/...'
```

This means: no token, or an expired/wrong token. (NOT a problem with your code.)

### Two Token Types

```
Classic tokens       →  simpler, broad scope (works, less granular)
Fine-grained tokens  →  scoped to specific repos + specific permissions ✓
```

Fine-grained is the secure, modern choice — use it.

### Creating a Fine-Grained Token

At https://github.com/settings/tokens :

```
1. Token name        →  something descriptive (e.g. "work-laptop-v1")
2. Expiration        →  set a real expiry (90 days is sensible)
                        — expiring tokens are a security feature
3. Repository access →  "Only select repositories" → pick your repo
                        (scopes the token to ONE repo = small blast radius)
4. Repository permissions:
     - Contents  →  Read and write   ← THE ONE THAT MATTERS for push/pull
     - Metadata  →  Read-only        ← auto-set, mandatory
   Leave everything else at "No access" (least privilege)
5. Generate token → COPY IT IMMEDIATELY (shown only once!)
```

### Using the Token

```bash
git push
```
```
Username: your-github-username
Password: [paste the TOKEN — not your GitHub password]
```

Windows Git Credential Manager stores it, so you're only asked once.

---

### 🚨 Two Errors and What They Mean

These look similar but mean OPPOSITE things — knowing the difference saves time.

```
"Password authentication is not supported" / "Invalid username or token"
   → AUTHENTICATION failed
   → Token missing, expired, or wrong
   → Fix: create/supply a valid token

"Write access to repository not granted" / error 403
   → AUTHORIZATION failed (token IS valid, but lacks permission)
   → Token works but doesn't have write access to THIS repo
   → Fix: check Contents = "Read and write" AND the repo is selected
```

**Auth vs authz:** authentication = "who are you?" (is the token valid).
Authorization = "what are you allowed to do?" (does it have write access).
The 403 means you got past "who are you" but failed "are you allowed."

---

### 🔧 The Stale Credential Trap (Common!)

If you create a new token but `git push` STILL fails with the old error,
Windows is silently reusing the OLD cached token.

**Fix — clear the cached credential:**

```
1. Open Windows Credential Manager (search in Start menu)
2. Click "Windows Credentials"
3. Under "Generic Credentials", find: git:https://github.com
4. Click it → Remove
5. Run git push again → it prompts fresh for username + token
```

This forces Git to ask for (and store) the NEW token.

---

### 🔐 Treat a PAT Like a Password

```
✓ A PAT is a secret — same as the keys in your .env
✓ Never paste it into code
✓ Never commit it
✓ If it leaks → revoke immediately on the tokens page
✓ Scope it (one repo, minimum permissions) to limit damage if leaked
```

This is the **principle of least privilege**: grant only the access actually
needed, nothing more. A token scoped to one repo with only Contents access
can do far less damage than an all-repos admin token if it ends up in the
wrong place.

---

### Quick Reference

```
Symptom                                      Cause / Fix
───────                                      ───────────
"Password auth not supported"                Need a token (auth)
"Invalid username or token"                  Token expired/wrong (auth)
"Write access not granted" / 403             Token lacks write perm (authz)
New token but same old error                 Stale cached credential —
                                             clear it in Credential Manager
```
---

## 🔄 Pulling Changes from GitHub

When working with others (or on multiple machines):

```bash
git pull                         # download + merge their changes
git fetch                        # download but don't merge yet
```

`pull` = `fetch` + `merge` in one step.

---

## 🍴 Forking and Cloning

### Cloning — Download Someone's Repo

```bash
git clone https://github.com/user/repo.git
cd repo
```

You get a complete copy with full history.

### Forking — Make YOUR Copy on GitHub

Click "Fork" button on GitHub → you get a copy under your account.
Useful for contributing to others' projects without write access.

---

## 🎯 The Professional Workflow

The standard FAANG workflow:

```
1. Pull latest main         git pull origin main
2. Create feature branch    git checkout -b feature-x
3. Make changes             (write code)
4. Stage and commit         git add . && git commit -m "..."
5. Push the branch          git push -u origin feature-x
6. Open Pull Request        (on GitHub)
7. Code review              (teammates comment)
8. Merge to main            (after approval)
9. Delete the branch        git branch -d feature-x
```

For solo work, you can skip the branch + PR steps and commit directly to main.

---

## 🛡️ Safety Habits — DO NOT SKIP

### Habit 1 — git status Religiously

Run before EVERY commit:

```bash
git status
```

Confirm the staged files match your intent.

### Habit 2 — Verify Sensitive Files Are Ignored

Before first commit:

```bash
git check-ignore -v .env
```

If empty → fix .gitignore BEFORE committing.

### Habit 3 — Never Force-Push to Shared Branches

```bash
git push --force          # ❌ NEVER on shared branches!
```

This rewrites history. If others have pulled, you break their work.
Only force-push to YOUR feature branch (not main).

### Habit 4 — Commit Often, Push Often

```
Bad:  10 commits saved up locally, lose laptop, lose work
Good: Push every couple of hours, work is always backed up
```

### Habit 5 — Check git status BEFORE git add .

Before running `git add .`, run `git status` to see what will be staged.
This catches surprises like DRAFT files, generated files, or accidental
edits to unrelated files.

---

## 🚨 Common Errors and Fixes

### "Your branch is behind 'origin/main'"

GitHub has changes you don't have yet.

```bash
git pull
```

### "Updates were rejected because the remote contains work that you do not have"

Same issue — pull first.

```bash
git pull
git push
```

### "Please tell me who you are"

Identity not configured. Run:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### "fatal: not a git repository"

You're not in a Git folder. Either:
- `cd` into a Git project folder
- Run `git init` to initialize this folder

### Accidentally Committed .env

```bash
git rm --cached .env             # untrack but keep on disk
echo ".env" >> .gitignore        # add to gitignore
git commit -m "Remove .env from tracking"
git push
```

⚠️ But the key is in HISTORY now. **Rotate the API key immediately!**

### Accidentally Staged a File You Don't Want

```bash
git status                            # confirm what's staged
git restore --staged unwanted-file    # unstage it
git status                            # confirm it's no longer staged
```

The file's changes are preserved — just not staged for the next commit.

### .gitignore Not Working on a File

Usually because the file is already tracked. See the
"Important Gotcha — .gitignore Doesn't Affect Already-Tracked Files"
section above.

---

## 📚 Real-World Engineering Stories

### The GitLab Database Disaster (2017)

A senior engineer accidentally `rm -rf` the production database. With
force-push and bad backups, they lost **6 hours of customer data**.

The lesson: **Always pause before destructive operations.**

### The "Force Push to Main" Incident (every company, every month)

Junior engineer force-pushes to main. Three teammates' work disappears.
Senior engineer spends weekend recovering from reflog.

**Build the habit early:** for shared branches, NEVER force-push.

---

## 🎓 Interview-Ready Knowledge

I should be able to confidently discuss:

- ✅ Difference between Git and GitHub
- ✅ git init / add / commit / push / pull workflow
- ✅ What .gitignore does and why it's critical
- ✅ The "already tracked" gitignore gotcha and the fix
- ✅ Branches and why they exist
- ✅ Local vs remote repositories
- ✅ Commit message best practices
- ✅ Atomic commits principle
- ✅ How to undo common mistakes (checkout, restore, reset)
- ✅ git commit --amend (and when it's risky)
- ✅ force-push safety rules (solo vs team)
- ✅ Why never force-push to main on a team
- ✅ The full workflow: branch → PR → review → merge

---

## ⚡ Cheat Sheet — Daily Commands

```bash
# Check state
git status
git log --oneline -10
git log --pretty=format:"%h - %an, %ar : %s" -10

# Save work
git add .
git commit -m "what I did"
git push

# Undo changes
git checkout filename               # discard unstaged changes to file
git restore --staged filename       # unstage but keep changes
git reset --soft HEAD~1             # undo commit, keep changes
git reset --hard HEAD~1             # ⚠️ destroy commit AND changes

# Fix recent commits (before push)
git commit --amend -m "better message"
git add forgotten-file.py
git commit --amend --no-edit

# Fix recent commits (after push, solo project only)
git commit --amend -m "better message"
git push --force-with-lease

# Sync with team
git pull

# Branches
git checkout -b feature-x       # create + switch
git checkout main               # switch back

# Investigate
git diff                        # what's changed
git log -p filename             # history of a specific file

# Pager (when git shows lots of output)
q                               # QUIT (when you see : at bottom)
SPACE                           # scroll one page
```

---

## 🚀 The Senior Mindset

```
Junior:  "I commit when I finish a feature"
Senior:  "I commit small logical chunks frequently.
          Each commit message tells a story.
          History is my safety net AND my documentation."
```

**Your Git history is a public artifact. Treat it with respect.**

---

## Related

- [Environment Variables](environment-variables.md) — secrets in .env
- [Modular Code](modular-code.md) — structure code for easier diffs