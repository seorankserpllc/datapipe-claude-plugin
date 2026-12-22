---
name: datapipe-cold-email-replies-to-hubspot
description: Match Instantly, lemlist or Smartlead replies to HubSpot contacts by email through Datapipe, then create or assign interested leads. Use daily when cold email replies never reach HubSpot.
---

# Cold email replies into HubSpot

Finds interested repliers with no HubSpot contact or owner, and unlabeled replies, while fresh.

## Settings
- Sending tools: all Instantly, lemlist and Smartlead connections. HubSpot: the only one, or ask.
- Campaign owners: ask, never guess. Numeric HubSpot owner ID per campaign (prefix the tool if names repeat), plus one or none for others.
- Interested Smartlead categories: Interested, Meeting Request, any Positive sentiment. Confirm on the first run.
- Lead status for new leads: `OPEN`. Reply property (one line of status, tool, campaign, reply date): none.
- Window: last 14 UTC days, ending today.
- Scheduled changes: contact creates, missing owner or Lead status. Tool status changes only if set.

Scheduled runs never ask. If project or owners are missing, or an owner isn't a number, stop before reading and say so in one line.

Run the Datapipe cold email replies to HubSpot check. Settings: project; sending tools; HubSpot; owners [tool:] campaign = ID, others = ID or none; Smartlead interested categories; Lead status; reply property; tool status changes on schedule yes/no.

## Steps
1. Require HubSpot (`hubspot`) and one of `instantly, lemlist, smartlead`. Otherwise stop with the add link. If one of several tools fails, name it and use the rest.
2. Read `replied_leads` per tool: `lead_id, campaign_id, campaign_name, lead_email, company_name`. Add:
   - Instantly: `interest_status, job_title, last_reply_at`. One row per lead, latest reply.
   - lemlist: `lead_state, channel, last_reply_at`. One row per lead and campaign.
   - Smartlead: `category, category_sentiment`. No reply date, so no days waiting; rows had campaign activity since the window's first day.
3. Read HubSpot `contacts` (current, not date filtered): `hs_object_id, email, hs_additional_emails, lifecyclestage, hs_lead_status, hubspot_owner_id, createdate, company`. Over 20,000 contacts the read fails: stop matching.
4. Set one status:
   - Interested: Instantly Interested, Meeting booked, Meeting completed, Won; lemlist Interested, Meeting booked, Opportunity created; Smartlead interested categories.
   - Not a lead: Instantly Not interested, Out of office, Wrong person, Lost, No show; lemlist Not interested, Bounced, Unsubscribed; Smartlead Negative sentiment, Not Interested, Do Not Contact, Out Of Office.
   - No label: Instantly Lead or Custom status N; any other lemlist state; Smartlead empty or unlisted Neutral.
5. Match lowercased, trimmed email to primary or additional emails only, never name or company. No email: list under No email. Only the same domain (not free mailboxes): Possible matches, as a question. Two contacts: Check by hand, no change. Combine a person's rows: Interested beats No label beats Not a lead. If interested campaigns have different owners, propose no owner and add to Check by hand.
6. Group in this order:
   1. Not a lead: count only, never create.
   2. No label: if Lead status is `OPEN_DEAL`, propose marking interested in the tool. List the rest to read; never guess their text.
   3. No HubSpot contact: create.
   4. Customer (lifecycle `customer`): no change. Name the owner; suggest the tool's blocklist.
   5. Contact nobody owns: owner or Lead status empty. Fill only the empty one, never replace. No record ID: recommend only.
   6. Already followed up: no change.
   Days waiting = today UTC minus reply date. Oldest first.
7. Propose allowed changes:
   - `hubspot.contact.create` (record `new`): email, company, `jobtitle` (Instantly only), `hs_lead_status, hubspot_owner_id`, reply property. Owner none: list as needing one. Refused as duplicate: Check by hand.
   - `hubspot.contact.fields` (record ID): missing owner or status, reply property.
   - Step 6.2 only, in chat or if set: `instantly.lead.interest` (lead ID, `interest_status` = `interested`); `lemlist.lead.interest` (campaign ID-lead ID, `interest` = `interested`); `smartlead.lead.category` (campaign ID-lead ID, exact `category` name). None emails the lead.

Labeling and answering replies, meetings, deals and choosing owners stay with the team. Say so.

## Output
Summary; group counts; To create; To assign; Customers, No label, No email, Possible matches, Check by hand (if any); Changes; Data notes (tools, window, how replies are selected, interested labels, failures). Mark guesses.
If all are followed up or customers and nothing failed: one line with interested people by tool, all in HubSpot with an owner. First run: end with the settings line; suggest every morning.

## Working rules

- **Project:** use the one in the settings, or the only one. If there are several, ask; if nobody is in the chat, stop and name the missing setting. Never guess.
- **Sources:** call `list_sources` once. If one is missing, say so and get the add link from `add_data_source`. If one needs reconnecting, try the read once, then skip what depends on it.
- **Fields:** call `list_fields` before the first read of a source. If an ID differs from this skill, use the one it returns and say so.
- **Reads:** use complete days. Never invent a row or fill a gap from another source. If a result looks cut off, split the dates. State the dates, filters and row counts.
- **Changes:** propose only what `list_change_actions` allows, and skip anything already in `list_change_requests`. Show the record, the current value and the new value, then wait for a yes. On a scheduled run, propose only what the settings allow. `succeeded` is live, `pending` waits for approval; never retry either.
- **Money:** never refund, invoice, pay or move money.
- **Sample data:** label it as Sample data and propose no changes there.
