# 7. UI Design

These screens are from our clickable prototype (`docs/ui-prototype/` in the repository). We designed every key screen
for all six user classes before writing code, so the team agreed on layouts, wording and flows first. The real app is
built from these designs with shadcn/ui and Tailwind CSS. Sections 7.3 to 7.9 show the prototype; section 7.10 shows
the same screens in the built app on 28 November, and what changed between the two.

To try the prototype, open `docs/ui-prototype/index.html` in a browser. Links follow the real journeys, for example
Home → Pay → Receipt, or guest pass code → Pass valid → Record entry.

## 7.1 Design approach

- **The right device for each user.** Residents, guards, committee members and maintenance staff use phones, so their
  screens are designed for a 360 px wide phone. The manager and the administrator work on a laptop, so their screens
  have a sidebar and wider tables (they stack on a phone).
- **Bangla first at the gate.** Few guards type English comfortably, so the guard screens are in Bangla with a small
  English hint under each label, and need almost no typing: a number keypad, plus and minus buttons, one big action
  button.
- **Bangla and English everywhere.** Every screen has a language button (NFR-22).
- **Large, safe touch targets.** Buttons are at least 48 × 48 px, and screens stay usable with the phone's text size
  at 150% (NFR-23).
- **Emergency is always two taps away.** Every screen except the administrator's has a red Emergency button in the
  top bar (NFR-16).
- **Wording from the SRS.** Status names and error messages are the ones in the SRS, for example "Payment pending",
  "Pass not valid" and "Check the visit times" (NFR-25).

## 7.2 Design system

![Design system page of the prototype](images/ui-design/design-system.png)

One set of colours, type and components is used on every screen. Teal is the brand colour, and red is kept for
Emergency only. English uses Inter and Bangla uses Hind Siliguri. Amounts and pass codes use tabular figures so they
line up. Each status (for example Unpaid, Awaiting verification, Paid, Overdue) always has the same badge colour, so
users learn it once. These colours and components become the shadcn/ui theme in the real app.

## 7.3 Shared screens

<table>
<tr><td><img src="images/ui-design/shared-login.png" width="240" alt="Log in"></td>
<td><img src="images/ui-design/shared-emergency.png" width="240" alt="Emergency numbers"></td></tr>
<tr><td><b>Log in.</b> Everyone logs in with the username and password the manager gave them. After five wrong
passwords the phone shows how long to wait. Forgot password sends a reset link, or tells users without an email to
ask the manager.</td>
<td><b>Emergency numbers.</b> 999 always comes first, then the guard desk and the manager, each with a one-tap Call
button. After calling, "Log it for repair" creates an Urgent ticket.</td></tr>
</table>

## 7.4 Resident

<table>
<tr><td><img src="images/ui-design/resident-home.png" width="240" alt="Resident home"></td>
<td><img src="images/ui-design/resident-home-bangla.png" width="240" alt="Resident home in Bangla"></td>
<td><img src="images/ui-design/resident-dues.png" width="240" alt="Dues"></td></tr>
<tr><td><b>Home.</b> An urgent announcement is pinned at the top. Below it are this month's bill with Pay now, quick
actions (new guest pass, report a fault, fund summary, rate services), and the latest guest pass and repair.</td>
<td><b>Home in Bangla.</b> The same screen after tapping the language button, with Bangla digits for money.</td>
<td><b>Dues.</b> The bill broken down by charge, with the total and due date. Pay online, or record a cash or bank
payment. While a payment is pending, both buttons are disabled.</td></tr>
<tr><td><img src="images/ui-design/resident-guest-pass-new.png" width="240" alt="New guest pass"></td>
<td><img src="images/ui-design/resident-guest-pass-code.png" width="240" alt="Guest pass code"></td>
<td><img src="images/ui-design/resident-report-fault.png" width="240" alt="Report a fault"></td></tr>
<tr><td><b>New guest pass.</b> Guest name, how many people (1 to 20, with plus and minus buttons) and the time
window, with quick choices like "Today, next 6 hours".</td>
<td><b>Guest pass.</b> The 6-digit code and QR code to share with the guests, how many have arrived, and Cancel
pass.</td>
<td><b>Report a fault.</b> Emergencies first (they show 999 and the building numbers). Then inside the flat or a
common area, the kind of fault and a description. If a neighbour already reported the same problem, "Me too" follows
that ticket instead.</td></tr>
<tr><td><img src="images/ui-design/resident-tickets.png" width="240" alt="My repairs"></td><td></td><td></td></tr>
<tr><td><b>Repairs.</b> Each ticket with its status and a timeline of what happened. A ticket nobody else follows can
be cancelled while it is still Reported.</td><td></td><td></td></tr>
</table>

