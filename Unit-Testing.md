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
  writes the same table out again by hand and checks every role against every action: 33 actions × 6 roles = 198
  cases. A wrong edit to the permissions in the code fails the test (NFR-06). Every API route calls this same check as
  its first line.
- **Components:** React Testing Library renders a component, types into it and clicks it like a user, and checks what
  appears on screen. These tests run in a browser-like environment (jsdom) with a fake `fetch`, so they don't need the
  server.
- **Kinds of case:** every tested function has normal, boundary, invalid input and exception cases where its story
  allows, and each test is named after the rule it checks, for example "refuses 7 characters, accepts 8 and 9
  (boundary, BR-15)".

On 28 November there are **2,028 tests in 132 files**, all passing. On 20 November, with only log-in built, there
were 318 in 13. GitHub Actions runs them on every pull request, and a pull request can't merge while one fails.

- **API routes:** each route test signs in as every role in turn and checks the answer: the roles the permissions table
  allows get through, every other role gets 403 and a signed-out request gets 401. The service behind the route is
  replaced by a fake, so these tests check only the role check and the input checks.
- **Test cases from the SRS:** where a story has written test cases in `docs/test-cases.md`, the tests carry their IDs,
  for example "refuses an expired pass (TC-SG02-02)".

## 11.2 Test cases

### Features

A selection from each member's features:

| Test | Feature (owner) | Kind | What it checks |
|---|---|---|---|
| Makes a Payment pending bill Paid with a receipt (TC-R01-05) | Pay a bill (Mahir) | Normal | A bill is Paid only after the gateway confirms it (BR-02) |
| Refuses when the bill stops being Unpaid while the payment starts, so two taps make one payment | Pay a bill (Mahir) | Exception | Two quick taps can't start two payments for one bill |
| Refuses a flat report that also names a place, and saves nothing (TC-R02-13) | Report a fault (Mahir) | Invalid input | A fault is either in the flat or in a common area |
| Refuses more guests than are inside (boundary) | Record guest exit (Mahir) | Boundary | "Only 2 guests from this pass are inside." when 3 try to leave |
| Refuses an exit when nobody is inside and saves nothing (TC-SG04-03) | Record guest exit (Mahir) | Exception | "No guests from this pass are inside" (SG-04) |
| Is Overstayed from the exact end time while guests are inside | Visitors inside (Mahir) | Boundary | A pass turns Overstayed at its end time, not a second later (SG-07) |
| Reopens the ticket as Assigned, keeps its assignee, audits, and notifies followers and staff | Ticket management (Nishi) | Normal | A repair that didn't work goes back to the same person (BM-07) |
| Reports a concurrent status change without auditing or notifying | Ticket management (Nishi) | Exception | If someone else changed the ticket first, nothing is saved or sent |
| Refuses a shift lasting more than 24 hours | Guard shifts (Tawhid) | Boundary | A shift is at most 24 hours (BM-09); exactly 24 is allowed |
| Allows exactly the remaining number of guests (TC-SG03-02) | Record guest entry (Tawhid) | Boundary | The last places on a pass can be used, and no more |
| Refuses an expired pass (TC-SG02-02) | Check a pass (Tawhid) | Exception | An expired code doesn't let anyone in (BR-11) |
| Uses the Dhaka date: 00:30 on the 24th in Dhaka is still the 23rd in UTC | Expenses (Ayesha) | Boundary | Dates follow Dhaka time, not the server's (BR-01) |
| Refuses a new figure once the balance is Approved (Approved is final) | Opening balance (Ayesha) | Exception | The committee's approval can't be undone by a new figure |
| Counts expenses by expense date and only Approved ones | Fund summary (Ayesha) | Normal | The monthly summary counts only approved spending (BM-12, BR-10) |
| Accepts a note of exactly 1,000 characters, refuses a longer one | Work notes (Adika) | Boundary | The work note limit (MNT-03) |
| Puts urgent tickets first, then sorts by due date | My tickets (Adika) | Normal | Maintenance staff see the most pressing job first (MNT-01) |

### Log-in and shared code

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
| Every role gets the scope the permissions table gives it | Role check | Normal, invalid | All 198 role and action pairs match the SDS permissions table (NFR-06) |
| Refuses an earlier household's record of the same flat | Role check | Exception | A new household never sees the previous one's records (BR-09, NFR-13) |
| Is never a flat number like 4B or 12 | Accounts | Normal | Generated usernames look like `bb-4k7q2m` (NFR-05) |
| Logs the creation without the password | Accounts | Normal | The audit log never stores a password (NFR-04, NFR-27) |
| Shows how many minutes the device must wait | Log in page | Normal | The screen shows "This device can try again in 15 minutes" |
| Blocks 7 characters without calling the API | Set new password page | Boundary | The form stops a short password before sending it |
| Says the server could not be reached when the network fails | Log in page | Exception | A clear message when the connection drops, instead of a blank screen |

## 11.3 Coverage report

![Jest coverage report](images/unit-testing/coverage-report.png)

The whole app on 28 November, after every Release 1 feature merged:

| Measure | Covered |
|---|---|
| Statements | 94.0% (3,106 of 3,304) |
| Branches | 90.3% (1,881 of 2,082) |
| Functions | 94.6% (632 of 668) |
| Lines | 94.7% (2,797 of 2,952) |

The business rules in `src/services/` are at 97.5% of statements and every one of their 275 functions is tested.
Every component folder is above 86%. The one gap in that report, the guard and manager shift screens
(`components/shifts`, 0%), was closed the same evening: SonarCloud refused a fix to those screens as untested new code,
so we added component tests for both (#109). On 20 November, with only log-in, the figures were 97.0%, 97.5%, 100% and 99.4% of a much
smaller codebase (406 statements).

Coverage counts the business rules (`src/services/`), the shared helpers in `src/lib/` and the components with logic.
Connection code (the database, Supabase and email adapters), models, pages, layouts, API routes and the middleware are
left out of the count: they hold no rules, and we check them by running the app. SonarCloud uses the same list and
requires at least 80% coverage on new code in every pull request (see [[Code Review Tools and Findings]]).
