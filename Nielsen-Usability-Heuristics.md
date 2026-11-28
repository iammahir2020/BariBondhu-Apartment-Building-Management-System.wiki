# 8. Nielsen's Usability Heuristics

We evaluated the UI prototype (see [[UI Design]]) against Nielsen's 10 usability heuristics, found real problems,
fixed them in the prototype, and checked again. On 28 November, with every Release 1 feature built, we ran the same
checks on the real app (8.5).

## 8.1 Tools and plugins used

No tool can score a design against Nielsen's heuristics on its own, so we combined a manual heuristic evaluation with
tools that give evidence for specific heuristics.

| Tool | What it is | What we used it for |
|---|---|---|
| **Heuristic evaluation checklist** | Each screen walked through against the 10 heuristics, as in the course's usability lecture | The main evaluation (8.3) |
| **Google Lighthouse** 13.6 | Built into Chrome DevTools; also runs from the command line | Accessibility and best-practice scores for one screen per user class |
| **axe-core** 4.14 (Deque) | The accessibility engine behind the axe DevTools browser extension | Checked all 39 prototype screens and listed every failing element |
| **Chrome device emulation** | DevTools device toolbar | Every phone screen at 360 px width, checked for sideways scrolling (NFR-23) |
| **Large-text check** | Every font size on the screen scaled to 150% | Whether anything is cut off when a user enlarges the phone's text (NFR-23) |

## 8.2 How the tools find usability issues

- **The checklist** makes us look at each screen from the user's side: does the guard know the entry was saved? Can
  the resident undo a cancelled pass? Is the wording the user's, not ours? It finds design problems that no tool can
  measure.
- **Lighthouse and axe** read the page itself and report concrete failures: buttons without a name, text with too
  little contrast, missing headings and landmarks. Each failure points at the exact element, so it can be fixed
  straight away. These support **consistency and standards** (4), **visibility of system status** (1) and
  **recognition rather than recall** (6): a button that a screen reader or voice control cannot name is invisible or
  unusable for some users.
- **The 360 px and 150% text checks** show whether the design still works for users with small phones or poor
  eyesight, which matters for **flexibility** (7) and **aesthetic and minimalist design** (8): a crowded top bar
  pushed the Emergency button off the screen.

## 8.3 Evaluation against the 10 heuristics

| # | Heuristic | How the design follows it | Issue found | Change made |
|---|---|---|---|---|
| 1 | Visibility of system status | Payment pending banner while the gateway confirms; "Saved at 7:42 pm" after a ticket update; badges show every status | The guard's disabled Check button had too little contrast (3.8:1, needs 4.5:1), so its state was hard to read (Lighthouse, axe) | Darker text on disabled buttons, now above 4.5:1 |
| 2 | Match between system and the real world | Bangla gate screens with Bangla digits; "Me too" for following a neighbour's fault; real-world words like "Carried forward" | Maintenance screens are only in English, although maintenance staff prefer Bangla | Planned for the real app: the Bangla switch on every screen (NFR-22) |
| 3 | User control and freedom | Cancel pass, cancel a fault report, back arrow on every screen, Switch guard at shift change | The Emergency screen's back arrow always returns to the Resident home, whoever opened it | Planned for the real app: back returns to the screen the user came from |
| 4 | Consistency and standards | One set of badges, buttons and colours on every screen; red only for Emergency | The language and Switch guard buttons announced a different name from the text they show, so "tap বাং" in voice control did nothing (14 screens); 9 screens had no main heading; laptop screens had no main landmark; empty table headers (axe, Lighthouse) | Button names now include the visible text; one level-1 heading per screen; main landmark on the content area; table headers named "Actions" |
| 5 | Error prevention | Guest count limited to 1–20 with plus and minus buttons; Pay disabled while a payment is pending; Publish disabled until the month ends | None found | — |
| 6 | Recognition rather than recall | A fixed list of common-area places; quick choices like "Today, next 6 hours"; recent passes and repairs on the home screen | The photo button on Report a fault had no name, so a screen reader announced only "button" (axe, critical) | Named "Add a photo" |
| 7 | Flexibility and efficiency of use | Guard keypad and QR scan; quick time choices for guest passes; dashboard "Needs you now" for the manager | With text at 150%, the Committee home's top bar pushed the Emergency button off the screen (large-text check) | The building name shrinks instead, and the Emergency and language buttons always keep their full size |
| 8 | Aesthetic and minimalist design | One main action per screen at the gate; secondary details in small grey text | Same as 7: the top bar was too crowded at large text sizes | Same fix as 7 |
| 9 | Help users recognize, diagnose and recover from errors | Messages say what went wrong and what to do next, worded as in the SRS: "Check the visit times", "Pass not valid" with the reason, "Ask the flat on the intercom" | None found | — |
| 10 | Help and documentation | Hint text under fields ("1 to 20 people", "A pass lasts at most 24 hours"); a short explanation at the top of complex screens | The Bangla switch works only on the Resident home in the prototype, so other screens can't be checked in Bangla yet | Planned for the real app (NFR-22) |

