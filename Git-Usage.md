# 10. Git Usage

_Screenshots with a short explanation under each._

## 10.1 Branching strategy

`main` always holds reviewed work, and nobody pushes to it directly. Each Trello card gets its own branch, with the
author's first name in it, so the branch list shows who did what.

| Kind of work | Branch name |
|---|---|
| Feature | `feature/<first-name>-<short-name>`, e.g. `feature/mahir-guest-pass` |
| Documents and diagrams | `docs/<first-name>-<short-name>`, e.g. `docs/mahir-resident-state-diagrams` |
| Bug fix | `fix/<first-name>-<short-name>`, e.g. `fix/nishi-bill-total` |
| Shared setup (project skeleton, CI, linters) | `chore/<short-name>` |

Branch names use lowercase letters and hyphens only. The full rules are in `CONTRIBUTING.md` in the repository.

## 10.2 Branches

## 10.3 Commits

- Messages are in the imperative: "Add guest pass state diagram", not "added diagrams".
- Each commit holds one change.
- Everyone commits their own work from their own account, so each member's contribution is traceable.

## 10.4 Pull requests and merges

Every branch merges into `main` through a pull request that links its Trello card, is approved by at least one
teammate and passes the SonarCloud check. The author merges it after approval. The review steps are in
[[Code Review Tools and Findings]].

## 10.5 Version history
