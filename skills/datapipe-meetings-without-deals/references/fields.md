# Fields for this job

Checked on 2026-12-03. The dataset and field IDs below come from `list_fields` on Datapipe. Neither Calendly nor Pipedrive is in the Sample project, so no rows could be read there: the read behavior (time zones, selection, limits) and the change actions were checked in Datapipe's production code and are marked "from code". Call `list_fields` at the start of each run anyway and follow what it returns; if an ID below has changed, use the new one and mention it in the data notes.

## Calendly (`calendly`)

Each Calendly connection is one user. When the project has several, pass `connectionId` (from `list_fields`) on every read and label the rows with the host.

### Dataset `scheduled_events`

Events involving the connected user whose **start time** falls in the requested UTC days, active and canceled (from code: Datapipe asks Calendly for `min_start_time` = start day 00:00 UTC and `max_start_time` = end day 23:59:59 UTC). A rescheduled meeting is one canceled event plus the new event.

| Field ID | Meaning |
|---|---|
| `scheduled_events.uri` | Event URI; pass it as `eventId` to read its invitees |
| `scheduled_events.name` | Event name, such as "Product demo" |
| `scheduled_events.status` | `active` or `canceled` |
| `scheduled_events.start_time` | Starts at, ISO UTC |
| `scheduled_events.created_at` | When the event was booked, UTC |
| `scheduled_events.host_email` | Host email; its domain marks internal invitees |
| `scheduled_events.host_name` | Host |

```json
{"project": "<project>", "source": "calendly", "level": "scheduled_events", "connectionId": "<host connection>",
 "dimensions": ["scheduled_events.uri", "scheduled_events.name", "scheduled_events.status",
                "scheduled_events.start_time", "scheduled_events.created_at", "scheduled_events.host_email"],
 "metrics": [],
 "start": "2026-11-23", "end": "2026-11-29"}
```

### Dataset `event_invitees`

Current invitee records for **one** event (the `eventId` input, an event UUID or its full URI, plus `event_invitees.event` in the dimensions). Report dates don't filter it, but `start` and `end` are still required: pass the week. The event must involve the connected user, or the read fails with "Choose an event involving the connected Calendly user."

| Field ID | Meaning |
|---|---|
| `event_invitees.event` | The selected event URI (required in the dimensions) |
| `event_invitees.email` | Invitee email |
| `event_invitees.name` | Invitee name |
| `event_invitees.status` | `active` or `canceled` |
| `event_invitees.rescheduled` | `true` when this invitee rescheduled; the replacement is in `new_invitee` |
| `event_invitees.old_invitee` | Previous invitee URI, on a replacement booking |
| `event_invitees.new_invitee` | Replacement invitee URI, on the original booking |
| `event_invitees.no_show.created_at` | When the host marked a no-show; empty if nobody did |
| `event_invitees.created_at` | When the invitee booked, UTC; the cut-off for counting closed deals |

```json
{"project": "<project>", "source": "calendly", "level": "event_invitees", "connectionId": "<host connection>",
 "eventId": "https://api.calendly.com/scheduled_events/<uuid>",
 "dimensions": ["event_invitees.event", "event_invitees.email", "event_invitees.name", "event_invitees.status",
                "event_invitees.rescheduled", "event_invitees.old_invitee", "event_invitees.new_invitee", "event_invitees.no_show.created_at",
                "event_invitees.created_at"],
 "metrics": [],
 "start": "2026-11-23", "end": "2026-11-29"}
```

Booleans and empty values come back as text (`"true"`, `"false"`, `""`). Calendly's docs describe `rescheduled`, `old_invitee`, `new_invitee` and `no_show` this way; they don't promise the original invitee's status after a reschedule, so rely on `rescheduled` and `new_invitee` rather than on `status` alone.

## Pipedrive (`pipedrive`)

Current CRM records, not filtered by the dates (pass the week anyway). The connected user's visibility settings and permissions apply. Datapipe reads up to 20,000 rows per dataset and returns an error rather than a partial list above that (from code).

### Dataset `persons`

| Field ID | Meaning |
|---|---|
| `persons.id` | Person ID; the record for `pipedrive.person.note` |
| `persons.name` | Person name, for same-name matches |
| `persons.emails` | Email addresses as JSON text, such as `[{"value":"maya@northfield.example","primary":true,"label":"work"}]`; compare every `value` |
| `persons.org_id` | Organization ID, for "Company has a deal" |
| `persons.is_deleted` | Deleted; skip `true` |

### Datasets `deals_v2` and `archived_deals`

Same fields in both, with the dataset's prefix. `deals_v2` holds non-archived deals; `archived_deals` holds archived ones only. Deleted deals are in neither.

| Field ID | Meaning |
|---|---|
| `deals_v2.id` | Deal ID; the record for `pipedrive.deal.activity` |
| `deals_v2.title` | Deal title |
| `deals_v2.person_id` | Linked person ID |
| `deals_v2.org_id` | Linked organization ID |
| `deals_v2.status` | `open`, `won` or `lost` |
| `deals_v2.won_time`, `deals_v2.lost_time` | Won at, lost at, UTC timestamps |
| `deals_v2.add_time` | Created at |
| `deals_v2.undone_activities_count` | Incomplete activities; 0 means nothing is scheduled |

```json
{"project": "<project>", "source": "pipedrive", "level": "deals_v2",
 "dimensions": ["deals_v2.id", "deals_v2.title", "deals_v2.person_id", "deals_v2.org_id", "deals_v2.status",
                "deals_v2.won_time", "deals_v2.lost_time", "deals_v2.add_time"],
 "metrics": ["deals_v2.undone_activities_count"],
 "start": "2026-11-23", "end": "2026-11-29"}
```

Every field in one call must come from the same dataset, or the read fails with "Choose fields from one Pipedrive dataset." Read all deals once and match locally; `filters` only narrow the rows after Datapipe has read them.

### Dataset `stages`

`stages.id`, `stages.name`, `stages.pipeline_id`, `stages.order_nr`: to show the new-deal stage by name on the first run.

## Change actions (from code; confirm with `list_change_actions`)

| Action | Record | What it sets |
|---|---|---|
| `pipedrive.deal.create` | `new` | The deal fields the owner allowed. A title is required; `person_id` links the person; a starting stage (`stage_id`) only if allowed. The deal belongs to the connected Pipedrive user. |
| `pipedrive.deal.activity` | Deal ID | `subject` (required), `type` (an active activity type key, such as `call`; Datapipe checks it exists), `due_date`, `note`. Assigned to the connected user; nobody gets an invitation. |
| `pipedrive.person.note` | Person ID | `content`: the note text, written as the connected user. |

`pipedrive.person.create`, `pipedrive.person.fields` and `pipedrive.deal.owner` also exist, but this job leaves new people, added addresses and owners to the team, because a wrong merge or address is hard to undo.

## Errors you may see

- "This source has no usable live connection in this project": the source isn't added or needs reconnecting. Use `list_sources` to tell "not added" (give `https://trydatapipe.com/app/connections?source=calendly` or `…?source=pipedrive`) from `needs_reconnect`.
- "Reconnect Calendly with the read permissions for this report": the Calendly user needs reconnecting; organization role and plan can also limit what it returns.
- "Pipedrive refused this change": the connected Pipedrive user can't edit that record, or the owner hasn't allowed changes on the Changes page.
