---
name: datapipe-pipedrive-quota-coverage
description: Check each rep's Pipedrive pipeline against the quarterly quota in Google Sheets through Datapipe, with real coverage, weighted forecast and stale close dates. Use weekly for pipeline coverage by rep.
---

# Pipeline coverage by rep against quota

The usual coverage ratio divides all open pipeline by the target, so a healthy-looking 3× can include deals that were due weeks ago or have no close date at all. Pipedrive holds the deals, values, stages and close dates; the quota for each rep usually lives in a spreadsheet the sales manager owns. Put together by owner ID, they show each rep's real coverage: only open deals expected to close by quarter end, against the quota still to win. The useful output is a table the weekly pipeline meeting can work from, with the stale deals each rep needs to update.

Before the first tool call, read `references/datapipe-tools.md`. It covers choosing the project, reading safely and proposing changes, and every step below depends on it. Field IDs, example calls and read quirks are in `references/fields.md`.

## Settings

| Setting | Default | Why it matters |
|---|---|---|
| Project | the only project, or ask | Keeps one client's data apart from another's. |
| Pipedrive company | the only connection, or ask | |
| Quota tab | ask; never guess | The Google Sheets tab with one row per rep: Pipedrive owner ID, rep name, quarter start, quarter end, quota, currency, coverage target. Quotas are the manager's decision, so they come only from this tab. |
| Pipelines | every pipeline | Leave out pipelines that aren't new business, such as renewals or partnerships, by name. |
| Coverage target | the tab's value; 3× when a row leaves it empty | A target of 3× means about three dollars of open pipeline for each dollar still to win. Teams set their own from their win rate. |
| Coverage log tab | none | A Google Sheets tab where each run appends one row per rep, so next week's run can show the change. |
| Changes on a scheduled run | a note on each open deal whose close date has passed or is missing, and log rows | Close-date and lost changes need the rep's answer, so they're proposed only in chat runs, with the values the person gives. |

**First run with someone in the chat:** confirm the project and Pipedrive company, find the quota tab, show its headers and map them to the columns above (ask if a header is unclear rather than guessing), list the pipelines and ask which to leave out, and use defaults for the rest. End with the settings line.

**Scheduled run:** never ask questions. If the project or quota tab is missing, or the tab has no row whose quarter includes today, stop and reply with one line naming what's missing and the settings-line format.

## Steps

### 1. Check sources and the quarter

Call `list_sources`. Pipedrive and Google Sheets are both required: coverage without the quota is just a pipeline total, and a quota without deals is just a number. If either is missing or can't be read, stop and say which, with its add link. A stopped run proposes no notes or log rows. On a first run, say in a sentence what the check will measure once both are added (open deals expected by quarter end against the quota still to win, with stale close dates listed apart), and end with the settings line, filled in with what the person already told you.

Read the quota tab. Use the rows whose quarter start and end include today's date; that's the quarter. Check before going on: owner IDs are whole numbers, quotas are positive numbers, and each rep appears once. Report rows that fail and leave those reps out rather than guessing.

### 2. Read Pipedrive

Read `deals_v2` and `archived_deals` (ID, title, owner ID, pipeline ID, stage ID, value, currency, status, probability, expected close date, won at), `stages` (ID, name, pipeline ID, probability) and `pipelines` (ID, name, deal probabilities enabled). Teams often archive won deals, so read both deal datasets and count each deal ID once. These are current records, limited to what the connected user's Pipedrive permissions show.

### 3. Sort every deal of a quota rep

Match deals to quota rows by owner ID, never by name. Keep only deals in the chosen pipelines. Check in this order, and put each deal in exactly one group:

1. **Lost, or won outside this quarter**: ignore.
2. **Won this quarter**: status won and the UTC date of won at is inside the quarter. Won deals in another currency than the quota are listed, not added.
3. **Other currency**: open, in a currency other than the rep's quota currency. Listed; never converted.
4. **No close date**: open with no expected close date.
5. **Date passed**: open with an expected close date before today.
6. **Next quarter or later**: open with an expected close date after quarter end.
7. **Open this quarter**: open with an expected close date from today to quarter end. Only these count toward coverage.