## 7.5 Security Guard

<table>
<tr><td><img src="images/ui-design/guard-check-pass.png" width="240" alt="Check a pass"></td>
<td><img src="images/ui-design/guard-pass-valid.png" width="240" alt="Pass valid"></td>
<td><img src="images/ui-design/guard-pass-invalid.png" width="240" alt="Pass not valid"></td></tr>
<tr><td><b>Check a pass.</b> A big number keypad for the 6-digit code, or scan the QR code. The top bar shows who is
on duty and a Switch guard button for shift changes.</td>
<td><b>Pass valid.</b> Guest name, flat, how many were approved and how many can still enter. The guard picks how
many are arriving now and records the entry; the flat gets a notice.</td>
<td><b>Pass not valid.</b> The reason (expired, cancelled, not yet valid, no pass, fully used) in Bangla and English,
and what to do next: ask the flat on the intercom.</td></tr>
<tr><td><img src="images/ui-design/guard-visitors-inside.png" width="240" alt="Visitors inside"></td>
<td><img src="images/ui-design/guard-shifts.png" width="240" alt="My shifts"></td><td></td></tr>
<tr><td><b>Visitors inside.</b> Every pass with guests still inside, with Record exit on each. Guests who stayed past
their pass are marked Overstayed.</td>
<td><b>My shifts.</b> The guard's shifts for the next 7 days, including night shifts that end the next morning.
Only the manager can change them.</td><td></td></tr>
</table>

## 7.6 Building Manager

![Manager dashboard](images/ui-design/manager-dashboard.png)

**Dashboard.** "Needs you now" lists what is waiting: late tickets nobody is assigned to, cash payments to check,
overpayments to refund and gaps in the guard rota. Below are this month's collection, flats past due, open tickets
and expenses waiting for the committee, and the latest activity.

![Monthly bills](images/ui-design/manager-bills.png)

**Monthly bills.** Makes every flat's bill for a month from the committee's rates, with a due date, and lists this
month's bills by status. An Unpaid bill can be corrected with a reason; a Paid one is fixed on next month's bill.

![Tickets](images/ui-design/manager-tickets.png)

**Tickets.** All fault tickets in one list. Rows reported more than 24 hours ago (1 hour if urgent) with nobody
assigned, or past their due date, are shown in red. The panel on the right assigns a ticket to a staff member with a
priority, due date and instructions.

![Guard shifts](images/ui-design/manager-shifts.png)

**Guard shifts.** The next 7 days by shift, with gaps in red. Adding a shift that overlaps the same guard's other
shift is refused with a clear message.

![Fund summary](images/ui-design/manager-fund.png)

**Fund summary.** The month's opening balance, money collected, money spent (approved expenses only) and the closing
balance. It can only be published once the month has ended.

![Announcements](images/ui-design/manager-announcements.png)

**Announcements.** Write a message to all residents, one block or one floor. Urgent ones stay pinned on residents'
home screens until a set time.

![Emergency numbers](images/ui-design/manager-emergency.png)

**Emergency numbers.** The manager keeps the guard-desk and manager numbers up to date; 999 cannot be changed. The
same page holds the list of common-area places residents choose from when reporting a fault.

## 7.7 Committee Member

