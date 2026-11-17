# 9. Code Review Tools and Findings

## 9.1 Tools used

| Tool | What it does for us |
|---|---|
| **SonarCloud** | Scans every pull request on its own for bugs, code smells, security hotspots and duplicated code. It is free for public repositories. |
| **Pull request reviews on GitHub** | At least one teammate reads every change before it merges into `main`. |
| **ESLint, Prettier and `tsc`** | Catch lint errors, formatting and type errors before the code reaches review (see [[Coding Standards]]). |

## 9.2 Setup
## 9.3 Findings
_At least five, each with a screenshot, what the tool reported and what we changed._

### Finding 1
### Finding 2
### Finding 3
### Finding 4
### Finding 5

## 9.4 Peer reviews on pull requests

Nobody pushes to `main` directly. Every change goes through a pull request:

1. The author fills in the pull request template, including the link to the Trello card.
2. At least one other member reviews it, comments on specific lines, and approves or asks for changes.
3. SonarCloud checks the same pull request. The author fixes what it flags, or explains in a comment why not.
4. The author merges after approval and moves the Trello card to Done.

_Screenshots of review comments and approvals._
