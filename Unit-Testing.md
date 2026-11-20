# 11. Unit Testing

## 11.1 Framework and setup

We use **Jest 30** with **React Testing Library**, set up through `next/jest` so tests compile the same way as the
app. Tests sit next to the code they test (`authService.ts` and `authService.test.ts`), and they are written with the
code, in the same pull request. `npm test` runs them all; `npm run test:coverage` also writes a coverage report.

- **Services:** business rules live in `src/services/` as plain functions (see [[Architectural Pattern]]). A service
  takes small interfaces as parameters, so a test passes fakes instead of the database: an in-memory store for
  wrong-password counts, a list that collects audit entries, a fake Supabase sign-in. No test needs a database or a
  network.
- **Role checks:** the permissions table from the SDS design inputs is code (`src/lib/permissions.ts`). The test
  writes the same table out again by hand and checks every role against every action: 29 actions × 6 roles = 174
  cases. A wrong edit to the permissions in the code fails the test (NFR-06). Every API route calls this same check as
  its first line.
- **Components:** React Testing Library renders a component, types into it and clicks it like a user, and checks what
  appears on screen. These tests run in a browser-like environment (jsdom) with a fake `fetch`, so they don't need the
  server.
- **Kinds of case:** every tested function has normal, boundary, invalid input and exception cases where its story
  allows, and each test is named after the rule it checks, for example "refuses 7 characters, accepts 8 and 9
  (boundary, BR-15)".

So far there are **318 tests in 13 files**, all passing. GitHub Actions runs them on every pull request.

## 11.2 Test cases

A selection from the log-in feature (feature 1) and the shared code:

| Test | Feature | Kind | What it checks |
|---|---|---|---|
| Returns the profile for the right username and password | Log in | Normal | A correct username and password log the user in |
| Gives the same message for an unknown username and a wrong password | Log in | Invalid input | "Wrong username or password." in both cases, so the screen never reveals which usernames exist |
| Allows the 4th wrong password, makes the 5th start a 15-minute wait, refuses the 6th | Log in | Boundary | The wrong-password limit (BR-14) at exactly 4, 5 and 6 tries; the 6th is refused even with the right password |
| Lets the device log in again once 15 minutes have passed | Log in | Boundary | One second before the wait ends is still refused; exactly 15 minutes later is allowed |
| On the gate device, one guard's wrong passwords never block another guard | Log in | Normal | The shared gate device counts wrong passwords per username (BR-14) |
| Refuses a deactivated account and ends the session | Log in | Exception | A deactivated committee account can't log in (CM-05) |
| Refuses a temporary password older than 7 days | Log in | Exception | Unused temporary passwords expire (NFR-04) |
| Refuses 7 characters, accepts 8 and 9 | Set new password | Boundary | The 8-character minimum (BR-15) |
| Accepts 72 bytes and refuses 73; counts bytes for Bangla text | Set new password | Boundary, exception | The password limit is in bytes, and a Bangla letter is 3 bytes |
| Refuses the same password as now and keeps the first-login flag | Set new password | Exception | The user must choose a new password at first log-in |
| Checks the password before using the one-time link | Forgot password | Boundary | A too-short password doesn't use up the 30-minute reset link |
| Refuses an expired, used or made-up link | Forgot password | Invalid input | "This reset link has expired or was already used." |
| Every role gets the scope the permissions table gives it | Role check | Normal, invalid | All 174 role and action pairs match the SDS permissions table (NFR-06) |
| Refuses an earlier household's record of the same flat | Role check | Exception | A new household never sees the previous one's records (BR-09, NFR-13) |
| Is never a flat number like 4B or 12 | Accounts | Normal | Generated usernames look like `bb-4k7q2m` (NFR-05) |
| Logs the creation without the password | Accounts | Normal | The audit log never stores a password (NFR-04, NFR-27) |
| Shows how many minutes the device must wait | Log in page | Normal | The screen shows "This device can try again in 15 minutes" |
| Blocks 7 characters without calling the API | Set new password page | Boundary | The form stops a short password before sending it |
| Says the server could not be reached when the network fails | Log in page | Exception | A clear message when the connection drops, instead of a blank screen |

## 11.3 Coverage report

![Jest coverage report](images/unit-testing/coverage-report.png)

| Measure | Covered |
|---|---|
| Statements | 97.0% (394 of 406) |
| Branches | 97.5% (195 of 200) |
| Functions | 100% (53 of 53) |
| Lines | 99.4% (344 of 346) |

Coverage counts the business rules (`src/services/`), the shared helpers in `src/lib/` and the components with logic.
Connection code (the database, Supabase and email adapters), models, pages, layouts, API routes and the middleware are
left out of the count: they hold no rules, and we check them by running the app. SonarCloud uses the same list and
requires at least 80% coverage on new code in every pull request (see [[Code Review Tools and Findings]]).