## 8.4 Evidence

### Lighthouse: Security Guard screen, before and after

![Lighthouse before: accessibility 96, contrast failure on the Check button](images/nielsen/lighthouse-guard-before-detail.png)

Before: accessibility **96**. Lighthouse flagged the disabled Check button (`যাচাই করুন Check`) for low contrast.

![Lighthouse after: accessibility 100](images/nielsen/lighthouse-guard-after.png)

After the fix: accessibility **100**.

Lighthouse results on one screen per user class:

| Screen | Before | After |
|---|---|---|
| Resident home | 100 | 100 |
| Resident new guest pass | 100 | 100 |
| Guard check a pass | 96 | 100 |
| Maintenance ticket details | 100 | 100 |
| Committee decide an expense | 100 | 100 |
| Manager dashboard | 98 | 100 |

Best practices scored 100 on all six, before and after.

### Large text: Committee home at 150%

<table>
<tr><td><img src="images/nielsen/committee-home-150-before.png" width="260" alt="Before: Emergency button cut off"></td>
<td><img src="images/nielsen/committee-home-150-after.png" width="260" alt="After: Emergency button fully visible"></td></tr>
<tr><td>Before: the Emergency button is cut off at the right edge.</td>
<td>After: the building name shrinks and the Emergency button stays fully visible, as NFR-16 requires.</td></tr>
</table>

### axe: all 39 prototype screens

| Issue | Impact | Screens | Status |
|---|---|---|---|
| Visible text not part of the button's accessible name | Serious | 14 | Fixed |
| No level-1 heading | Moderate | 9 | Fixed |
| No main landmark | Moderate | 12 | Fixed |
| Button without a name | Critical | 1 | Fixed |
| Text contrast too low | Serious | 3 | Fixed |
| Empty table header | Minor | 4 | Fixed |
| Content outside a landmark | Moderate | 39 | Not an app issue: it is the grey prototype bar ("← All screens"), which the real app does not have |

Every phone screen also passed the 360 px check with no sideways scrolling.

## 8.5 The built app (28 November)

We repeated the checks on the real app, logged in as each user class with the demo accounts:

- **axe-core 4.14.1** on **26 screens**, every main screen of every role, each checked after its data had loaded.
- **360 px** for every screen, and **150% text** on the 18 phone screens, looking for sideways scrolling and for the
  Emergency button being pushed off the screen.
- The **heuristic checklist** again, walking each role's main journey from start to finish, for example a guest pass
  from creation to the guests leaving.

### axe on 26 screens

23 of the 26 screens had no axe issue.