<table>
<tr><td><img src="images/ui-design/committee-home.png" width="240" alt="Committee home"></td>
<td><img src="images/ui-design/committee-expense.png" width="240" alt="Decide an expense"></td>
<td><img src="images/ui-design/committee-rates.png" width="240" alt="Charge rates"></td></tr>
<tr><td><b>Home.</b> Everything to check before the meeting: expenses waiting for a decision, last month's fund
figures, late tickets and the average feedback rating.</td>
<td><b>Decide an expense.</b> The amount, receipt photo, category and note, with Approve or Reject. Rejecting needs a
reason, which the manager sees.</td>
<td><b>Charge rates.</b> Enter the rates agreed at the meeting and the meeting date. Bills already made keep their
old rates, and the rate history shows every change.</td></tr>
</table>

## 7.8 Maintenance Staff

<table>
<tr><td><img src="images/ui-design/maintenance-tickets.png" width="240" alt="My tickets"></td>
<td><img src="images/ui-design/maintenance-ticket-detail.png" width="240" alt="Ticket details"></td>
<td><img src="images/ui-design/maintenance-extra-problem.png" width="240" alt="Report an extra problem"></td></tr>
<tr><td><b>My tickets.</b> Only the tickets assigned to this staff member, urgent first and then by due date, with
overdue ones marked.</td>
<td><b>Ticket details.</b> The problem, photo, place, when someone is home and the manager's instructions. Buttons
move the ticket to In progress, On hold or Fixed, and work notes record what was done. The resident's phone number is
never shown.</td>
<td><b>Report an extra problem.</b> A problem found during a repair becomes a new ticket marked Found by staff, linked
to the current one.</td></tr>
</table>

## 7.9 System Administrator

![Building setup](images/ui-design/admin-setup.png)

**Building setup.** A three-step setup: the building, its blocks and flats (with a preview of the flat numbers), and
the manager's account. If the manager leaves, the administrator replaces the account and all past records are kept.

## 7.10 The built app

Screenshots of the real app on 28 November, logged in with the demo accounts. Phone screens are 390 px wide; the
manager and administrator screens are at a laptop's 1280 px, where the dark side menu appears. On a phone, the same
pages use the top bar and the bottom menu instead.

### What changed from the prototype

- **Bangla moved to a later release.** In SRS v1.7 we moved Bangla out of Release 1 to finish every feature in English
  first. The language button is still in the top bar on every screen and says that Bangla is coming. This also means
  the guard screens are in English for now, which goes against the "Bangla first at the gate" goal in 7.1.
- **The guard types the code.** The gate screen has a code field instead of the big keypad and QR scan, and no Switch
  guard button; each guard logs in on the gate phone. The guard has three tabs: Check a pass, Inside and My shifts.
- **Left out of Release 1:** announcements (the manager page and the pinned notice on the resident home), the cash and
  bank payment claims (residents pay online through the simulated gateway), the maintenance staff's "Report an extra
  problem", and the committee's feedback rating. The administrator's building setup is read-only, since the building
  was set up once for the demo.
- **Added while building:** a notifications bell with an unread count on every screen and a Notifications page, the
  list of a household's guest passes under the new pass form, grey loading placeholders shaped like the content, and
  the Inside tab for the guard.

### Resident

<table>
<tr><td><img src="images/ui-design/app/resident-home.png" width="240" alt="Resident home"></td>
<td><img src="images/ui-design/app/resident-dues.png" width="240" alt="Dues"></td>
<td><img src="images/ui-design/app/resident-guest-passes.png" width="240" alt="New guest pass and Your passes"></td></tr>
<tr><td><b>Home.</b> This month's bill, quick actions for a new guest pass and a fault report, and the latest pass
and repair.</td>
<td><b>Dues.</b> Each bill with its charges; a paid one links to its receipt.</td>
<td><b>Guests.</b> The new pass form, with the household's passes below it: open ones first, then earlier ones.</td></tr>
<tr><td><img src="images/ui-design/app/resident-guest-pass-code.png" width="240" alt="Guest pass"></td>
<td><img src="images/ui-design/app/resident-report-fault.png" width="240" alt="Report a fault"></td>
<td><img src="images/ui-design/app/resident-tickets.png" width="240" alt="Repairs"></td></tr>
<tr><td><b>Guest pass.</b> The code and QR code, Share and Cancel, and "2 of 3 guests came in" once the guard records
the entry.</td>
<td><b>Report a fault.</b> The emergency buttons first, then the same choices as the prototype.</td>
<td><b>Repairs.</b> The open ticket with its progress steps, and the others below it.</td></tr>
<tr><td><img src="images/ui-design/app/resident-fund.png" width="240" alt="Fund summary"></td>
<td><img src="images/ui-design/app/shared-notifications.png" width="240" alt="Notifications"></td>
<td><img src="images/ui-design/app/shared-emergency.png" width="240" alt="Emergency numbers"></td></tr>
<tr><td><b>Fund summary.</b> Totals only, never which flats owe money. It says "Not ready yet" until the manager
publishes a month.</td>
<td><b>Notifications.</b> Ticket changes and guest arrivals, newest first; the bell shows how many are unread.</td>
<td><b>Emergency numbers.</b> 999 first, then the building numbers the manager keeps up to date.</td></tr>
</table>

