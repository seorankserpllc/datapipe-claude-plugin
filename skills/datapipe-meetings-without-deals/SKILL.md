---
name: datapipe-meetings-without-deals
description: Match last week's Calendly bookings to Pipedrive people and deals through Datapipe, then propose the missing deals and follow-ups. Use weekly when booked meetings never become deals.
---

# Booked meetings without a deal

Most teams link Calendly to Pipedrive and expect every booking to become a deal. Bookings still slip through: the invitee uses a personal email, reschedules, matches two people, or the automation logs an activity but no deal. Calendly knows who booked and whether they showed up; Pipedrive knows people and deals. Matching the week's invitees to people by email, then to their deals, shows each booking that has no current deal, and the useful output is a short list of deals, follow-up calls and notes for the sales meeting to approve.

Before the first tool call, read `references/datapipe-tools.md`. It covers choosing the project, reading safely and proposing changes, and every step below depends on it. Field IDs, example calls and read quirks are in `references/fields.md`.

## Settings

| Setting | Default | Why it matters |
|---|---|---|
| Project | the only project, or ask | Keeps one client's data apart from another's. |
| Calendly hosts | every Calendly connection in the project | Calendly returns only the events that involve the connected user, so each host who takes sales meetings is its own data source. |
| Pipedrive company | the only connection, or ask | |
| Sales event types | ask on the first run; never assume | Internal 1:1s and interviews don't need deals, and a scheduled run proposes deals. Name them by event name, such as "Product demo". |
| Week | last Monday to Sunday, in UTC | Calendly selects events by start time in UTC. |
| New deal stage | Pipedrive's default when it isn't set | A stage ID from the pipeline the team uses for booked meetings. Only set it if the owner allowed the stage field on deal creation. |
| Follow-up due | 2 working days after the run | When the rebooking or follow-up call is due. |
| Changes on a scheduled run | deals, follow-up calls and notes, only for unambiguous bookings | A deal is proposed only for an active, external booking that matched exactly one person and wasn't marked a no-show. |

**First run with someone in the chat:** confirm the project, hosts and Pipedrive company; show the week's event names with booking counts and ask which are sales meetings; ask whether each meeting took place, because Calendly records a no-show only when the host marks one. Use defaults for the rest. End with the settings line.

**Scheduled run:** never ask questions. If the project or the sales event types are missing, or there are several Pipedrive companies and none is named, stop and reply with one line naming the missing settings and the settings-line format.

## Steps

### 1. Check sources and dates

Call `list_sources`. Calendly and Pipedrive are both required: if either is missing or can't be read, stop and say which, with its add link, and name the week the check would have covered. A stopped run proposes no deals, activities or notes. On a first run, still end with the settings line, filled in with what the person already told you. If one of several Calendly hosts fails, finish with the others and name the host you couldn't read. Work out the week: the most recent Monday to Sunday that has ended, in UTC.

### 2. Read the week's bookings

For each Calendly host:

- `scheduled_events` for the week: event URI, name, status, start, created at, host email. Active and canceled events both come back.
- `event_invitees` for each event (one read per event, passing its URI as `eventId`): invitee email, name, status, rescheduled, previous and replacement invitee URIs, no-show recorded at, created at.

Keep only events whose name is a sales event type. Then set aside, with counts:

- **Rescheduled**: an invitee with `rescheduled` true and a replacement invitee. The replacement is the booking; if it starts after the week, next week's run picks it up. Count each booking once.
- **Canceled**: a canceled invitee that wasn't rescheduled. List them; no change.
- **Internal**: an invitee whose email domain is the host's own domain. Colleagues don't need deals.

### 3. Read Pipedrive

Read `persons` (ID, name, emails, deleted, organization ID), `deals_v2` and `archived_deals` (ID, title, person ID, organization ID, status, created, won at, lost at, incomplete activities). Both are current records, limited to what the connected user's Pipedrive permissions show, so an empty result for a person can mean "can't see", not "doesn't exist". Read archived deals before calling a deal missing: teams archive old deals, and an archived open deal still covers the booking.

### 4. Match each booking

