---
name: datapipe-linkedin-ads-pipeline
description: Match LinkedIn Ads campaigns to Salesforce campaigns through Datapipe and judge each on pipeline per $1, allowing for lead lag, and find leads lost before the CRM. Use monthly.
---

# LinkedIn Ads campaigns that don't create pipeline

Cost per lead ranks LinkedIn campaigns badly. LinkedIn knows what each campaign cost and how many lead form leads it collected, but not what happened next; Salesforce knows which people became opportunities, but not what the campaign cost. Three things make a campaign look better or worse than it is: leads that never reach Salesforce, cheap leads sales can't use, and campaigns built for views being judged on leads. This job pairs each LinkedIn campaign with its Salesforce campaign, follows leads through members to opportunities, gives each campaign one finding, and hands sales operations the records to fix. Budget changes stay with people, after they've seen the table.

Before the first tool call, read `references/datapipe-tools.md`. It covers choosing the project, reading safely and proposing changes. Field IDs, inputs and example calls are in `references/fields.md`.

## Settings

| Setting | Default | Why it matters |
|---|---|---|
| Project | the only project, or ask | Keeps one client's data apart from another's. |
| LinkedIn ad account, Salesforce organization | the only connection of each, or ask | |
| Campaign pairs | ask; confirmed by a person | Nothing links a LinkedIn campaign to a Salesforce campaign. Pairs are LinkedIn campaign ID → Salesforce campaign ID (starts with `701`). |
| LinkedIn lead sources | any opportunity Lead source containing "linkedin" | Finds LinkedIn opportunities with no primary campaign, which no campaign gets credit for. |
| Period | the last 90 complete UTC days; opportunities created from the first day through today | LinkedIn leads take weeks to become opportunities. |
| Pipeline floor | $3 of pipeline per $1 of spend | Below it, a campaign's leads aren't turning into pipeline. Raise it to your other channels' level once you know it. |
| Log sheet | none | A Google Sheets tab with one row per campaign per month; lets the next run say what changed. |
| Changes on a scheduled run | Salesforce tasks on LinkedIn opportunities with no primary campaign, and the log rows | Owner changes are proposed only in chat, with IDs a person gives. |

**First run with someone in the chat:** confirm the project and accounts, show both campaign lists side by side with suggested pairs and the reason for each (usually the name), and match nothing until they confirm. Use defaults for the rest. End with the settings line.

**Scheduled run:** never ask questions. If the project or the campaign pairs are missing, stop and reply with one line naming the missing settings and the settings-line format.

## Steps

### 1. Check sources and dates

Call `list_sources`. LinkedIn Ads (`linkedin`) and Salesforce are required; Google Sheets is optional. If Salesforce is missing, report LinkedIn spend, lead form leads and website conversions per campaign as a partial view, give the add link, and give no finding except "not built for leads": without Salesforce there's nothing to judge leads by, and ranking on cost per lead is the mistake this job exists to avoid. In that partial table, use the columns Campaign, Objective, Status, Spend, Lead form leads, Website conversions, Finding, with no cost per lead column. On a first run, put `Salesforce none` in the settings line and list each lead campaign's LinkedIn ID as `<ID>=<Salesforce 701 ID>` so the pairs can be filled in once Salesforce is added. Work out the window: 90 days ending yesterday, in UTC.

### 2. Read LinkedIn

Read `campaigns` first for each campaign's name, objective, currency and current status. Then `campaign_daily` for the window with only date and campaign ID as dimensions and spend, clicks, lead form leads, website conversions as metrics; names and objectives repeated on every daily row double the answer. LinkedIn reports UTC days and leaves out days with no delivery; add the days up per campaign ID and note the first and last day with delivery. LinkedIn reads don't accept `filters`, so read all campaigns and keep the ones you need. Check every paired LinkedIn ID against these campaigns now (matching rules in step 3), even when Salesforce is missing.

### 3. Read Salesforce

- `campaign_results`: Id, Name, Type, Status, StartDate, EndDate, to check every paired ID exists.
- `object_records` for `CampaignMember` with `CampaignId,LeadId,ContactId,Status,HasResponded,CreatedDate`.
- `opportunity_details`: Id, CreatedDate, Name, StageName, LeadSource, IsWon, IsClosed, Amount, currency, CampaignId.

These are current records: report dates don't filter them, so filter `CreatedDate` yourself. Salesforce returns it in UTC, the same days LinkedIn uses. Keep members created inside the window, and opportunities created from the window's first day to today.

**Matching IDs:** Salesforce IDs come in 15- and 18-character forms; compare the first 15 characters, case-sensitive. Take LinkedIn campaign IDs as digits only (strip `urn:li:sponsoredCampaign:`). A paired ID that isn't found on either side: say which, list what was found, and leave that pair out rather than guessing a replacement.

### 4. Measure each campaign

For each pair: spend, lead form leads, website conversions, Salesforce members in the window, members as a share of lead form leads, opportunities whose `CampaignId` is the paired campaign, pipeline created (all, won, open, lost), pipeline per $1, cost per lead, and members created in the last 30 days before today. An opportunity counts for one campaign only, through its primary campaign; this isn't multi-touch attribution, so say so once.

