---
name: datapipe-qualified-leads-by-channel
description: Compare Google, Meta and LinkedIn Ads spend with HubSpot contacts that became qualified leads and customers, through Datapipe. Use for cost per qualified lead by channel, run monthly.
---

# Ad channels that bring qualified leads

Each ad platform counts its own form fills, so the one with the cheapest leads looks best even when sales marks most of them unqualified. The answer sits in the CRM: how many of each platform's new contacts became marketing-qualified, sales-qualified or customers once sales had time to work them. Divide each platform's spend by those counts for one complete month of new contacts and the ranking often flips. Two checks keep it honest: leads nobody has worked yet aren't bad leads, and GA4 lead events by source confirm that HubSpot credits the right platform.

Before the first tool call, read `references/datapipe-tools.md`. It covers choosing the project, reading safely and proposing changes, and every step below depends on it. Field IDs, HubSpot values and Sample data quirks are in `references/fields.md`.

## Settings

| Setting | Default | Why it matters |
|---|---|---|
| Project | the only project, or ask | Keeps one client's data apart from another's. |
| Google Ads, Meta Ads, LinkedIn Ads, HubSpot, GA4 | the only connection of each, or ask | An agency project can hold several. A platform the project doesn't have is left out, not counted as zero. |
| Lead event | ask; never assume | The GA4 event for a lead form, such as `generate_lead`. It confirms each platform's share. |
| GA4 tags | Google `google / cpc`; Meta source `facebook`, `fb`, `instagram`, `ig`; LinkedIn source `linkedin`; paid mediums `cpc`, `paid`, `paid_social`, `sponsored` | Must match the tags on the ads. Confirm on the first run by showing the top source / medium pairs for the lead event. |
| Cohort month | the latest calendar month that ended at least 30 days ago | Lifecycle stage is today's value; a contact created last week hasn't been worked yet. On Dec 2 that's October. |
| Review sheet | none | A Google Sheets tab with one row per platform per month, to compare months and read last month's budget test. |
| Plan tab, budget move | none | A plan tab with one row per platform and the amount the team will test, such as $2,000. Without them, give a direction, not a figure. |
| Review list | none | The ID of a static HubSpot list where sales picks up never-worked leads. |
| Changes on a scheduled run | append review sheet rows only | List adds and budget cells are proposed in chat runs, or when the settings allow them. |

**First run with someone in the chat:** confirm the project and accounts, show the ten GA4 events with the most counts and ask for the lead event, show the top source / medium pairs so they can confirm the tags, and show any lifecycle stage values beyond HubSpot's standard ones and ask where each belongs. Use defaults for the rest and end with the settings line (see "Output").

**Scheduled run (nobody to ask):** never ask questions. If the project or lead event is missing, stop and reply with one line naming the missing settings and the settings-line format. Unknown lifecycle stages are counted as "other stage" and listed.

## Steps

### 1. Check sources and dates

Call `list_sources`. HubSpot is required: without it there is no qualified count, so report spend and each platform's own lead count, say the comparison needs HubSpot, give the add link and stop there. In **Changes**, name each change the settings asked for (review sheet rows, list adds, plan cells) and say it wasn't proposed because HubSpot (or Google Sheets) isn't in the project. On a first run, still end with the settings line, with `HubSpot none`. If HubSpot is there but a review sheet or plan tab is set and Google Sheets isn't in the project, skip those changes and say why. At least one ad platform is required; GA4, Microsoft Ads and Google Sheets are optional. Work out the cohort month and the month after it (the early look).

### 2. Read spend for the cohort month

- Google Ads `campaigns`: campaign, currency, cost, conversions.
- Meta Ads (`meta-ads` or `facebook-ads`, whichever the project lists) `campaign` by date: campaign, account currency, spend, leads. Drop days outside the month.
- LinkedIn Ads `campaign_daily`: date (UTC), campaign, currency, spend, lead form leads, website conversions.
- Microsoft Ads `campaign`, only if the project lists it: campaign, spend, conversions. If that read fails, Paid search can't be costed: show its contact counts without costs and say why, rather than dividing by Google Ads spend alone.

Google Ads and Meta days follow each account's time zone, LinkedIn's are UTC and HubSpot's created dates are UTC, so month edges can shift by a few hours; say so once. If currencies differ, stop the comparison and say so; never convert at a guessed rate.

### 3. Read the contacts and credit them

Read HubSpot contacts: email, created, original source, lifecycle stage, lead status, plus drill-down 1 and a record ID if `list_fields` offers them. The read returns every current contact, so keep those created in the cohort month (UTC) and, separately, the early-look month. If the read fails because the account holds too many contacts, say so and skip the CRM steps; never judge on part of the contacts.

Credit by original source (codes or labels, see `references/fields.md`):

