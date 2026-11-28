# 9. Code Review Tools and Findings

## 9.1 Tools used

| Tool | What it does for us |
|---|---|
| **SonarCloud** (SonarQube Cloud) | Scans every pull request for bugs, code smells, security issues and duplicated code, and checks test coverage on the new code. A pull request whose quality gate fails is marked as failing, and we don't merge it until it passes. It is free for public repositories. |
| **GitHub Actions** | Runs lint, the type check, the tests with coverage and the documentation build on every pull request, then sends the results to SonarCloud. |
| **Pull request reviews on GitHub** | At least one teammate reads every change before it merges into `main`. |
| **ESLint, Prettier, `tsc` and TypeDoc** | Catch lint errors, formatting, type errors and missing documentation before the code reaches review (see [[Coding Standards]] and [[Source Code Documentation Tool]]). |

## 9.2 Setup

1. We imported the repository into SonarQube Cloud with a GitHub login (organization `iammahir2020`).
2. We turned off SonarCloud's Automatic Analysis, because it can't show test coverage, and analyse from GitHub
   Actions instead. The workflow `.github/workflows/build.yml` runs on every pull request and every push to `main`:
   `npm ci`, lint, type check, tests with coverage, `npm run docs`, then the SonarQube Cloud scan. The scan uses a
   `SONAR_TOKEN` stored as a repository secret.
3. `sonar-project.properties` at the repository root tells SonarCloud where the source and the tests are
   (`code/src`), to skip the generated shadcn/ui components, and where Jest writes the coverage report
   (`code/coverage/lcov.info`).
4. The quality gate is SonarCloud's default: on new code, an A rating for security, reliability and maintainability,
   at least 80% test coverage, and little duplication.
5. Coverage counts the business rules and the components with logic. Connection code (database, Supabase, email),
   models, pages, API routes and the middleware are left out of the coverage count, but SonarCloud still checks them
   for bugs and smells. The list of left-out files is the same in `jest.config.mjs` and `sonar-project.properties`.

Every run shows on the Actions tab:

![GitHub Actions runs](images/code-review/github-actions-runs.png)

## 9.3 Findings

