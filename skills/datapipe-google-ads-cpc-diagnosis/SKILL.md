---
name: datapipe-google-ads-cpc-diagnosis
description: Find why Google Ads CPC rose, through Datapipe. Split each campaign's rise into auction pressure, click-through and keyword mix, check GA4 engagement and brief Asana. Use weekly.
---

# Why Google Ads cost per click went up

CPC rises because impressions cost more, fewer people click, or clicks move to pricier keywords and campaigns. Separate the three and write one task per campaign. Never change a bid or budget.

## Settings

- Project, Google Ads account, GA4 property: the only one, or ask. If a named ads account isn't connected, stop and list those that are.
- Brand campaigns: ask; "none" is valid.
- Period: 7 complete days ending two days ago, against the 7 before.
- Flag level: CPC up 15% or more with at least 100 clicks this week.
- GA4 match: Google Ads campaign, else session campaign.
- Asana project: the connected one; assignee optional.
- Scheduled changes: Asana tasks for flagged campaigns only.

First run: confirm these, end with the settings line. Scheduled run: never ask; if project or brand campaigns are missing, reply with one line naming them and this format. Suggest every Tuesday.

Run the Datapipe Google Ads CPC check. Settings: project <name>; Google Ads <account>; brand campaigns <names or none>; GA4 <property or none>; GA4 match <Google Ads campaign | session campaign | none>; Asana <project or none>; assignee <user or none>; flag level <15% and 100 clicks>.

## Steps

1. Google Ads is required; GA4 and Asana are optional. Without GA4 or with match none, say engagement wasn't checked.
2. Read `google-ads` / `campaigns` per week (IDs start with the dataset name): `campaign`, `channel`, `campaign_status`, `currency`, `impressions`, `clicks`, `cost`, `conversions`, `conversion_value`, `search_impression_share`, `search_top_impression_share`, `search_absolute_top_impression_share`, `search_rank_lost_impression_share`, `search_budget_lost_impression_share`, `absolute_top_impression_rate`. Cost is in currency units; shares are 0-1 and Search-only. Stop if currency differs. Calculate CPC, CPM (per 1,000) and CTR from unrounded totals, not `avg_cpc`. Zero clicks in either week means no CPC.
3. Account mix: rate effect = sum of last week's click share x CPC change; mix = total change - rate. One-week-only items go in mix. If account CPC rose 10% or more and mix explains at least half, say clicks moved to pricier campaigns. Report brand and non-brand apart.
4. Flag campaigns. Under 100 clicks and up 30% or more is "watch", with no diagnosis. For each flagged one, first that fits:
   - Read `keywords` both weeks, filtered to the campaign (`campaign`, `ad_group`, `keyword`, `match_type`, `impressions`, `clicks`, `cost`); match types count separately. Mix at 50% or more: "Mix"; name the two keywords that gained most click share.
   - Price share = ln(CPM ratio) / ln(CPC ratio); click-through share = -ln(CTR ratio) / ln(CPC ratio).
   - Price at 50% or more: "Buying more visibility" if impression share or absolute top share rose 5 points or more (ask if intended); otherwise "Auction pressure", backed by rank-lost share up 3 points or more.
   - Click-through at 50% or more: "Fewer clicks per impression". Absolute top rate down 5 points or more suggests position; otherwise relevance: list new `search_terms` with many impressions and few clicks.
   - Else "Mixed". Never say Quality Score dropped. Brand tasks start with Auction insights.
5. Read `ga4` / `property` both weeks: `sessionGoogleAdsCampaignName`, `sessions`, `engagedSessions`, `keyEvents`. Match names exactly after lowercasing, trimming and collapsing spaces. If under half the clicks match, try `sessionCampaignName`; if still under half, set match to none and say GA4 may not be linked. Visitors still engage if engagement rate (engaged / sessions) fell under 5 points and key events per 100 sessions under 20%. Sessions per ad click down 20% or more week on week points to the landing page or tagging.
6. In `asana` / `tasks`, find open tasks starting "Google Ads CPC:". Never duplicate one. Say if CPC gave back at least half the rise; in chat, propose `asana.task.comment` or completing it with `asana.task.progress`.
7. Else propose `asana.task.create`: `name` "Google Ads CPC: <campaign> up <x>% (<week>)", `notes` (both weeks' figures, finding, first check, Observed and To check apart), `due_on` two working days out, `assignee` if set. Bids, budgets, keywords and negatives stay with people.

## Output

Heading with weeks and currency; short answer; table (clicks, CPC before and now, change, finding, engagement) for flagged, brand, non-brand and account; what drove each rise, what to check first; watch; no CPC; open tasks; changes; data notes.

If nothing is flagged, no task needs an update and nothing failed, reply with one line: account CPC both weeks and the largest campaign change.

## Working rules

- **Project:** use the one in the settings, or the only one. If there are several, ask; if nobody is in the chat, stop and name the missing setting. Never guess.
- **Sources:** call `list_sources` once. If one is missing, say so and get the add link from `add_data_source`. If one needs reconnecting, try the read once, then skip what depends on it.
- **Fields:** call `list_fields` before the first read of a source. If an ID differs from this skill, use the one it returns and say so.
- **Reads:** use complete days. Never invent a row or fill a gap from another source. If a result looks cut off, split the dates. State the dates, filters and row counts.
- **Changes:** propose only what `list_change_actions` allows, and skip anything already in `list_change_requests`. Show the record, the current value and the new value, then wait for a yes. On a scheduled run, propose only what the settings allow. `succeeded` is live, `pending` waits for approval; never retry either.
- **Money:** never refund, invoice, pay or move money.
- **Sample data:** label it as Sample data and propose no changes there.