- **Paid search** → Google Ads. If Microsoft Ads is also in the project with spend that month, Paid search covers both: judge them as one line against their combined spend.
- **Paid social** → split by drill-down 1: Facebook or Instagram values to Meta Ads, LinkedIn to LinkedIn Ads. Empty or other values stay on their own line, never shared out. If drill-down 1 isn't available, keep Paid social as one line (Meta plus LinkedIn) against their combined spend, and give per-platform figures only from the platforms' own counts and GA4.
- Everything else: one "not paid" line with its count, for context.

### 4. Count stages

Per line: contacts; **qualified** (marketing-qualified or later: MQL, SQL, opportunity, customer, evangelist); **sales-qualified or later** (SQL, opportunity, customer, evangelist); **customers** (customer, evangelist); **unqualified** (lead status Unqualified); **never worked** (stage Lead and no lead status). Then cost per contact, per qualified lead, per sales-qualified lead and per customer. Mark every count under 10 as small.

### 5. Check the split with GA4

If GA4 and the lead event are set, read event count by session source / medium for the lead event and the same month, and map rows with the confirmed tags. Compare each platform's GA4 lead events with its HubSpot contacts. People aren't matched one to one; this checks totals. A gap over 15% is a tracking question before a budget question. If GA4 returns only the medium (no " / "), the rows don't separate the platforms: say so and skip the check.

Also compare each platform's own lead count with its HubSpot contacts. More than twice as many platform leads usually means lead form ads aren't syncing to HubSpot; say so.

### 6. Judge each line

Check in this order, and give each line one label:

1. **Check tracking first:** the GA4 check differs by more than 15%.
2. **Work the leads first:** 20% or more of the line's contacts were never worked.
3. **Too few to judge:** under 10 contacts or under 3 sales-qualified. Read two months together next time.
4. Otherwise rank by cost per sales-qualified lead: **Add budget** for the lowest, **Move budget, then recheck** for the highest when it costs at least 1.5 times the lowest, **Keep** for the rest.

Propose a budget move only between two lines labeled in group 4, from the highest cost per sales-qualified lead to the lowest, sized by the setting. When Paid social is one line, a move out of it names no platform: give each platform's spend, own lead count and GA4 lead events as context and leave the choice to the team. Frame it as a one-month test judged on next cohort's cost per sales-qualified lead. Never call a platform low quality while its leads are unworked, and never conclude from the early-look month: it shows counts and never-worked leads, no costs.

If the review sheet holds earlier months, compare cost per sales-qualified lead with last month in one sentence and read last month's budget test: kept when the receiving line held its cost per sales-qualified lead within 20% and the giving line didn't rise by more than 20%; otherwise move it back.

### 7. Propose the changes

Follow the change steps in `references/datapipe-tools.md` and check `list_change_actions` first.

- **Never-worked contacts** to the review list with `hubspot.record.list_add` (static lists only). It needs each contact's record ID; if `list_fields` offers no record ID for contacts, list up to 25 never-worked contacts by email and created date for sales instead, and propose nothing.
- **Review sheet:** `google-sheets.row.append`, one row per line: month, platform, spend, contacts, qualified, sales-qualified, customers, never worked, cost per sales-qualified lead, label.
- **Plan tab** (chat runs, or when allowed): `google-sheets.row.cells` for proposed budget, decision and note on each platform's row.

Budgets, bids and targeting are changed in each ad platform by whoever runs the account; working the leads and deciding what counts as qualified stay with your team. Say so in the report.

## Output

```
**Qualified leads by channel, contacts created <cohort month>, read <date>, <currency>** (<project>)
<One or two sentences: spend, contacts, which line costs least per sales-qualified lead, never-worked leads, any tracking question.>

| Channel | Spend | Contacts | Qualified | Sales-qualified | Customers | Never worked | Cost per lead | Cost per sales-qualified | Label |
(one row per line, Paid social unsplit if needed, then not paid and a total)

**GA4 check**, **Lead form sync** (only when they say something)
**Early look, <month after>**: contacts and never worked per line, no costs.
**Proposal**: the budget test and how to judge it, or why none.
**Changes**: proposed, waiting for approval, done, or recommended.
**Data notes**: dates and time zones per source, currency, cohort rule, how contacts were credited, stages counted as other, small counts, anything that failed.
```

If no line changed label since last month, no tracking or lead form question came up and nothing failed, reply with one line: cost per sales-qualified lead per line and the never-worked count.

On a first run, finish with the settings line:

```
Run the Datapipe qualified leads by channel check. Settings: project <name>; Google Ads <account>; Meta Ads <account>; LinkedIn Ads <account>; HubSpot <account>; GA4 <property>; lead event <name>; GA4 tags <list>; review sheet <tab or none>; plan tab <tab or none>; budget move <amount or none>; review list <ID or none>.
```

Suggest running it monthly on the 2nd: each run judges the month that ended at least 30 days earlier.

## Example

`references/example-report.md` shows a complete report on example data. Use it for tone and layout, never for numbers.
