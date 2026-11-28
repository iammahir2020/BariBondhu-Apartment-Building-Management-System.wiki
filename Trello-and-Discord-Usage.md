# 3. Trello and Discord Usage

We use **Trello** to plan and track the work and **Discord** to talk about it. Every piece of work starts as a Trello
card with its members and a due date. The discussion, drafts and file sharing for it happen in the matching Discord
channel, and the agreed final version goes to GitHub and this wiki.

## 3.1 Trello

Board: [Apartment Building Manager – CSE 451](https://trello.com/b/eChz8VrJ) (private to the team).

### Board overview

![Trello board on 17 November 2026](images/trello-discord/trello-board-2026-11-17.png)

The board has a **TODO / Doing / Done** set of lists for each phase of the project: SRS, User Story, SDS, Decisions
and UI Design. Each card shows its members, due date and checklist progress, so anyone can see at a glance who is
doing what and how far along it is.

On 17 November every TODO and Doing list is empty: 14 SRS cards, 6 user story cards, 8 SDS cards, 5 decision cards and
the UI prototype card are all in Done.

### The board a week earlier

![Trello board on 10 November 2026](images/trello-discord/trello-board-2026-11-10.png)

On 10 November three SDS cards were still in **TODO (SDS)** with red, overdue dates: the Security Guard part, the
merged DFD and the final consistency check.

![Final SDS consistency check card on 10 November, still in TODO](images/trello-discord/trello-card-sds-check-todo.png)

The *Final SDS consistency check* card had all five members on it and a four-item checklist (same story IDs, same
state names, one diagram style, one narrative format) at 0%.

![SDS lists on 17 November](images/trello-discord/trello-sds-lists-2026-11-17.png)

By 17 November all three had moved to **Done (SDS)**, along with the new System Administrator card. The consistency
check card was moved from TODO (SDS) to Done (SDS) on 15 November at 3:30 pm, once every SDS part had been checked
against the SRS.

### Each member moves their own cards

Every member had a card for their own user class with the same checklist, *SRS parts for this user*: stories with
confirmation (3.1), user class entry (2.1), user needs (2.2), 1–2 risks (1.5) and NFRs (3.2). The activity log on each
card shows its owner moving it along and ticking items off as the work got done.

![Activity log of the Building Manager user stories card](images/trello-discord/trello-activity-building-manager.png)

Nishi (Building Manager) moved the card from TODO to **Doing** on 12 October, ticked the risks on 13 October, the user
class entry and user needs on 14 October and the stories on 16 October, and moved it to **Done** on 17 October.

![Activity log of the Security Guard user stories card](images/trello-discord/trello-activity-security-guard.png)

Tawhid (Security Guard) moved the card to **Doing** on 11 October, ticked the stories the same afternoon, un-ticked
them again while the work was still going on, and finished the remaining items and moved the card to **Done** on
16 October.

![Activity log of the Committee Member user stories card](images/trello-discord/trello-activity-committee-member.png)

Ayesha (Committee Member) moved the card to **Doing** on 16 October, ticked all five checklist items on 22 October and
moved it to **Done** the same evening.

![Activity log of the Maintenance Staff user stories card](images/trello-discord/trello-activity-maintenance-staff.png)

Adika (Maintenance Staff) moved the card from Doing to **Done** on 25 October and ticked all five checklist items a
couple of minutes later.

![Activity log of the Resident user stories card](images/trello-discord/trello-activity-resident.png)

Mahir (Resident) moved the card to **Doing** on 10 October, finished all five checklist items on 14 October and moved
it to **Done** the same evening.

### Meetings and decisions on cards

![Team meeting card with four members](images/trello-discord/trello-card-team-meeting.png)

Team meetings are cards too. *Team meeting: review and finalise all user stories* has four members on it and the
meeting's date (11 October) as its due date, marked Complete, so the board also records when we met.

![Decision card for the programming language and frameworks](images/trello-discord/trello-card-decision-language.png)

For each technology decision the card description holds the options we considered, the decision and the reasons. The
card above is the language and frameworks decision, with all five members on it and a due date of 10 November. The
full write-up is in `docs/decisions.md` and on the [[Architectural Pattern]], [[Coding Standards]] and
[[Source Code Documentation Tool]] pages.

### The sprint boards for the code (21–28 November)

![Sprint 1 lists on 28 November: 88 cards in Done, nothing left in To do, Doing or Review](images/trello-discord/trello-sprint1-2026-11-28.png)

![Sprint 2 lists on 28 November: 56 cards in Done, nothing in Doing or Review](images/trello-discord/trello-sprint2-2026-11-28.png)

When coding started we added a **To do / Doing / Review / Done** set of lists for each of the two sprints: Sprint 1
from 21 November and Sprint 2 from 25 November, with 28 November as a buffer day before the demo. Every ticket in
`docs/sprint-plan/feature-tickets.md` is one card, named with its ticket ID, for example *BB-1802 Service: record an
exit · Exit and visitors inside*. Each card's description gives the owner, the feature and its stories, the start and
due dates, the tickets it waits for, and who reviews the feature's pull request, and each member has a coloured label.

The cards follow the work. A member moves a card to **Doing** when they start the ticket, to **Review** when its pull
request is open, with the pull request's link in a comment, and to **Done** when it is merged. Every night at 23:00 we
met on Discord for a short stand-up (what I finished, what I start next, what blocks me) with the board open.

On 28 November the two sprints have **155 cards**: 88 done in Sprint 1 and 56 in Sprint 2, and nothing left in Doing
or Review. The 11 still in Sprint 2 · To do are the features we left out of Release 1 to finish the rest for the demo
(announcements, BB-2104 to BB-2109, and reporting an extra problem, BB-1502 to BB-1505) and the demo rehearsal card,
BB-0009, for 29 November.

The board also recorded a handover. On 28 November the guest exit and Visitors inside tickets (BB-1802 to BB-1806)
were still in To do, so Mahir took them over from Tawhid to finish the gate flow for the demo. He wrote on BB-1802
why and what it built on, moved the cards through Doing and Review with the pull request's link (#107) on BB-1806, and
to Done once it merged.

![The handover comment on BB-1802](images/trello-discord/trello-card-handover-bb1802.png)

## 3.2 Discord

Server: **Swe project**. Under *Information* there is one channel per part of the project: `#srs`, `#user-story`,
`#documents-of-project`, `#uml-diagram`, `#dfd`, `#state-diagram`, `#use-case` and `#code-implementation`. `#general`
is for everything else, and the *Project discussion* voice channel is for calls.

### Reviewing the SRS together in #srs

![SRS v1.2 update in the srs channel](images/trello-discord/discord-srs-channel.png)

When the SRS parts were being combined (9 November), the changes for v1.2 were posted in `#srs` with a list of what
each member had to check in their own part: Nishi (Building Manager), Adika (Maintenance), Tawhid (Security Guard) and
Ayesha (Committee Member). Nishi replied the same day: "I'm fixing my part" ("Vaiya ami amar part ta thik kore
dicchi").

### Tracking progress in #use-case

![Use case narrative progress in the use-case channel](images/trello-discord/discord-use-case-channel.png)

Each member posted in `#use-case` when their use case narratives were done: Nishi listed the 14 Building Manager use
cases on 27 October, followed by the Resident (28 October), Security Guard and Maintenance Staff (11 November) and
Committee Member (12 November) parts. This channel shows when each part of the SDS was finished and by whom.

### Announcing merged work and decisions in #general

![SRS v1.3 merge announcement in general](images/trello-discord/discord-general-srs-v1-3.png)

When SRS v1.3 was merged (15 November), the announcement linked the pull request (#7), summarised the changes to the
format and structure, and recorded a change to a technology decision: Supabase (PostgreSQL) with Drizzle instead of
MongoDB, and Supabase Auth instead of Auth.js.

### Coordinating GitHub work

![Coordinating uploads to GitHub in general](images/trello-discord/discord-general-coordination.png)

`#general` is also where we sort out how work gets into the repository. The GitHub collaborator invitation was shared
on 11 November. On 13–14 November Ayesha (Shasiqa on Discord) asked where to put the Committee Member SDS work, was told to add a folder
for that user class in the SDS folder, and then shared the document and diagrams.
