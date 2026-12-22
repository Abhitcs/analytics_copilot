# Cloud Development Environments (GitHub Codespaces)

## What it is
A Linux machine in GitHub's cloud. VS Code runs in my browser, but the files,
terminal, Python and downloads are all on that machine.

## Why I use it
My laptop's network rules block Python package downloads, so `uv add` failed.
In a codespace, the download happens on GitHub's machine instead of my laptop,
so the same command works.

## The three pieces
| Piece | Job |
|---|---|
| GitHub repo | Permanent storage |
| Codespace | The machine that runs the code |
| VS Code in the browser | The window I work in |

## Every session
1. Open `github.com/codespaces` and click the existing codespace (not **+**)
2. Work, commit, **push**
3. Stop the codespace from the `...` menu

## Good to know
- Unpushed work is lost if the codespace is deleted (after 30 days unused).
- API keys are stored in GitHub Settings → Codespaces → Secrets, not in a file.
- A new codespace needs uv installed again:
  `curl -LsSf https://astral.sh/uv/install.sh | sh`
- A stray `poetry.lock` may appear in a new codespace. Delete it, since I use uv.