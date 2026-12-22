---
name: datapipe-linkedin-ads-pipeline
description: Match LinkedIn Ads campaigns to Salesforce campaigns through Datapipe and judge each on pipeline per $1, allowing for lead lag, and find leads lost before the CRM. Use monthly.
---

# LinkedIn Ads campaigns that don't create pipeline

Cost per lead ranks campaigns badly. Pair them with Salesforce, judge each on pipeline per $1 and find lost leads.

## Settings

- Project, LinkedIn ad account, Salesforce organization: the only one, or ask.
- Campaign pairs: LinkedIn ID to Salesforce campaign ID (`701`), confirmed by a person.
- LinkedIn lead sources: any containing "linkedin".
- Period: last 90 complete UTC days; opportunities from its first day through today.
- Pipeline floor: $3 per $1 of spend.
- Log sheet: none. One row per campaign a month.
- Scheduled changes: Salesforce tasks for uncredited opportunities, and log rows.

First run: suggest pairs with reasons, match nothing until confirmed, end with the settings line. Scheduled run: never ask; if project or pairs are missing, reply with one line naming them and this format. Suggest monthly, on the 2nd.

Run the Datapipe LinkedIn Ads pipeline review. Settings: project <name>; LinkedIn Ads <account>; Salesforce <organization>; pairs <LinkedIn ID>=<Salesforce 701 ID>, ...; LinkedIn lead sources <values or default>; pipeline floor <3>; log sheet <tab or none>.

## Steps

1. LinkedIn Ads and Salesforce are required; Google Sheets is optional. Without Salesforce, give the add link and a table of objective, spend, leads and conversions: no cost per lead or finding except "Not built for leads".
2. IDs below start with the dataset name. Read `linkedin` / `campaigns`: `id`, `name`, `status`, `objective`. Then `campaign_daily`: `date`, `campaign_id`, `spend` (account currency units), `currency`, `leads` (lead form), `conversions` (website), in three 30-day reads. No filters; read all and add up days per campaign.
3. Read `salesforce`. Dates don't filter it; filter `CreatedDate` (UTC).
   - `campaign_results`: `Id`, `Name`, `StartDate`.
   - `object_records` with `objectName` CampaignMember and `fieldNames` CampaignId,LeadId,ContactId,CreatedDate. If too large, use `NumberOfLeads` + `NumberOfContacts` of campaigns started in the window, labeled all-time, with no 30-day count.
   - `opportunity_details`: `Id`, `CreatedDate`, `Name`, `LeadSource`, `IsWon`, `IsClosed`, `Amount`, `currency`, `CampaignId`.

   Compare the first 15 characters of Salesforce IDs, case-sensitive; LinkedIn IDs as digits only. Leave out and name paired IDs not found.
4. Per pair: spend, leads, conversions, members created in the window and their share of leads, opportunities by `CampaignId`, pipeline (all, won, open, lost) and per $1, cost per lead, members from the last 30 days, opportunities with no amount. Say once it isn't multi-touch. Never mix currencies; if they differ, leave per $1 empty.
5. Give one finding, first that fits:
   1. Not built for leads: objective isn't `LEAD_GENERATION` or `WEBSITE_CONVERSION`. Spend stays in the total, out of per $1.
   2. No Salesforce campaign: no confirmed pair.
   3. Too small to judge: under 20 leads (or conversions) and under 20 members.
   4. Leads lost before Salesforce: members under 60% of lead form leads. Suspect form sync, required fields or duplicate rules. Still show per $1. Skip for website-conversion campaigns.
   5. Too early to judge: below the floor, under half its members 30 or more days old.
   6. Leads that don't become opportunities: below the floor. Count members 30 or more days old.
   7. Creating pipeline: at or above the floor.

   Never call a campaign wasted money or move budget on cost per lead. Keep observations and guesses apart.
6. List LinkedIn-sourced opportunities with empty `CampaignId` outside every total.
7. With a log sheet, compare findings with last month. Read `tasks_activity` (`Subject`, `WhatId`, `IsClosed`) for open "LinkedIn review:" tasks and don't repeat them.
8. Propose `salesforce.record.task` on each step 6 opportunity: `Subject` "LinkedIn review: set the primary campaign from the lead history", `Description` with amount and reason, `ActivityDate` in two working days. Log rows use `google-sheets.row.append`; no formulas. In chat only, with lead IDs (`00Q`) and an owner ID (`005`) a person gives, propose `salesforce.record.owner` (`OwnerId`) and a task due next working day. Budgets, targeting and pausing stay with people in Campaign Manager; primary campaigns and sync fixes with sales operations.

## Output

Heading with window and currency; short answer; table of step 4 figures and findings with total; what to do; three questions for sales; not credited; since last month; changes; data notes.

With a log sheet, if no finding changed, nothing new is uncredited and nothing failed, reply with one line: spend, pipeline and pipeline per $1.

## Working rules

- **Project:** use the one in the settings, or the only one. If there are several, ask; if nobody is in the chat, stop and name the missing setting. Never guess.
- **Sources:** call `list_sources` once. If one is missing, say so and get the add link from `add_data_source`. If one needs reconnecting, try the read once, then skip what depends on it.
- **Fields:** call `list_fields` before the first read of a source. If an ID differs from this skill, use the one it returns and say so.
- **Reads:** use complete days. Never invent a row or fill a gap from another source. If a result looks cut off, split the dates. State the dates, filters and row counts.
- **Changes:** propose only what `list_change_actions` allows, and skip anything already in `list_change_requests`. Show the record, the current value and the new value, then wait for a yes. On a scheduled run, propose only what the settings allow. `succeeded` is live, `pending` waits for approval; never retry either.
- **Money:** never refund, invoice, pay or move money.
- **Sample data:** label it as Sample data and propose no changes there.
