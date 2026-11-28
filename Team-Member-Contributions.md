# 12. Team Member Contributions

| Member | User class | Features owned | SRS / SDS | UI | Code | Review | Testing | Documentation |
|---|---|---|---|---|---|---|---|---|
| Mahir Al Kamal | Resident | Shared setup (project skeleton)<br>Feature 12 — Report a fault (RES-02)<br>Feature 16 — Guest passes (RES-03)<br>Feature 6 — Pay a bill online (RES-01)<br>Taken over on 28 Nov: Feature 18 — Guest exit and Visitors inside (SG-04, SG-07) | Wrote the Resident part of the SRS and put the whole SRS together (v1.2 to v1.7, Markdown and LaTeX); wrote the Resident, System Administrator and data flow parts of the SDS | Built the clickable prototype (phone and web view of every screen); built the resident, guest pass, payment, home and Visitors inside screens | 127 commits on main; skeleton with log-in for every role, the role check and CI; three resident features; role homes, emergency page, overpayments, gate audit log | 34 reviews on teammates' pull requests, 9 of them asking for changes | Test cases for RES-01 to RES-03; tests with every feature; an end-to-end check of every role before the demo | Decisions document, sprint plan and feature tickets, Trello sprint boards, the wiki report pages |
| Jannatul Ferdus Nishi | Building Manager | Feature 5 — Monthly Bill Generation (BM-03)<br>Feature 13 — Ticket Management (BM-06 and BM-07) | Prepared the Building Manager SRS and SDS for BM-01 through BM-22 | Built the monthly billing and manager-side ticket interfaces | Integrated billing data and implemented ticket assignment, closure, and reopening | Monthly billing reviewed by Mahir Al Kamal<br>Ticket management reviewed by Adika Rahman and Ayesha Siddiqa | Checked billing validation and ticket status transitions | Wrote use case narratives and created 7 use case diagrams and 3 state diagrams |
| Tawhid Bin Moslim | Security Guard | Feature 19 — Guard shifts (BM-09, SG-05)<br>Feature 17 — Check a pass and record entry (SG-02, SG-03)<br>Feature 18 — Guest exit and Visitors inside (handed over to Mahir on 28 Nov) | Wrote the Security Guard part of the SRS and SDS, with 5 diagrams | Built the manager's Shifts page, the guard's My shifts page and the Check a pass screen with the paper-register entry | Shift table, planning and duty list; pass check, visit table and entry recording | 6 reviews on teammates' pull requests | Test cases for SG-02, SG-03, SG-04, SG-07, BM-09 and SG-05; tests with every service | TypeDoc comments on the shift pages |
| Ayesha Siddiqa | Committee Member | Feature 4 — Charge Rates (CM-01)<br>Feature 9 — Expenses (BM-08 and CM-02)<br>Feature 10 — Monthly Fund Summary (BM-12 and RES-05) | Prepared the Committee Member SDS: use cases, narratives, and state diagrams | Built the rates, expense, opening balance, and fund summary pages, and the Fund card on the manager and committee homes | Implemented the rate, expense, opening balance, fund summary, and publish services, with routes and migrations | Reviewed the Ticket Management (Feature 13) pull requests | Wrote unit tests for the services and fund pages | Wrote test cases for CM-01, BM-08, CM-02, BM-12, and RES-05 |
| Adika Rahman | Maintenance Staff | Feature 14 — Assigned Tickets (MNT-01 to MNT-04); Feature 15 — Extra Problem (MNT-05); Feature 20 — Emergency Numbers (BM-10, SG-06); Feature 23 — In-app Notifications; BB-0008 Setup | Worked with Maintenance Staff requirements MNT-01 to MNT-05 and prepared related test cases | Built My Tickets, Ticket Details, Work Notes, Emergency Numbers, Edit Emergency Numbers, Notification Bell and Notifications pages | Implemented WorkNote and EmergencyContact database tables, migrations, services, adapters, API routes, notification model, notifier interface, notification services and UI integration | Reviewed Feature 13 — Ticket Management pull requests with Ayesha Siddiqa | Tested ticket assignment, status transitions, work notes, emergency contact services, notification services, API permissions and UI; full test suite passed (122 suites, 1910 tests) | Decided ticket ownership and status-transition rules, urgent-ticket priority, work-note validation, emergency contact access and editing permissions, 999-first display, recipient-specific notifications, unread-count handling, and role-based API access control. |


