---
name: datapipe-google-ads-cpc-diagnosis
description: Find why Google Ads CPC rose, through Datapipe. Split each campaign's rise into auction pressure, click-through and keyword mix, check GA4 engagement and brief Asana. Use weekly.
---

# Why Google Ads cost per click went up

Higher spend can mean more clicks, pricier clicks or a shift toward pricier campaigns, and each has a different owner and fix. Cost per click is cost per 1,000 impressions divided by clicks per 1,000 impressions, so a rise comes from paying more for each impression (auction pressure), from fewer people clicking (ad relevance or position), or from clicks moving to keywords and campaigns that always cost more (mix). This job separates the three for every campaign that got meaningfully pricier, checks in GA4 whether the visitors still engage, and hands the account owner one task per campaign with the evidence and what to check first. It never changes a bid or budget.

Before the first tool call, read `references/datapipe-tools.md`. It covers choosing the project, reading safely and proposing changes. Field IDs, units and example calls are in `references/fields.md`.

## Settings

| Setting | Default | Why it matters |
|---|---|---|
| Project | the only project, or ask | Keeps one client's data apart from another's. |
| Google Ads account | the only connection, or ask | Compare with the connection labels `list_fields` returns. If the settings name an account that isn't listed, stop and name the labels that are: reading another client's account is worse than not running. |
| Brand campaigns | ask; "none" is a valid answer | Brand CPC rises usually mean a competitor started bidding on the name, and brand clicks hide non-brand changes in the account total. |
| Period | the 7 complete days ending two days ago, against the 7 days before | Impression share and GA4 both take 24–48 hours to settle. |
| Flag level | CPC up 15% or more, with at least 100 clicks this week | Below 100 clicks a few expensive clicks move CPC by chance. |
| GA4 property and campaign match | the only GA4 connection; match on Google Ads campaign, else session campaign (UTM) | Engagement is the check on whether pricier clicks still bring real visitors. |
| Asana | the connected Asana project, if any; assignee optional | Where the investigation tasks go. |
| Changes on a scheduled run | Asana tasks for flagged campaigns only | Comments and closing tasks are proposed in chat runs. |

**First run with someone in the chat:** confirm the project and account, suggest brand campaigns from the names (those containing the brand or "brand") and ask them to confirm, show the GA4 campaign match (step 4) so they can confirm it, and use defaults for the rest. End with the settings line.

**Scheduled run:** never ask questions. If the project or brand campaigns are missing, or the named account isn't connected, stop and reply with one line naming what's missing and the settings-line format.

## Steps

### 1. Check sources and dates

Call `list_sources`. Google Ads is required; GA4 and Asana are optional. If GA4 is missing, do the cost analysis and say engagement wasn't checked. Work out both 7-day windows from today, ending two days ago.

### 2. Read campaigns for both weeks

Google Ads `campaigns`, once per week: campaign, type, status, currency, impressions, clicks, cost, conversions, conversion value, search impression share, top and absolute top impression share, lost impression share to rank and to budget, absolute top impression rate. If the currency differs between rows or weeks, stop and say so.

Calculate everything from totals, unrounded: CPC = cost ÷ clicks, CPM = cost ÷ impressions × 1,000, CTR = clicks ÷ impressions. A campaign with zero clicks in either week has no CPC; list it, never divide by zero. Ignore the `avg_cpc` column (rounded to cents).

### 3. Split the account change, then each flagged campaign

**Account mix first.** Rate effect = sum over campaigns of last week's click share × (this week's CPC − last week's CPC). Mix effect = total change − rate effect. A campaign or keyword with clicks in only one week adds nothing to the rate effect, so it lands in mix. If the account CPC rose 10% or more but mix explains at least half, say clearly that clicks moved to pricier campaigns and no single campaign got more expensive. Report brand and non-brand totals separately as well.

**Flag** campaigns at or above the flag level. List campaigns with fewer clicks that rose 30% or more as "watch" only, without a diagnosis.

**For each flagged campaign**, in this order, because a mix shift makes a campaign look pricier when no click got dearer, and a visibility gain is a choice rather than a problem:

