# 12. Team Member Contributions

| Member | User class | Features owned | SRS / SDS | UI | Code | Review | Testing | Documentation |
|---|---|---|---|---|---|---|---|---|
| Mahir Al Kamal | Resident | | | | | | | |
| Jannatul Ferdus Nishi | Building Manager | Feature 5 — Monthly Bill Generation (BM-03)<br>Feature 13 — Ticket Management (BM-06 and BM-07) | Prepared the Building Manager SRS and SDS for BM-01 through BM-22 | Built the monthly billing and manager-side ticket interfaces | Integrated billing data and implemented ticket assignment, closure, and reopening | Monthly billing reviewed by Mahir Al Kamal<br>Ticket management reviewed by Adika Rahman and Ayesha Siddiqa | Checked billing validation and ticket status transitions | Wrote use case narratives and created 7 use case diagrams and 3 state diagrams |
| Tawhid | Security Guard | | | | | | | |
| Ayesha Siddiqa | Committee Member | Feature 4 — Charge Rates (CM-01)<br>Feature 9 — Expenses (BM-08 and CM-02)<br>Feature 10 — Monthly Fund Summary (BM-12 and RES-05) | Prepared the Committee Member SDS: use cases, narratives, and state diagrams | Built the rates, expense, opening balance, and fund summary pages, and the Fund card on the manager and committee homes | Implemented the rate, expense, opening balance, fund summary, and publish services, with routes and migrations | Reviewed the Ticket Management (Feature 13) pull requests | Wrote unit tests for the services and fund pages | Wrote test cases for CM-01, BM-08, CM-02, BM-12, and RES-05 |
| Adika Rahman | Maintenance Staff | | | | | | | |

## Details per member

### Mahir Al Kamal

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

### Tawhid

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