## Details per member

### Mahir Al Kamal

#### Requirements and Design

- Wrote the Resident stories (RES-01 to RES-08) and put the whole SRS together from everyone's parts, from v1.2 to
  v1.7, first as a document and then in Markdown with a LaTeX version for the PDF
  ([#7](https://github.com/iammahir2020/BariBondhu-Apartment-Building-Management-System/pull/7),
  [#70](https://github.com/iammahir2020/BariBondhu-Apartment-Building-Management-System/pull/70)).
- Wrote the Resident, System Administrator and data flow parts of the SDS, with 8 Resident diagrams, the System
  Administrator diagram and the data flow diagram.
- Built the clickable UI prototype, a phone and a web view of every screen, and checked it against Nielsen's
  heuristics with Lighthouse and axe
  ([#10](https://github.com/iammahir2020/BariBondhu-Apartment-Building-Management-System/pull/10),
  [#20](https://github.com/iammahir2020/BariBondhu-Apartment-Building-Management-System/pull/20)).
- Wrote the technology and design decisions, then split Release 1 into features and day-by-day tickets for everyone
  ([#22](https://github.com/iammahir2020/BariBondhu-Apartment-Building-Management-System/pull/22)).

#### Shared setup

- Built the project skeleton everyone's features sit on: the Next.js app, log-in for every role, the role check from
  the permissions table, demo data, tests, TypeDoc, GitHub Actions and SonarCloud
  ([#21](https://github.com/iammahir2020/BariBondhu-Apartment-Building-Management-System/pull/21)), and the demo
  deployment on Vercel.

#### Feature 12 — Report a fault (RES-02)

- Report a fault from the flat or a common area, "Me too" on someone else's report, cancel, and the resident's
  Repairs page with each ticket's progress (BB-1201 to BB-1212,
  [#40](https://github.com/iammahir2020/BariBondhu-Apartment-Building-Management-System/pull/40)).

#### Feature 16 — Guest passes (RES-03)

- Guest pass table and status worked out from the pass's times, then creating, sharing (code and QR) and cancelling
  passes (BB-1601 to BB-1610,
  [#34](https://github.com/iammahir2020/BariBondhu-Apartment-Building-Management-System/pull/34),
  [#47](https://github.com/iammahir2020/BariBondhu-Apartment-Building-Management-System/pull/47)), and later the list
  of the household's passes
  ([#105](https://github.com/iammahir2020/BariBondhu-Apartment-Building-Management-System/pull/105)).

#### Feature 6 — Pay a bill online (RES-01)

- Viewing a bill, paying through the simulated payment gateway, and the receipt, with a bill marked Paid only after
  the gateway confirms it (BB-0601 to BB-0611,
  [#56](https://github.com/iammahir2020/BariBondhu-Apartment-Building-Management-System/pull/56)); refunding
  overpayments ([#67](https://github.com/iammahir2020/BariBondhu-Apartment-Building-Management-System/pull/67)).

#### Other work

- The resident home and the manager, committee and admin homes
  ([#63](https://github.com/iammahir2020/BariBondhu-Apartment-Building-Management-System/pull/63),
  [#66](https://github.com/iammahir2020/BariBondhu-Apartment-Building-Management-System/pull/66)), and the
  Emergency page with 999 first
  ([#76](https://github.com/iammahir2020/BariBondhu-Apartment-Building-Management-System/pull/76)).
- On 28 November, an end-to-end check of every role in the browser. It found a missing migration on the shared
  database, menu links to pages that didn't exist, and pages that looked empty while loading. I fixed them in
  [#104](https://github.com/iammahir2020/BariBondhu-Apartment-Building-Management-System/pull/104).
- Took over Feature 18 from Tawhid's tickets so the gate flow was complete for the demo: recording guests leaving and
  the guard's Visitors inside list (BB-1802 to BB-1806,
  [#107](https://github.com/iammahir2020/BariBondhu-Apartment-Building-Management-System/pull/107)), and the audit
  log for gate entries and exits
  ([#108](https://github.com/iammahir2020/BariBondhu-Apartment-Building-Management-System/pull/108)).

#### Code Review and Testing

- Gave 34 reviews on teammates' pull requests, 9 of them asking for changes, for example on Nishi's bill pull requests
  (#49, #50, #58 – #60), Adika's notification table (#55) and Tawhid's shift seed (#74).
- Wrote the test cases for RES-01 to RES-03
  ([#26](https://github.com/iammahir2020/BariBondhu-Apartment-Building-Management-System/pull/26)) and the tests with
  every feature, named after their test case IDs.

#### Documentation and process

- Set up the Trello sprint boards with a card per ticket, and wrote and kept the wiki report pages up to date.

### Jannatul Ferdus Nishi

#### Requirements and Design

Prepared the Building Manager sections of the Software Requirements Specification (SRS) and Software Design Specification (SDS). Wrote use case narratives for BM-01 through BM-22, covering preconditions, main flows, and alternative flows. Created seven use case diagrams and three state diagrams.

#### Feature 5 — Monthly Bill Generation (BM-03)

- Implemented the Building Manager workflow for selecting a billing period, reviewing charges, and generating monthly bills.
- Integrated the workflow with actual billing data in BB-0508 and completed BB-0510.
- Validated billing rates and dates, checked for duplicate bills within the same billing period, and handled outstanding balances carried forward and available credits.

#### Feature 13 — Ticket Management (BM-06 and BM-07)

- Implemented the manager-side workflow for reviewing maintenance tickets and assigning them to maintenance staff.
- Implemented ticket closure and reopening so the manager can close resolved tickets and reopen tickets that need further work.
- Connected these actions to ticket status updates in the manager interface.
- Completed BB-1303, BB-1304, BB-1305, and BB-1306.

#### Code Review and Testing

- Mahir Al Kamal reviewed the Monthly Bill Generation workflow (BM-03).
- Adika Rahman and Ayesha Siddiqa reviewed the Building Manager's Ticket Management workflows (BM-06 and BM-07).
- Checked monthly billing scenarios involving invalid rates or dates, duplicate bills, outstanding balances, and available credits.
- Checked whether assigning, closing, and reopening tickets produced the expected status updates.

### Tawhid Bin Moslim

#### Requirements and Design

- Wrote the Security Guard stories (SG-01 to SG-07) in the SRS and the Security Guard part of the SDS, with 5 use case
  and state diagrams (#6, #13).

#### Feature 19 — Guard shifts (BM-09, SG-05)

- Shift table and migration with the states Planned, On duty, Finished and Removed (#30), and seven days of demo
  shifts with one gap (#74).
- Planning a shift, at most 24 hours and allowed to cross midnight, with "This guard already has a shift then" (#79),
  and the 7-day duty list with its gaps and a guard's own shifts (#80).
- The routes (#87), the manager's Shifts page (#88) and the guard's My shifts page (#89, #90).

#### Feature 17 — Check a pass and record entry (SG-02, SG-03)

- Checking a 6-digit code: valid, expired, cancelled, not valid yet, unknown or fully used (#91, #92).
- The visit table (#93) and recording an entry, up to the guests remaining, with the resident notified (#94), and the
  routes (#95).
- The guard's Check a pass screen (#96) and the "no connection" notice with the paper-register "Entered later" form
  (#97).

#### Feature 18 — Guest exit and Visitors inside (SG-04, SG-07)

- Wrote the test cases (#28) and the visit and exit tables the feature needs (#93). The rest was handed over to Mahir
  on 28 November so the gate flow was complete for the demo.

#### Code Review and Testing

- Reviewed the project skeleton (#21), the resident test cases (#26), the guest pass status and tables (#34, #36),
  Adika's test cases (#39) and the emergency contact table (#54).
- Wrote the test cases for the guard stories (#27, #28, #29), and every service has tests named after them
  (for example "refuses an expired pass (TC-SG02-02)").

### Ayesha Siddiqa

#### Requirements and Design

Prepared the Committee Member sections of the Software Design Specification (SDS), with use case narratives for logging in, charge rates, expenses, the opening balance, and the fund summary. Created the use case diagrams and the state diagrams for Expense, Opening balance, Fund summary, and Charge rate.

#### Feature 4 — Charge Rates (CM-01)

- Implemented the ChargeRate table and the service for setting a new rate, with the meeting date and an audit log entry.
- Implemented the current rates and rate history, and the Rates and history page.

#### Feature 9 — Expenses (BM-08 and CM-02)

- Implemented the Expense table and the service to record, edit, resubmit, and correct an expense.
- Implemented approving an expense, or rejecting it with a reason, in the committee interface.
- Built the Expenses page for the manager and the Approve expenses page for the committee.

#### Feature 10 — Monthly Fund Summary (BM-12 and RES-05)

- Implemented the opening balance workflow: the manager enters it and the committee approves or rejects it.
- Implemented the monthly calculation: opening balance, collected from Paid bills, spent by category from Approved expenses, closing balance, and total outstanding.
- Implemented publishing a month only after it has ended, with the first month needing an approved opening balance.
- Built the Fund pages for the manager, residents, and the committee, and the Fund card on the manager and committee homes.
- Not built: Revised recalculation, sending the summary as an announcement, and draft preview. Collected counts online payments only.

#### Code Review and Testing

- Reviewed the Ticket Management (Feature 13) pull requests.
- Wrote test cases for CM-01, BM-08, CM-02, BM-12, and RES-05, and unit tests for the services and fund pages.


### Adika Rahman

#### Requirements and Design

Contributed to the Maintenance Staff workflows and feature implementation, including maintenance ticket management, emergency contacts, and in-app notifications.

#### Feature 14 — Ticket Management (MNT-01 to MNT-04)

- Implemented assigned-ticket functionality for Maintenance Staff.
- Built the My Tickets functionality and related service and adapter logic.
- Implemented ticket detail functionality and work-note submission.
- Worked on ticket status handling, including In progress, On hold, and Fixed.
- Added validation for On hold reasons and ticket ownership.
- Implemented the related API routes and UI integration.

#### Feature 20 — Emergency Contacts

- Contributed to the Emergency Contact functionality.
- Worked on emergency contact application logic and related database changes.
- Contributed to emergency contact seed data and account-related handling.

#### Feature 23 — In-app Notifications

- Implemented notification APIs for retrieving a user's own notifications.
- Implemented marking notifications as read.
- Added role-based notification permissions.
- Built the notification bell in the shared AppShell.
- Displayed the unread notification count.
- Built the shared Notifications page.
- Integrated the UI with the notification APIs.

#### Code Review and Testing

- Reviewed the Building Manager's Ticket Management workflows (Feature 13), together with Ayesha Siddiqa.
- Added tests for assigned-ticket services, adapters, and API routes.
- Tested ticket ownership and status-related functionality.
- Added tests for notification APIs and permissions.
- Added UI tests for the Notification Bell and Notifications page.
- Ran the full test suite for BB-2305: 122 suites and 1910 tests passed.
- TypeScript typecheck and ESLint passed.