| Issue | Impact | Screen | What it is | Status |
|---|---|---|---|---|
| Text contrast too low | Serious | Guard: My shifts (3 places) | Grey hint text (`text-gray-500`) on white is below 4.5:1 | Fixed: the theme's muted text colour |
| Text contrast too low | Serious | Manager: Guard shifts (2 places) | The amber "No guard planned" text on its light amber box | Fixed: the theme's warning colours, as on the badges |
| Landmark not unique | Moderate | Manager: Expenses | The page's form panel is a second unnamed side region next to the side menu, so a screen reader can't tell them apart | Fixed: the panel is named after its heading |

### 360 px and 150% text

| Check | Result |
|---|---|
| 360 px, all 26 screens | No sideways scrolling, except **Manager: Expenses**, whose table didn't turn into cards on a phone. Fixed: one card per expense on phones |
| 150% text, 18 phone screens | No sideways scrolling, except **Committee: Charge rates** and **Committee: Approve expenses**. Fixed: the amount box and the Approve and Reject buttons wrap onto a new line when there's no room |
| Emergency button at 150% text | Fully visible on every screen. The fix from the prototype (7 and 8 in 8.3) holds in the real app |

### Against the 10 heuristics

| # | Heuristic | How the built app follows it | Issue found |
|---|---|---|---|
| 1 | Visibility of system status | Every list and page shows a grey placeholder shaped like its content while loading, and adds "Still loading…" after 5 seconds; "1 guest has been checked in" and "1 person left. 2 still inside." after each gate action; the notifications bell shows how many are unread | The low-contrast grey text on My shifts (axe) |
| 2 | Match between system and the real world | "Me too", "Overstayed", "Entered later (paper register)", amounts in taka | Bangla moved to a later release, so the guard and maintenance screens are in English only |
| 3 | User control and freedom | Cancel a pass or a fault report; "Keep the pass" and "Keep inside" next to each confirm; Record exit can be done for some of a party | None found |
| 4 | Consistency and standards | One header, menu, badge set and loading placeholder on every screen; one main landmark per page | Manager: Expenses has two unnamed side regions (axe) |
| 5 | Error prevention | Exit count limited from 1 to the number inside; the Close ticket dialog says a Closed ticket can't be reopened; Publish waits until the month has ended | None found |
| 6 | Recognition rather than recall | The guest pass list under the form, so an old code can be found again; the guard sees name, flat and remaining guests before letting anyone in | None found |
| 7 | Flexibility and efficiency of use | Quick time choices for passes; "Needs you now" links straight to the tickets; Record exit starts at everyone inside | Committee: Charge rates and Approve expenses scroll sideways at 150% text |
| 8 | Aesthetic and minimalist design | One main action per screen at the gate; the Inside tab shows only what the guard needs | Manager: Expenses table doesn't stack on a phone |
| 9 | Help users recognize, diagnose and recover from errors | SRS wording: "No guests from this pass are inside", "Only 2 guests from this pass are inside.", "Pass not valid" with the reason | None found |
| 10 | Help and documentation | Hint text under fields; "Only guest pass visitors are listed. Walk-in visitors go in the paper register." on Inside; "Only the manager can change shifts" on My shifts | None found |

The prototype check left three things for the real app. The Emergency screen's Back now takes each user to their own
home, so a guard no longer lands on the Resident home (3 in 8.3), although it goes home rather than to the exact screen
they came from. The Bangla switch on every screen (2 and 10 in 8.3) is still open: it moved to a later release with
SRS v1.7, and the guard screens are in English until then.

### After the fixes

We fixed the issues above in one pull request and checked again, this time on 30 screens and with 150% text on the
manager and administrator screens as well. axe found **no issues on any of the 30**. Two more manager screens, Guard
shifts and Fund summary, turned out to scroll sideways at 150% text on a phone; both were fixed in the same pull
request, by letting their date fields shrink and by one rule in the app frame that lets every page shrink to the
screen. One is still open: the manager's **Monthly bills** page scrolls sideways at 150% text on a phone.
