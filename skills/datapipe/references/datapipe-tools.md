# Working with the Datapipe connector

Every Datapipe skill reads and changes data only through the Datapipe connector. These are the rules that keep a run correct and safe. They apply to all Datapipe skills.

## Contents
- Tools you'll use
- Pick the project first
- Check the data sources before reading
- Reading data
- Proposing changes
- When something is missing or fails
- Sample data

## Tools you'll use

| Tool | Use it to |
|---|---|
| `list_projects` | See the projects this connection can use. |
| `list_sources` | See a project's data sources, whether each is connected or needs reconnecting, and whether it accepts changes. |
| `list_fields` | See a data source's datasets (`levels`), field IDs and connection IDs. Field IDs look like `search_terms.cost`. |
| `query_data` | Read rows: `source`, `level` (dataset), `dimensions`, `metrics`, `start`, `end` (inclusive, `YYYY-MM-DD`), optional `filters`, `connectionId` when several accounts are connected, and source-specific inputs such as `searchFilters`. |
| `list_change_actions` | See which changes this person may make, the exact fields each one sets, and whether it applies right away or waits for approval. |
| `list_change_requests` | See recent changes and their status, so you never propose the same change twice. |
| `propose_change` | Make one change: `connectionId`, `action`, `recordId` (or `new`), `changes`. |

If the tool names in your environment carry a prefix (for example `datapipe:query_data`), use them the same way.

## Pick the project first

Each Datapipe project usually holds one business or one client. Reading the wrong one mixes clients' data, which is the one mistake that can't be explained away in a report.

- If the settings name a project, use exactly that project in every call.
- If they don't and `list_projects` returns one project, use it.
- If there are several and someone is in the chat, ask which one, listing the names. If nobody is in the chat (a scheduled run), stop and say which setting is missing. Never guess from the names.
- Pass the same `project` to every call. Use `"all"` only to read or list data sources when the person asks about every project, never for a change.

## Check the data sources before reading

Call `list_sources` for the project once at the start.

- A required source that isn't listed: stop that part of the job and say so, with the link to add it: `https://trydatapipe.com/app/connections?source=<source id>`.
- `needs_reconnect`: try the read once anyway (Datapipe may recover with its refresh grant). If it fails, report that the source needs reconnecting on the Data sources page and skip the steps that need it.
- Several accounts for one source (several `connections` in `list_fields`): use the one named in the settings; otherwise ask, or stop on a scheduled run.

## Reading data

- Call `list_fields` before the first read of each source in a run and use the field IDs it returns. The IDs in this skill's `fields.md` are the expected ones; if a field has a different ID or is missing, use what `list_fields` shows and mention the difference in the data notes.
- Work out dates from today. "Complete days" means ending yesterday at the latest; for Search Console, end three days ago, because Google's search data takes about two days to settle.
- Read only the fields the job needs. Large reads are slower and more likely to be cut off.
- Keep each source's own figures. Never fill a gap in one source with another source's numbers, and never invent a row.
- State the exact dates, filters and row counts you used in the data notes.
- If a result looks cut off (a round row count such as 1,000 or 10,000, or a note saying so), split the date range and read again.

## Proposing changes

A change edits the customer's real systems, so it follows the same steps every time.

1. Call `list_change_actions` once. Only propose actions it lists, with only the fields it allows. If the action you need is listed under `switchedOff`, say that the owner, an admin or a project manager can turn it on on the Changes page in Datapipe, and include the change in the report as a recommendation instead.
2. Call `list_change_requests` and skip anything already waiting for approval or already done for the same record.
3. Show the exact change before making it: the record, the field, the current value and the new value.
4. If someone is in the chat, wait for their yes before calling `propose_change`. On a scheduled run, propose only the changes the settings say this run may propose; everything else goes in the report as a recommendation.
5. Call `propose_change` once per change and read the result:
   - `succeeded`: the change is live. Read the record again to confirm it, and report it as done.
   - `pending`: it's waiting for approval on the Changes page in Datapipe. Report it as waiting. Don't retry it.
   - an error: report the error in plain words and move on. Don't retry with different fields.

Money stays with people: never refund, invoice, pay or move money, even if a change for it exists.

## When something is missing or fails

Name the data source, say what failed in one plain sentence, skip only the steps that depend on it, and finish the rest. A half-finished, honest report is useful; a complete-looking report built on a guess is harmful.

## Sample data

The project called "Sample project" and any source with `sampleData: true` return fictional Sample data, and they're read-only. Label every figure from them as Sample data, and don't propose changes there; show what you would propose instead.
