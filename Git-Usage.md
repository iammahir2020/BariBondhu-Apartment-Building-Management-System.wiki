# 10. Git Usage

## 10.1 Branching strategy

`main` always holds reviewed work, and nobody pushes to it directly. Each piece of work gets its own branch, with the
author's first name in it, so the branch list shows who did what.

| Kind of work | Branch name |
|---|---|
| Feature | `feature/<first-name>-<short-name>`, e.g. `feature/mahir-guest-pass` |
| Documents and diagrams | `docs/<first-name>-<short-name>`, e.g. `docs/mahir-resident-state-diagrams` |
| Bug fix | `fix/<first-name>-<short-name>`, e.g. `fix/nishi-bill-total` |
| Shared setup (project skeleton, CI, linters) | `chore/<short-name>`, e.g. `chore/project-skeleton` |

Branch names use lowercase letters and hyphens only. We keep branches after they are merged, as a record of the work.
The full rules are in `CONTRIBUTING.md` in the repository.

For the code, every task is a ticket with an ID like `BB-1205` (feature 12, step 5), listed in
`docs/sprint-plan/feature-tickets.md` and on Trello. The ID goes in the commit messages and the pull request title, so
a Trello card, its commits and its pull request can be traced to each other.

## 10.2 Branches

![Branches on GitHub](images/git/branches.png)

Every document and diagram change since early November came in through its own branch, such as
`docs/mahir-srs-latex`, `docs/ayesha-sds` and `docs/adika-sds`, and the shared code came in through
`chore/project-skeleton`. A few early branches were made before everyone followed the naming rule
(`Ayesha-IUb-patch-1` and `-2`, from uploading files on GitHub's website, `docs/tawhid` and
`docs/Nishi-Building_Manager`).

From 21 November each feature ticket, or a small group of them, got its own branch, such as
`feature/nishi-assign-tickets`, `feature/ayesha-fund-summary` and `feature/mahir-guest-exit`. On 28 November the
repository has **105 branches**. Tawhid named his after the ticket instead (`feature/BB-1704-record-entry`), which
still traces each branch to its Trello card. We never delete a merged branch, so every one is still there.

## 10.3 Commits

- Messages are in the imperative: "Add guest pass state diagram", not "added diagrams".
- Each commit holds one change.
- Code commits end with their ticket ID: "Add ticket tables (BB-1202)".
- Everyone commits their own work from their own account, so each member's contribution is traceable.
- A pre-commit hook runs ESLint and Prettier on the changed files, so badly formatted or failing code never reaches a
  commit.

![Commit history on main](images/git/commits-main.png)

The history on `main` shows each change as its own small commit ("Require TSDoc on every export, not only functions",
"Make the daily stand-up a nightly Discord call"), with a merge commit for every pull request. On 28 November `main`
has 243 commits besides the merges, 170 of them made after coding started on 21 November.

## 10.4 Pull requests and merges

Every branch merges into `main` through a pull request that links its Trello card, passes the GitHub Actions and
SonarCloud checks, and is approved by at least one teammate. For code, the title starts with the ticket IDs it
delivers, for example "BB-1202, BB-1203: Add ticket tables". The author merges it after approval. The review steps
are in [[Code Review Tools and Findings]].

![Merged pull requests](images/git/pull-requests.png)

By 28 November we had opened **108 pull requests** and merged 107: Mahir 42, Tawhid 20, Adika 18, Nishi 16 and
Ayesha 12. 49 of the merged ones had a review from a teammate; the rest were small follow-ups on the same feature,
merged once the checks passed.

The one closed without merging, #106, is worth noting. Mahir and Adika both built a notifications bell for the top bar
on the same evening. Adika's (#103) merged first, so Mahir closed his instead of putting two bells on the screen, and
moved Adika's Notifications page onto the shared loading placeholder in #104.

When `main` moved on while a branch was open, we merged `main` into the branch, fixed any conflicts there and ran the
checks again, so the pull request merged cleanly. We did this instead of rebasing, so a branch that was already pushed
never had its history rewritten. #104 is an example: two of Adika's pull requests merged while it was open, and both
had added a menu link in the same place.

## 10.5 Version history

All 108 pull requests, grouped by phase:

| Pull requests | Dates | What came in |
|---|---|---|
| #1, #2 | 8–9 Nov | SRS v1.2, and the technology and design decisions |
| #3 – #6, #9, #12 – #14 | 11–17 Nov | Each member's diagrams and SDS part: Building Manager (Nishi), Committee Member (Ayesha), Security Guard (Tawhid), Maintenance Staff (Adika) |
| #7, #8, #11, #15 – #17 | 15–17 Nov | SRS in Markdown (v1.3 to v1.5), the Resident, System Administrator and data flow parts of the SDS, consistency fixes, and the LaTeX source of the SRS |
| #10, #18 – #20 | 15–19 Nov | The clickable UI prototype, its update to SRS v1.5, accessibility fixes, and a phone and a web view of every screen |
| #21 | 20 Nov | The project skeleton: the Next.js app, log-in for every role, the role check, demo data, tests, documentation and CI |
| #22, #23 | 20 Nov | The feature split for Release 1, SRS v1.6 (simulated payment gateway), the documentation rule and the nightly stand-up |
| #26 – #29, #33, #37, #39, #44 | 21–23 Nov | Each member's test cases for their stories, written before the code (`docs/test-cases.md`) |
| #24, #25, #30 – #32, #34 – #36, #41, #42, #48 – #50, #52, #54, #55 | 21–24 Nov | The tables, state machines and demo data for every feature: tickets, guest passes, rates, expenses, bills, shifts, announcements, work notes, notifications and emergency numbers |
| #40, #43, #45, #47, #51, #53, #56, #58 – #69, #72 | 22–25 Nov | Sprint 1 features: report a fault (Mahir), charge rates and expenses (Ayesha), guest passes and online payment (Mahir), monthly bills with carry-forward and corrections (Nishi), the shared notifier, assigned tickets, ticket actions and work notes (Adika), the manager's ticket assignment (Nishi), and the resident and other role homes (Mahir) |
| #38, #46, #57 | 22–24 Nov | Fixes to `main` after merges: the coverage gate for seed scripts, and two migrations that clashed |
| #70, #71 | 25 Nov | SRS v1.7: Bangla moved out of Release 1, and its LaTeX source |
| #73 – #103 | 26–28 Nov | Sprint 2 features: ticket management for the manager (Nishi), guard shifts and the gate check and entry (Tawhid), the fund summary (Ayesha), emergency numbers (Mahir and Adika), maintenance My tickets and ticket detail, and notifications (Adika) |
| #104 – #108 | 28 Nov | Fixes from an end-to-end check of every role (menus, loading placeholders, shift status), the guest pass list, guest exit and Visitors inside (taken over from Tawhid's tickets for the demo), and the gate audit log |
