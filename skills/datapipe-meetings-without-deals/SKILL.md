---
name: datapipe-meetings-without-deals
description: Match last week's Calendly bookings to Pipedrive people and deals through Datapipe, then propose the missing deals and follow-ups. Use weekly when booked meetings never become deals.
---

# Booked meetings without a deal

Matches last week's Calendly invitees to Pipedrive people and deals, to find meetings with no current deal.

## Settings
- Calendly hosts: every connection (each returns only its user's events). Pipedrive: the only one, or ask.
- Sales event types, by event name: ask on the first run, never assume.
- Week: last ended Monday to Sunday, UTC, by event start.
- New deal stage: Pipedrive's default. Set a stage ID only if allowed.
- Follow-up due: 2 working days after the run.
- Scheduled changes: deals, calls and notes, unambiguous bookings only. A deal needs an active, external booking matched to exactly one person and not marked a no-show.

First run: show event names with counts, ask which are sales meetings and whether each took place. Scheduled runs never ask. If project or event types are missing, or none of several Pipedrive companies is named, stop and say so in one line.

Run the Datapipe booked meetings without a deal check. Settings: project; Calendly hosts; Pipedrive; sales event types; new deal stage; follow-up due in working days.

## Steps
1. Calendly and Pipedrive are both required. If one is missing or unreadable, stop with the add link, name the week, propose nothing. If one of several hosts fails, name it and use the rest.
2. Per host (`connectionId`), read `calendly` / `scheduled_events` for the week: `uri, name, status, start_time, created_at, host_email`. Keep sales event types. For each event read `event_invitees` with `eventId` = the URI: `event, email, name, status, rescheduled, old_invitee, new_invitee, no_show.created_at, created_at`. Booleans are text. Set aside with counts:
   - Rescheduled: `rescheduled` true and a `new_invitee`. Count the replacement once; if it starts after the week, next week's run takes it. Don't rely on `status` alone.
   - Canceled, not rescheduled: list, no change.
   - Internal: invitee on the host's domain.
3. Read `pipedrive` (current records, no date filter, 20,000 row cap):
   - `persons`: `id, name, emails` (JSON list; compare every `value`), `org_id, is_deleted`.
   - `deals_v2` and `archived_deals`: `id, title, person_id, org_id, status, won_time, lost_time, add_time, undone_activities_count`.
   Never call a deal missing before reading archived ones. Empty can mean no permission.
4. Match lowercased, trimmed emails exactly. Skip deleted people; never match on name. A deal counts if linked to the person and open, or won or lost after the invitee's `created_at`.
5. Group in this order:
   1. No matching person: if exactly one has the same full name, propose a note asking the rep to confirm. Never add the address or merge. Otherwise the team adds them.
   2. Email on several people: list for a merge, no deal.
   3. No-show recorded: open deal with 0 incomplete activities gets a rebooking call; no counted deal gets a person note. Never a deal.
   4. Company has a deal: the organization has an open deal linked to someone else. List for the rep, no deal.
   5. Person without a current deal: propose a deal.
   6. Deal found: if open with 0 incomplete activities, propose a follow-up call; else no change.
   Mark groups 5 and 6 "booked, not confirmed held" unless someone confirmed it. No no-show record only means nobody marked one.
6. Propose:
   - `pipedrive.deal.create` (record `new`): `title` "Person - Event - Mon d", `person_id`, `stage_id` if set and allowed. Never a value.
   - `pipedrive.deal.activity` (deal ID): `type` `call`, `subject` "Rebook the ..." or "Follow up the ..." with date and event, `due_date`, one-line `note`. For a new deal, only after its create succeeds; if that waits, next week's run proposes the call.
   - `pipedrive.person.note` (person ID): `content`. Same name: event, date, the unknown email, confirm before adding the address or a deal. No-show: date, marked in Calendly.
   New deals and calls belong to the connected Pipedrive user.

Adding people, merging, deal owners and values, and confirming meetings stay with the team. Say so.

## Output
Summary; group table with next step and set-aside counts; No deal yet (invitee, email, start, host, person, proposal); No-shows, Company has a deal, Email on several people, Same-name matches, Canceled (if any); Changes; Data notes (week, hosts, event types, rows, not-confirmed caveat, failures). Mark guesses.
If every active booking has a counted deal with something scheduled and nothing failed: one line with active bookings, all with a deal. First run: end with the settings line; suggest Mondays before the sales meeting.

## Working rules

- **Project:** use the one in the settings, or the only one. If there are several, ask; if nobody is in the chat, stop and name the missing setting. Never guess.
- **Sources:** call `list_sources` once. If one is missing, say so and get the add link from `add_data_source`. If one needs reconnecting, try the read once, then skip what depends on it.
- **Fields:** call `list_fields` before the first read of a source. If an ID differs from this skill, use the one it returns and say so.
- **Reads:** use complete days. Never invent a row or fill a gap from another source. If a result looks cut off, split the dates. State the dates, filters and row counts.
- **Changes:** propose only what `list_change_actions` allows, and skip anything already in `list_change_requests`. Show the record, the current value and the new value, then wait for a yes. On a scheduled run, propose only what the settings allow. `succeeded` is live, `pending` waits for approval; never retry either.
- **Money:** never refund, invoice, pay or move money.
- **Sample data:** label it as Sample data and propose no changes there.