1. **Keyword mix:** read `keywords` for both weeks filtered to the campaign and apply the same rate/mix split. If mix explains 50% or more of the rise, the finding is "Mix: clicks moved to pricier keywords"; name the two keywords whose click share grew most, with their CPCs.
2. **Price per impression vs click-through:** share from price = ln(CPM ratio) ÷ ln(CPC ratio); share from click-through = −ln(CTR ratio) ÷ ln(CPC ratio). The two add to 100%; one can be negative.
3. If price explains 50% or more:
   - impression share or absolute top impression share rose 5 points or more → **"Buying more visibility"**: higher positions or more auctions won, usually a bid or bid strategy change. Ask the account owner whether it was intended.
   - otherwise → **"Auction pressure"**: paying more per impression without gaining visibility. Rising lost impression share to rank (3 points or more) supports it. Competitors or a stricter target are the usual causes; Auction insights in Google Ads names the competitors.
4. If click-through explains 50% or more → **"Fewer clicks per impression"**. If the absolute top impression rate fell 5 points or more, position is the likely reason; otherwise relevance: read `search_terms` for both weeks and list new terms with the most impressions and few clicks.
5. Anything else → **"Mixed"**, with the three numbers.

Quality Score isn't among the fields `list_fields` returns for this source; if it appears there later, add it. Until then call click-through and position evidence what it is, and never write that quality "dropped". Brand campaigns follow the same steps, but put "check Auction insights for new bidders on the brand" first in their task.

### 4. Check engagement in GA4

On the first run, read GA4 `sessionGoogleAdsCampaignName` for this week and match names to Google Ads campaigns (lowercase, trim, collapse spaces, exact match). If campaigns with at least half of the clicks have no match, try `sessionCampaignName`. If still under half, skip this step, say the GA4 property may not be linked to this Google Ads account or may belong to another site, and put `GA4 match none` in the settings line; never pair campaigns by similar names. On later runs, `GA4 match none` means skip this step and say engagement wasn't checked.

For each flagged campaign with a match, read sessions, engaged sessions and key events for both weeks. Engagement rate = engaged sessions ÷ sessions; key events per 100 sessions. "Visitors still engage" when the engagement rate fell less than 5 points and key events per 100 sessions fell less than 20%. Also compare GA4 sessions per Google Ads click between weeks; a fall of 20% or more points to the landing page or tagging, not the auction. GA4 sessions and ad clicks count different things, so compare each with its own previous week, never with each other.

### 5. Read open tasks from earlier runs

If Asana is connected, read its `tasks` and find open tasks whose title starts with "Google Ads CPC:". For a campaign that already has one, don't create another: report whether CPC has come back down by at least half of the rise recorded in the task notes, and in a chat run propose a comment with this week's figures or, when it has come back, propose marking it complete.

### 6. Propose the tasks

Follow the change steps in `references/datapipe-tools.md`; check `list_change_actions` for `asana.task.create` and its fields. One task per flagged campaign without an open one:

- **Title:** `Google Ads CPC: <campaign> up <x>% (<week>)`
- **Notes:** the CPC, CPM, CTR, impression share and engagement figures for both weeks, the finding, what to check first (from step 3), and "Observed" vs "To check" kept apart.
- **Due:** two working days out; assignee only if the settings name one.

Bids, budgets, keywords, negatives and the Auction insights check stay in Google Ads with whoever manages the account. Say so in the report.

## Output

```
**Google Ads CPC check, <week> vs <previous week>, <currency>** (<project>)
<One or two sentences: account CPC change, how much came from campaigns getting pricier vs mix, which campaigns need a look.>

| Campaign | Clicks | CPC before → now | Change | Finding | Visitors still engage? |
(flagged campaigns first, then brand total, non-brand total, account)

**What drove each rise**: per flagged campaign, price per impression vs click-through shares, impression share and position changes, keyword mix, and what to check first
**Watch** (rose 30%+ on fewer than 100 clicks) and **No CPC** (zero clicks), only if they have rows
**Open tasks from earlier weeks**: came back down, or still up
**Changes**: proposed, waiting for approval, done, or recommended
**Data notes**: dates, account time zone, currency, row counts, GA4 match used, campaign types without impression share, anything that failed
```

If no campaign reaches the flag level, no open task needs an update and nothing failed, reply with one line: account CPC both weeks and the largest campaign change. On a first run, add the GA4 match result and the settings line after it.

On a first run, finish with the settings line:

```
Run the Datapipe Google Ads CPC check. Settings: project <name>; Google Ads <account>; brand campaigns <names or none>; GA4 <property or none>; GA4 match <Google Ads campaign | session campaign | none>; Asana <project or none>; assignee <user or none>; flag level <15% and 100 clicks>.
```

Suggest running it every Tuesday: the week before has settled by then, and rising costs compound week after week.

## Example

`references/example-report.md` shows a report with two flagged campaigns. Use it for tone and layout, never for numbers.