### 4. Work out each rep's numbers

- Remaining = quota − won this quarter. If remaining is zero or less, the rep has reached quota: show "quota reached" instead of a ratio, never divide by zero.
- Coverage = open this quarter ÷ remaining, to one decimal. Needed = remaining × target. Shortfall = needed − open this quarter, when positive.
- Weighted forecast = won this quarter + each open-this-quarter deal's value × its own probability when set, otherwise its stage probability, ÷ 100 (Pipedrive's rule). With neither set, use the full value. If a pipeline has deal probabilities turned off, leave its deals out of the weighted forecast and say so.
- Status: **On track** at or above target; **Watch** from 80% of target; **Short** below 80% of target.

Then check three things for each rep, because each one changes what the ratio means:

- **Stale deals**: the value in "Date passed" and "No close date", and what coverage would be if all of it closed this quarter. If even that stays below target, the rep needs new pipeline, not just new dates.
- **One-deal forecast**: one deal is more than half of the rep's open-this-quarter value.
- **Raised probability**: a deal's own probability is above its stage probability. Show the rep's forecast both ways.

If last week's figures are in the log tab or this conversation, show the change in coverage per rep. Totals for the team add only reps with the same quota currency.

### 5. Propose the changes

Follow the change steps in `references/datapipe-tools.md`. Check `list_change_actions` for the allowed fields, and `list_change_requests` so a deal noted in the last 14 days isn't noted again.

- **A note on each stale deal** (`pipedrive.deal.note`, the deal ID): "Pipeline review <date>: the expected close date <passed on <date> | is missing>. Please set a realistic date or mark the deal lost." This doesn't change the deal.
- **A note on a raised-probability deal** (`pipedrive.deal.note`) when it moves the rep's forecast by at least 5% of quota: its own and stage probability and the forecast both ways.
- **Log rows** (`google-sheets.row.append`, record `new`), if a log tab is set: week, owner ID, rep, quota, won, remaining, open this quarter, coverage, weighted forecast, stale value. Never write formulas.
- In chat runs only, with the values the person gives: a new expected close date (`pipedrive.deal.fields`, `expected_close_date`) or a lost deal with its reason (`pipedrive.deal.status`, `lost` and `lost_reason`). Never invent a date or decide a deal is lost.

Never change a deal's value, stage, owner or probability, and never edit the quota tab. New dates, lost deals, quotas, targets and finding new pipeline stay with the reps and the sales manager. Say so in the report.

## Output

```
**Pipeline coverage, <quarter>, as of <date>** (<project>)
<One or two sentences: team coverage against target, who is short and why.>

| Rep | Quota | Won | Remaining | Open this quarter | Coverage | Target | Shortfall | Weighted forecast | Status |
(one row per rep, then the team per currency)

**Under each rep that isn't on track, or has stale deals**: date passed, no close date (deal, value, date), coverage if they all closed this quarter
**One-deal forecasts**, **Raised probabilities**, **Next quarter**, **Other currency**, **Owners not in the quota tab** (only the lists that have rows)

**Changes**: proposed, waiting for approval, done, or recommended.

**Data notes**: quarter and today's date, pipelines counted, row counts (deals, archived deals), won at read as UTC, rows left out of the tab and why.
```

If every rep is on track, no deal is stale and nothing failed, reply with one line: team coverage, the lowest rep's coverage and the target.

On a first run, finish with the settings line:

```
Run the Datapipe pipeline coverage check. Settings: project <name>; Pipedrive <company>; quota tab <spreadsheet / tab>; pipelines <names or all>; coverage log tab <tab or none>.
```

Suggest running it every Monday morning, before the pipeline meeting: coverage gaps need fixing early in the quarter, not in the last week.

## Example

`references/example-report.md` shows a complete report on example data. Use it for tone and layout, never for numbers.