Lowercase and trim the invitee email and every address in each person's emails list, and match exactly. Skip deleted people. Never match on name. Then, for the matched person, a deal **counts** when it's linked to that person and is open, or was won or lost after the invitee booked (won at or lost at later than the invitee's created at). A deal closed before the booking is history, not cover.

Sort each remaining booking into one group, checking in this order:

1. **No matching person.** If exactly one person has the same full name (ignoring case and spaces), propose a note on that person asking the rep to confirm the contact; never add the address or merge. Otherwise the person needs adding, which stays with the team.
2. **Email on several people.** List the people for a merge in Pipedrive. Propose no deal, because it isn't clear which person it belongs to.
3. **No-show.** Calendly holds a no-show record. If the person has an open deal with no incomplete activities, propose a rebooking call on the deal. If the person has no counted deal, propose a person note recording the no-show; never create a deal for a meeting that didn't happen.
4. **Company has a deal.** No counted deal on the person, but the person's organization has an open deal linked to someone else. Propose no deal; list it so the rep links the person or confirms a second deal.
5. **Person without a current deal.** Propose a new deal linked to the person.
6. **Deal found.** A counted deal exists. If it's open with no incomplete activities, propose a follow-up call so the meeting doesn't stall; otherwise no change.

Mark every group-5 and group-6 booking "booked, not confirmed held" unless someone in the chat confirmed it. Missing no-show data only means nobody marked one.

### 5. Propose the changes

Follow the change steps in `references/datapipe-tools.md`. Check `list_change_actions` for the deal fields the owner allowed, and `list_change_requests` so a deal proposed last week and still waiting isn't proposed again.

- **Create a deal** (`pipedrive.deal.create`, record `new`): title `<Person name> · <Event name> <Mon d>`, the person ID, and the stage if set and allowed. Never set a value; the rep does.
- **Schedule an activity** (`pipedrive.deal.activity`, the deal ID): type `call`, due date from the settings, subject "Rebook the <Mon d> <event name>" or "Follow up the <Mon d> <event name>", a one-line note with the booking. A deal created in this run gets its follow-up only after the create succeeds; if it's waiting for approval, next week's run sees it as "Deal found" with nothing scheduled and proposes the call then.
- **Add a note to a person** (`pipedrive.person.note`, the person ID): for a same-name match, "<Name> booked a <event name> on <Mon d> with <email>, an address not on this person. Confirm it's the same contact before adding the address or a deal." For a no-show with no deal, the date and that Calendly marked a no-show.

New deals and activities belong to the connected Pipedrive user until someone reassigns them. Adding new people, merging duplicates, choosing deal owners and values, and confirming meetings with hosts stay with the team. Say so in the report.

## Output

```
**Booked meetings without a deal, <week>** (<project>)
<One or two sentences: active bookings, how many have no deal, no-shows, anything to merge.>

| Group | Bookings | Next step |
(one row per group from step 4, then canceled, rescheduled and internal as counts)

**No deal yet**: invitee, email, meeting start, host, matched person, what's proposed
**No-shows**, **Company has a deal**, **Email on several people**, **Same-name matches**, **Canceled** (only the lists that have rows)

**Changes**: proposed, waiting for approval, done, or recommended.

**Data notes**: week in UTC, hosts read and any that failed, event types counted, row counts, archived deals read, the "booked, not confirmed held" caveat.
```

Keep observations and guesses apart: "grace.liu.home@mailbox.example matches no person" is an observation; "it's Grace Liu from Lumenfold" is a guess for the rep.

If every active booking has a counted deal with something scheduled and nothing failed, reply with one line: active bookings in the week and that all have a deal.

On a first run, finish with the settings line:

```
Run the Datapipe booked meetings without a deal check. Settings: project <name>; Calendly hosts <connections or all>; Pipedrive <company>; sales event types <names or all>; new deal stage <stage ID or default>; follow-up due <working days>.
```

Suggest running it every Monday morning, before the weekly sales meeting: last week's meetings need a deal before the team forgets them.

## Example

`references/example-report.md` shows a complete report on example data. Use it for tone and layout, never for numbers.