### Security Guard

<table>
<tr><td><img src="images/ui-design/app/guard-check-pass.png" width="240" alt="Check a pass"></td>
<td><img src="images/ui-design/app/guard-visitors-inside.png" width="240" alt="Visitors inside"></td>
<td><img src="images/ui-design/app/guard-shifts.png" width="240" alt="My shifts"></td></tr>
<tr><td><b>Check a pass.</b> The code, then the pass details with how many can still come in, and the entry form
below (with "Entered later" for the paper register).</td>
<td><b>Inside.</b> Every pass with guests still inside, Overstayed ones first, with Record exit on each.</td>
<td><b>My shifts.</b> The guard's shifts for the next 7 days, with the current one marked On duty.</td></tr>
</table>

### Building Manager

![Manager dashboard](images/ui-design/app/manager-dashboard.png)

**Dashboard.** "Needs you now" with late and overdue tickets, then this month's collection, open tickets, expenses
waiting for the committee and the fund summary. Each card opens its page.

![Monthly bills](images/ui-design/app/manager-bills.png)

**Monthly bills.** Make a month's bills, then filter by month and status; each row shows the block and flat.

![Ticket details](images/ui-design/app/manager-tickets.png)

**Tickets.** The list with late and overdue tickets marked, and the selected ticket's details, history and work notes.

![Guard shifts](images/ui-design/app/manager-shifts.png)

**Guard shifts.** The next 7 days with uncovered periods, the planned shifts, and the form to add one.

![Expenses](images/ui-design/app/manager-expenses.png)

**Expenses.** Every expense with its status, and the form to record one for the committee to approve.

![Fund summary](images/ui-design/app/manager-fund.png)

**Fund summary.** The opening balance for the committee to approve, and publishing a month once it has ended.

![Emergency numbers](images/ui-design/app/manager-emergency.png)

**Emergency numbers.** The manager edits the guard-desk and manager numbers; 999 is fixed.

### Committee Member

<table>
<tr><td><img src="images/ui-design/app/committee-home.png" width="240" alt="Committee home"></td>
<td><img src="images/ui-design/app/committee-expenses.png" width="240" alt="Approve expenses"></td>
<td><img src="images/ui-design/app/committee-rates.png" width="240" alt="Charge rates"></td></tr>
<tr><td><b>Home.</b> Expenses waiting for a decision, the current charge rates and the fund summary.</td>
<td><b>Approve expenses.</b> Approve or reject each one; rejecting asks for a reason.</td>
<td><b>Charge rates.</b> The current rates, new rates with the meeting date, and the full history.</td></tr>
</table>

### Maintenance Staff

<table>
<tr><td><img src="images/ui-design/app/maintenance-tickets.png" width="240" alt="My tickets"></td>
<td><img src="images/ui-design/app/maintenance-ticket-detail.png" width="240" alt="Ticket details"></td><td></td></tr>
<tr><td><b>My tickets.</b> Only the tickets assigned to this staff member, with place, category, priority and due
date.</td>
<td><b>Ticket details.</b> The manager's instructions and when someone is home, then Start work, Put on hold (with a
reason) or Mark as fixed, and work notes.</td><td></td></tr>
</table>

### System Administrator

![Building setup](images/ui-design/app/admin-setup.png)

**Building setup.** The building, its blocks and flats, and the manager's account, read-only in Release 1.