The first SonarCloud run on our project skeleton (PR #21, 20 Nov 2026) **failed the quality gate** with a security
rating of C. It reported three issues. We fixed all three and the second run passed.

![The three SonarCloud issues on PR #21, all fixed](images/code-review/sonarcloud-pr21-fixed-issues.png)

### Finding 1: actions pinned to a tag, not a commit (Security, High)

**What SonarCloud reported** (rule S7637): "Use full commit SHA hash for this dependency." Our workflow used the
SonarQube scan action by its tag, `@v8.4.0`. A tag can be moved to different code, so whatever it points to would run
in our CI with access to our secrets.

**What we changed:** every action in the workflow is pinned to the full commit hash, with the tag kept in a comment.

```diff
-      - uses: actions/checkout@v7.0.1
+      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
-        uses: SonarSource/sonarqube-scan-action@v8.4.0
+        uses: SonarSource/sonarqube-scan-action@4d1dc0c91ee400dcf8a6dddf2f705ac36542e304 # v8.4.0
```

### Finding 2: install scripts run in CI (Security, Medium)

**What SonarCloud reported** (rule S6505): "Omitting `--ignore-scripts` allows lifecycle scripts to run during package
installation." Any package's install script could run code in our CI.

**What we changed:** CI installs with `npm ci --ignore-scripts`. None of the install scripts are needed there (husky's
commit hook is only for our own laptops).

```diff
-      - run: npm ci
+      - run: npm ci --ignore-scripts
```

### Finding 3: `NaN` instead of `Number.NaN` (Reliability, Medium)

**What SonarCloud reported** (rule S7773): "Prefer `Number.NaN` over `NaN`" in `code/src/middleware.ts`, where we read
the time of a session's last request for the idle time-out.

**What we changed:**

```diff
-    const lastActive = Number(request.cookies.get(LAST_ACTIVE_COOKIE)?.value ?? NaN);
+    const lastActive = Number(request.cookies.get(LAST_ACTIVE_COOKIE)?.value ?? Number.NaN);
```

After these three fixes, the second run passed: A ratings, 0 open issues, 85.9% coverage on new code, 0% duplication.

### Finding 4: coverage below the 80% gate

**What the quality gate requires:** at least 80% of new code covered by tests. When we added SonarCloud, our coverage
was 62%. The business rules were near 100%, but each service file also held the small functions that connect it to the
database and Supabase, and SonarCloud can only leave out whole files.

**What we changed:** we moved that connection code out of the services into `src/lib/adapters/`, one file per
service, and added tests for the log-out button and the role list. The service files now hold only rules. Coverage
went to 99.4% of lines locally and 85.9% of new code in SonarCloud, and the gate passed. The split also made the
architecture clearer (see [[Architectural Pattern]]).

### Finding 5: exports without documentation (TypeDoc)

**What the tool reported:** when we turned on TypeDoc's `notDocumented` check, `npm run docs` gave nine warnings, all
interface methods in our services without a comment, for example `LoginAttemptStore.get` and
`ProfileFinder.findById`.

**What we changed:** we documented all nine, and made TypeDoc treat warnings as errors, so a missing comment now fails
the build on every pull request.

```ts
export interface LoginAttemptStore {
  /** The key's state, or undefined if it has no wrong passwords on record. */
  get(key: string): Promise<AttemptState | undefined>;
  /** Stores the key's new state, noting when it changed. */
  save(key: string, state: AttemptState, now: Date): Promise<void>;
  /** Forgets the key, after a successful log-in. */
  clear(key: string): Promise<void>;
}
```

### Finding 6: `reduce` without a starting value (Reliability, feature PR #92)

SonarCloud flagged Tawhid's guest pass check (#91) for calling `reduce` without an initial value, which throws on an
empty list. He fixed it the same evening in #92 by giving it a starting value, before the code was used anywhere.

![SonarCloud flagging the reduce() call in guestPassCheckService.ts on PR #91](images/code-review/sonarcloud-pr91-reduce.png)

### Finding 7: the coverage gate counted the seed scripts (#38)

On 22 November SonarCloud changed how it chooses files and started counting `code/scripts/`, the demo-data scripts,
as untested new code. Three pull requests failed the 80% gate for code that holds no rules. We added the scripts to
`sonar.coverage.exclusions` (#38), the same list Jest leaves out, and the gate measured the real code again.

### Finding 8: documentation warnings broke the build on `main` (#104)

Our build treats every TypeDoc warning as an error. On 28 November two merged pull requests left a props type
unexported and two store methods without comments, so every build on `main` failed after #101. #104 added the missing
comments and exported the type, and `main` went green again. Since then I run `npx typedoc` before every merge.

![The failed build on main: lint, typecheck and tests passed, the documentation step failed](images/code-review/actions-main-typedoc-failure.png)

### Finding 9: accessibility issues in the built app (28 November)

The axe check on the real app (see [[Nielsen Usability Heuristics]]) found low-contrast text on the two shift pages,
an unnamed side region on the manager's Expenses page, and pages that scrolled sideways at 360 px or at 150% text.
All were fixed in one pull request: theme colours instead of hard-coded greys and ambers, a name for the form panel,
cards instead of a table on phones, wrapping rows, and one rule in the app frame that lets every page shrink to the
screen. A re-check of 30 pages afterwards found no axe issues; one page, the manager's Monthly bills, still scrolls
sideways at 150% text on a phone.

SonarCloud also caught a gap in that pull request's first version: the colour fixes changed the guard and manager
shift screens, which had no component tests, so the quality gate refused it with 0% coverage on new code. We added
tests for both screens instead of excluding them, and the gate passed.

![SonarCloud's quality gate failing the first commit of the fix on coverage](images/code-review/sonarcloud-pr109-coverage-gate.png)

## 9.4 Peer reviews on pull requests

Nobody pushes to `main` directly. Every change goes through a pull request:

1. The author fills in the pull request template, including the link to the Trello card.
2. At least one other member reviews it, comments on specific lines, and approves or asks for changes.
3. GitHub Actions and SonarCloud check the same pull request. The author fixes what they flag, or explains in a comment
   why not.
4. The author merges after approval and moves the Trello card to Done.

The project skeleton (PR #21) was reviewed by four members. Adika, Nishi and Ayesha approved it, and Tawhid checked it
("Everything is ok"). Nishi checked the documentation, the build and the SonarCloud results before approving.

![Reviews and approvals on PR #21](images/code-review/pr21-reviews.png)

GitHub Copilot's automatic review couldn't run on that pull request, and it doesn't count as the teammate review
anyway: a person must approve.

From 21 November, as the features came in, 49 of the 107 merged pull requests had a review from a teammate: Mahir
gave 34 reviews (9 asking for changes, for example on the bill pull requests #49, #50 and #58 to #60), Nishi 14, Adika
10, Ayesha 6 and Tawhid 6. A change request was answered with a new commit on the same branch, and the reviewer
approved it before the merge.