Add amounts only within one currency. If Salesforce's currency differs from the LinkedIn account's, show pipeline per currency and leave pipeline per $1 empty for that pair. Count opportunities with no amount, and say how many.

### 5. Give each campaign one finding

Check in this order, because lost leads make everything after them look worse, and a young campaign hasn't had time to create opportunities:

1. **Not built for leads:** objective isn't `LEAD_GENERATION` or `WEBSITE_CONVERSION` (video views, brand awareness, engagement, website visits). Judge it on reach and site visits; keep its spend in the total but out of pipeline per $1.
2. **No Salesforce campaign:** a lead campaign with no confirmed pair. Its pipeline can't be credited; ask whoever runs Salesforce to create or name one.
3. **Too small to judge:** fewer than 20 lead form leads (or website conversions) and fewer than 20 members.
4. **Leads lost before Salesforce:** members are under 60% of lead form leads. When a form's leads sync, members come close to its lead form leads (compare with the account's other lead form campaigns), so this points to the form's sync, a required field or a duplicate rule. Give "<n> of <m> leads never reached Salesforce", and still show its pipeline per $1: the leads that arrived may be the best in the account. Skip this check for website-conversion campaigns, whose conversions follow LinkedIn's attribution and can include view-through.
5. **Too early to judge:** below the pipeline floor and fewer than half of its members created 30 or more days ago.
6. **Leads that don't become opportunities:** below the pipeline floor. Say "time isn't the reason" with the count of members created 30 or more days ago.
7. **Creating pipeline:** at or above the floor.

Never call a campaign wasted money, and never recommend a budget move on cost per lead. Keep observations ("23 of 240 members became one opportunity") apart from guesses ("the checklist may attract students").

### 6. List what no campaign gets credit for

Opportunities created in the same dates whose Lead source matches the LinkedIn lead sources setting and whose `CampaignId` is empty go in their own list with amounts. They stay out of every campaign's total. Say the totals can only go up once their primary campaign is set.

### 7. Compare with last month

If the log sheet is set, read last month's rows: say which campaigns changed finding, and for a campaign that was "leads lost" before and still is, say "still under 60% since <month>". Read Salesforce `tasks_activity` for open tasks whose subject starts with "LinkedIn review:" so the same task isn't proposed twice.

### 8. Propose the changes

Follow the change steps in `references/datapipe-tools.md`; check `list_change_actions` for the Salesforce and Google Sheets fields.

- **`salesforce.record.task`** on each opportunity from step 6 without an open task: Subject "LinkedIn review: set the primary campaign from the lead history", the amount and the reason in Description, due in two working days.
- **Demo requests found by sales operations**, in chat only: when someone gives lead IDs (`00Q…`) and the owner's user ID (`005…`), propose `salesforce.record.owner` and a task due the next working day for each. Never on a scheduled run.
- **Log sheet**: one row per campaign with the month, the figures from step 4 and the finding. Never write formulas.

`salesforce.record.task` attaches to a contact, lead, account, opportunity or case, so a campaign whose leads are lost gets a recommendation for sales operations in the report instead: download the form's leads from Campaign Manager, look for them in Salesforce by email, and check the form's sync settings. Budgets, targeting and pausing stay in Campaign Manager; setting the primary campaign, adding people to campaigns and fixing the sync stay with sales operations. Say so in the report.

## Output

```
**LinkedIn Ads pipeline review, <window>, opportunities through <today>, <currency>** (<project>)
<One or two sentences: total spend and pipeline, the campaign to review with sales first, any leads lost before Salesforce.>

| Campaign | Spend | Leads | Members (share) | Opps | Pipeline | Won | Per $1 | Cost per lead | Finding |
(one row per LinkedIn campaign, then a total; not-built-for-leads campaigns at the bottom)

**What to do about each finding**: one or two lines per campaign that needs a decision, and three questions for the sales team
**Not credited to any campaign**: LinkedIn opportunities with no primary campaign
**Since last month** (only with a log sheet)
**Changes**: proposed, waiting for approval, done, or recommended
**Data notes**: window and UTC days, first and last delivery days, members created in the last 30 days, currencies, row counts, anything that failed
```

With a log sheet, if no campaign changed finding, nothing new is uncredited and nothing failed, reply with one line: spend, pipeline and pipeline per $1 for the window.

On a first run, finish with the settings line:

```
Run the Datapipe LinkedIn Ads pipeline review. Settings: project <name>; LinkedIn Ads <account>; Salesforce <organization>; pairs <LinkedIn ID>=<Salesforce 701 ID>, …; LinkedIn lead sources <values or default>; pipeline floor <3>; log sheet <tab or none>.
```

Suggest running it monthly, on the 2nd: leads need weeks to become opportunities, and a monthly run catches a broken sync before a quarter of leads is lost.

## Example

`references/example-report.md` shows a complete review on example data. Use it for tone and layout, never for numbers.
