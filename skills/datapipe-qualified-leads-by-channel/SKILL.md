---
name: datapipe-qualified-leads-by-channel
description: Compare Google, Meta and LinkedIn Ads spend with HubSpot contacts that became qualified leads and customers, through Datapipe. Use for cost per qualified lead by channel, run monthly.
---

# Ad channels that bring qualified leads

Divide each platform's spend by the HubSpot contacts that became qualified. Unworked leads aren't bad leads.

## Settings

- Project, Google Ads, Meta Ads, LinkedIn Ads, HubSpot, GA4: the only one, or ask. Leave out missing platforms.
- Lead event: ask (like `generate_lead`), never assume.
- GA4 tags: Google `google / cpc`; Meta source `facebook`, `fb`, `instagram`, `ig`; LinkedIn source `linkedin`; paid mediums `cpc`, `paid`, `paid_social`, `sponsored`.
- Cohort month: latest month that ended at least 30 days ago.
- Review sheet, plan tab, budget move, review list (static HubSpot list): none. No amount: give a direction only.
- Scheduled changes: review sheet rows only, unless settings allow more.

First run: confirm against the top ten GA4 events, top source / medium pairs and custom lifecycle stages; end with the settings line. Scheduled run: never ask; if project or lead event is missing, reply with one line naming it and this format. Count unknown stages as "other stage". Suggest monthly, on the 2nd.

Run the Datapipe qualified leads by channel check. Settings: project <name>; Google Ads <account>; Meta Ads <account>; LinkedIn Ads <account>; HubSpot <account>; GA4 <property>; lead event <name>; GA4 tags <list>; review sheet <tab or none>; plan tab <tab or none>; budget move <amount or none>; review list <ID or none>.

## Steps

1. HubSpot and one ad platform are required; GA4, Microsoft Ads and Google Sheets optional. Without HubSpot, report spend and platform leads, give the add link and stop.
2. Read cohort month spend, in currency units:
   - `google-ads` / `campaigns` (IDs start `campaigns.`): `campaign`, `currency`, `cost`, `conversions`.
   - `meta-ads` or `facebook-ads` / `campaign`: `date`, `campaign_name`, `account_currency`, `spend`, `leads`.
   - `linkedin` / `campaign_daily` (IDs start `campaign_daily.`): `date`, `campaign_name`, `currency`, `spend`, `leads`.
   - `microsoft-ads` / `campaign`, if listed: `CampaignName`, `Spend`. If it fails, don't cost Paid search.

   Google and Meta days are account time, others UTC. If currencies differ, stop; never convert.
3. Read `hubspot` / `contacts` (IDs start `contacts.`): `email`, `createdate`, `hs_analytics_source`, `lifecyclestage`, `hs_lead_status`, plus drill-down 1 and record ID if listed. Dates don't filter it: keep the cohort month and, apart, the month after (early look). Over 20,000 contacts it fails; never judge on part. `PAID_SEARCH` is Google Ads, plus Microsoft Ads as one line if it spent. Split `PAID_SOCIAL` by drill-down 1: Meta, LinkedIn, others on their own line. Without drill-down, keep one line on combined spend. The rest is "not paid".
4. Per line count contacts; customers (`customer`, `evangelist`); sales-qualified (those plus `salesqualifiedlead`, `opportunity`); qualified (those plus `marketingqualifiedlead`); unqualified (lead status); never worked (stage `lead`, no lead status). Give cost per each of the first four. Mark counts under 10 small.
5. Read `ga4` / `property`: `sessionSourceMedium`, `eventName`, `eventCount`, keeping only the lead event. Compare totals with contacts. If only a medium comes back, skip. Platform leads over twice contacts: forms may not sync.
6. Label each line, first that fits:
   1. Check tracking first: GA4 differs by more than 15%.
   2. Work the leads first: 20% or more never worked.
   3. Too few to judge: under 10 contacts or under 3 sales-qualified.
   4. By cost per sales-qualified lead: Add budget (lowest), Move budget, then recheck (highest, if at least 1.5 times the lowest), Keep (rest).

   Move budget only between group 4 lines, highest to lowest, as a one-month test. Combined Paid social names no platform. Never call a platform low quality while leads are unworked or judge the early look. Keep last month's test if the receiving line's cost held within 20% and the giving line's rose no more than 20%; otherwise move it back.
7. Propose `hubspot.record.list_add` (`list_id`) for never-worked contacts; without record IDs, just list up to 25 by email and created date. Review rows use `google-sheets.row.append`; plan rows, in chat, `google-sheets.row.cells`. No formulas. Budgets, bids, targeting, working leads and defining qualified stay with people.

## Output

Heading with month and currency; short answer; table (spend, step 4 counts, costs, label) with not paid and total; GA4 check; form sync; early look, no costs; proposal; changes; data notes.

If no label changed, no tracking or form question and nothing failed, reply with one line: cost per sales-qualified lead per line and never-worked count.

## Working rules

- **Project:** use the one in the settings, or the only one. If there are several, ask; if nobody is in the chat, stop and name the missing setting. Never guess.
- **Sources:** call `list_sources` once. If one is missing, say so and get the add link from `add_data_source`. If one needs reconnecting, try the read once, then skip what depends on it.
- **Fields:** call `list_fields` before the first read of a source. If an ID differs from this skill, use the one it returns and say so.
- **Reads:** use complete days. Never invent a row or fill a gap from another source. If a result looks cut off, split the dates. State the dates, filters and row counts.
- **Changes:** propose only what `list_change_actions` allows, and skip anything already in `list_change_requests`. Show the record, the current value and the new value, then wait for a yes. On a scheduled run, propose only what the settings allow. `succeeded` is live, `pending` waits for approval; never retry either.
- **Money:** never refund, invoice, pay or move money.
- **Sample data:** label it as Sample data and propose no changes there.
