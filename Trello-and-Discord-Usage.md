# 3. Trello and Discord Usage

We use **Trello** to plan and track the work and **Discord** to talk about it. Every piece of work starts as a Trello
card with its members and a due date. The discussion, drafts and file sharing for it happen in the matching Discord
channel, and the agreed final version goes to GitHub and this wiki.

## 3.1 Trello

Board: [Apartment Building Manager – CSE 451](https://trello.com/b/eChz8VrJ) (private to the team).

### Board overview

![Trello board on 10 November 2026](images/trello-discord/trello-board-2026-11-10.png)

The board has a **TODO / Doing / Done** set of lists for each phase of the project: SRS, User Story, SDS and
Decisions, with UI Design added later. Each card shows its members, due date and checklist progress (for example
4/5 or 5/5), so anyone can see at a glance who is doing what and how far along it is.

This screenshot is from 10 November. The SRS, user story and decision cards are in their Done lists. Three SDS cards
are still in **TODO (SDS)** with red, overdue dates: the Security Guard part, the merged DFD and the final consistency
check were not finished yet.

### A card from start to finish

![Final SDS consistency check card on 10 November, still in TODO](images/trello-discord/trello-card-sds-check-todo.png)

On 10 November the *Final SDS consistency check* card was still in **TODO (SDS)**: all five members on it, due date
overdue, and its four-item checklist (same story IDs, same state names, one diagram style, one narrative format) at
0%. The card's history shows it was moved from **TODO (SDS)** to **Done (SDS)** and marked complete on
15 November 2026 at 3:30 pm, once every SDS part had been checked against the SRS.

### Cards with members, due dates and checklists

![Write user stories – Resident card](images/trello-discord/trello-card-user-stories-resident.png)

Each member had a card for their own user class. This is the Resident one: one member, a due date marked
**Complete**, and a checklist named *SRS parts for this user* listing the five things each member had to write
(stories with confirmation, user class entry, user needs, risks, NFRs), all ticked. The activity log on the right
records when the card was created.

![Team meeting card with four members](images/trello-discord/trello-card-team-meeting.png)

Team meetings are cards too. *Team meeting: review and finalise all user stories* has four members on it and the
meeting's date (11 October) as its due date, marked Complete, so the board also records when we met.

### Decisions recorded on cards

![Decision card for the programming language and frameworks](images/trello-discord/trello-card-decision-language.png)

For each technology decision the card description holds the options we considered, the decision and the reasons. The
card above is the language and frameworks decision, with all five members on it and a due date of 10 November. The
full write-up is in `docs/decisions.md` and on the [[Architectural Pattern]], [[Coding Standards]] and
[[Source Code Documentation Tool]] pages.

## 3.2 Discord

Server: **Swe project**. Under *Information* there is one channel per part of the project: `#srs`, `#user-story`,
`#documents-of-project`, `#uml-diagram`, `#dfd`, `#state-diagram`, `#use-case` and `#code-implementation`. `#general`
is for everything else, and the *Project discussion* voice channel is for calls.

### Reviewing the SRS together in #srs

![SRS v1.2 update in the srs channel](images/trello-discord/discord-srs-channel.png)

When the SRS parts were being combined (9 November), the changes for v1.2 were posted in `#srs` with a list of what
each member had to check in their own part: Nishi (Building Manager), Adika (Maintenance), Tawhid (Security Guard) and
Ayesha (Committee Member). Nishi replied the same day that she was fixing her part ("Vaiya ami amar part ta thik kore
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
on 11 November. On 13–14 November Ayesha (Shasiqa on Discord) asked where to put her Committee Member SDS work, was told to add a folder
for her user class in the SDS folder, and shared her document and diagrams.

## 3.3 Time tracking (Toggl)
_If used._
