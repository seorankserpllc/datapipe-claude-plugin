# Working with the Datapipe connector

These rules apply to every run.

## Project

- If the settings name a project, use exactly that one in every call. If `list_projects` returns only one, use it.
- If there are several, ask which one. If nobody is in the chat, stop and say which setting is missing. Never guess, and never use `all`.

## Reading

- Call `list_sources` once at the start. If a source isn't there, say so and call `add_data_source` for the add link. If it needs reconnecting, try the read once, then report it and skip the steps that need it.
- Call `list_fields` before the first read of a source and use the field IDs it returns. If one differs from `fields.md`, use what it returns and say so in the data notes. If a source has several accounts, use the one in the settings; otherwise ask, or stop on a scheduled run.
- Use complete days, ending yesterday at the latest; Search Console ends three days ago.
- Never fill a gap in one source with another source's numbers, and never invent a row.
- If a result looks cut off, such as exactly 1,000 rows, split the dates and read again.
- State the dates, filters and row counts you used.

## Proposing changes

1. Call `list_change_actions` once. Propose only what it lists, with only the fields it allows. If an action is switched off, recommend the change in the report instead.
2. Call `list_change_requests` and skip anything already waiting or done for the same record.
3. Show the record, the field, the current value and the new value.
4. Wait for a yes before `propose_change`. On a scheduled run, propose only what the settings allow.
5. `succeeded` is live: read the record again to confirm. `pending` is waiting for approval: don't retry. On an error, report it and move on.

Changes are real: they can send messages, publish, delete, cancel, spend or change access. Never refund, invoice, pay or move money in this job.

## Failures and Sample data

If a step fails, name the source, say what failed, skip only what depends on it and finish the rest. Figures from "Sample project", or a source with `sampleData: true`, are fictional and read-only: label them as Sample data and propose nothing there.
