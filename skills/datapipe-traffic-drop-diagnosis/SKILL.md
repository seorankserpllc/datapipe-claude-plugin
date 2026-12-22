---
name: datapipe-traffic-drop-diagnosis
description: Find out why website traffic dropped through Datapipe. Compare GA4 channels, Search Console and Google Ads over matching weeks and draft the likely cause for review. Use when sessions fall.
---

# Why website traffic dropped

When sessions fall, the first guess is usually SEO, and the first fix is often aimed at the wrong channel. Three sources answer the question between them: GA4 shows which channel lost the visits, Search Console shows whether Google searches and clicks fell too, and Google Ads shows whether paid clicks stopped. A drop that only GA4 sees points to tracking. Compared over matching complete weeks, in a fixed order, they turn "traffic is down" into one likely cause, the evidence for it and the checks that would confirm it, drafted for the owner to review before anyone tells a client.

Before the first tool call, read `references/datapipe-tools.md`. It covers choosing the project and reading safely. Field IDs, the brand split and the Sample data quirks are in `references/fields.md`.

## Settings

| Setting | Default | Why it matters |
|---|---|---|
| Project | the only project, or ask | Keeps one client's data apart from another's. |
| GA4 property, Search Console property, Google Ads account | the only connection of each, or ask | They must all describe the same site. |
| Brand terms | ask; never assume | Splits search clicks into brand and non-brand. Fewer people searching the name is a demand question; non-brand losses are a ranking question. Include misspellings and the domain name. |
| Drop threshold | sessions down 15% or more against both the week before and the same week four weeks earlier | One unusual comparison week, such as a holiday, shouldn't start an investigation. |
| Known changes | none | Dates of launches, migrations, tag changes, campaign pauses, sales or holidays. A planned change explains a drop before any guess does. |
| Paid channels | GA4 Paid Search, plus Cross-network when the account runs Performance Max | Where Google Ads clicks land in GA4. |

**First run with someone in the chat:** confirm the project and accounts, ask for the brand terms and any known changes in one message, and use defaults for the rest. End with the settings line.

**Scheduled run:** never ask questions. If the project or brand terms are missing, stop and reply with one line naming the missing settings and the settings-line format.

This job reads only. It drafts an explanation for the owner and never sends anything to a client.

## Steps

### 1. Check sources and dates

Call `list_sources`. GA4 is required: without it there are no sessions to explain. Search Console and Google Ads are each optional; a missing one removes its branch below, and the report says which question stayed open. The same goes for an account the settings name that `list_fields` doesn't show: skip that branch and list the accounts you can see, because another account's figures would explain a different site. Work out four weeks of 7 days, all ending on the same weekday so weekly patterns cancel out:

- **This week:** the 7 days ending three days ago (Search Console needs two days to settle, and GA4 up to 48 hours).
- **Last week:** the 7 days before. **Four weeks ago:** the same 7 weekdays 28 days earlier.
- **Last year:** the same 7 weekdays 364 days earlier, and the 7 days before them, for the seasonality check only.

### 2. Read the totals

- GA4 `property`: `date` and `sessions` from the start of four weeks ago to the end of this week in one read, plus last year's two weeks in another. Sum each week yourself from the daily rows.
- Search Console `web` by `date`: clicks, impressions, click rate, position, for the same days and last year's week.
- Google Ads `daily`: date, currency, clicks, cost, impressions, for the same days.

Drop any row outside the dates you asked for and note a missing day. When a source lacks a day in any week, compare that source's weeks on the weekdays present in all of them (leave the same weekday out of every week) and say so: a week one day short reads as a drop of about 15% and would trip the thresholds below. State each source's time zone once (GA4 the property's, Search Console Pacific, Google Ads the account's); a few hours' shift doesn't change a weekly comparison.

### 3. Decide whether there's a drop

Continue only if this week's sessions fell by the drop threshold against **both** last week and four weeks ago. Otherwise give the quiet reply below; if one channel holding at least 10% of sessions fell 30% or more against both weeks, add it to that line, because a small channel can break without moving the total. For that check, read GA4 by `sessionDefaultChannelGroup` (sessions, engaged sessions, key events) once for each of the three weeks.

### 4. Find where the visits went

Use the channel reads for this week and last week. For each channel give the change and its share of the net loss. The channel or two that make up at least half of the net loss are where the investigation goes. Then run the checks in `references/fields.md` that the sources describe the same site.

### 5. Work through the causes in this order

Stop at the first that fits, but report what you checked before it:

1. **Known change or season.** A known change falls in either week, or last year's same week moved within 10 points of this year's change against its own previous week. Lead with it; the remaining steps only confirm it.
2. **Tracking.** GA4 sessions fell, but Search Console clicks and Google Ads clicks each moved less than 10%, and at least three channels holding 5% or more each fell 10% or more. Find the first day sessions fell 25% or more against the same weekday a week earlier; that's the day to check the tag, consent banner and site releases.
3. **Paid search.** GA4 paid channels fell and Google Ads clicks fell 15% or more. Read `campaigns` for both weeks and name the campaigns that lost the clicks: cost dropped to zero (paused, or enabled but stopped: check budget, billing, end date and ad approvals), budget-lost impression share up 10 points or more (budget), rank-lost impression share up 10 points or more (bids, quality or competition). If Google Ads clicks held but GA4 paid sessions fell 15% or more, the visits are arriving untagged: auto-tagging, redirects that drop the click ID, or consent.
4. **Organic search.** GA4 Organic Search fell 15% or more. If Search Console clicks fell too, split brand and non-brand clicks: brand down 15% or more is fewer people searching the name; non-brand with impressions down 15% and position worse by 0.5 or more is rankings; impressions down with steady position is demand or season; steady impressions with click rate down 15% or more is the search result layout or snippets. Then read Search Console by `page` for both weeks: if five pages hold 60% or more of the loss, it's page-specific; otherwise site-wide. If Search Console clicks held while GA4 organic fell, it's tracking or channel grouping, not SEO.
5. **Other channels.** Email: was there a send in last week that this week lacked? Referral: read `sessionSource` for Referral in both weeks and name the source that fell. Direct: often untagged links or tracking. Paid Social and Display aren't in Google Ads: ask who runs them.

Never add sessions, search clicks and ad clicks together: they count different things, so compare their direction. Never call a likely cause the cause; say what would confirm or rule it out.

### 6. Draft the explanation

Write it for the owner first: observations with their numbers, then the likely cause marked as likely, then numbered checks with who makes them and where. Then a client draft of three or four plain sentences, marked as a draft. Nothing is sent.

## Output

```
**Traffic check, <this week>** (<project>)
<One or two sentences: the drop, the channel that lost the visits, the likely cause, marked as likely.>

| Source | Four weeks ago | Last week | This week | Change vs last week |
(GA4 sessions; Search Console clicks and impressions; Google Ads clicks and cost)

| Channel | Last week | This week | Change | Share of the loss |

**What the data shows**: observations, each with its number
**Likely cause**: the hypothesis, why it fits, what would rule it out
**Checks to run**: numbered, each with who and where
**Draft for the client** (not sent)
**Data notes**: dates and time zones, brand terms, row counts, sources missing or failed, same-site check results.
```

If there's no drop, reply with one line: this week's sessions against last week and four weeks ago, with both changes.

On a first run, finish with the settings line:

```
Run the Datapipe traffic drop check. Settings: project <name>; GA4 <property>; Search Console <property or none>; Google Ads <account or none>; brand terms <terms>; known changes <date: change; ... or none>.
```

Suggest running it every Wednesday, so "this week" is Monday to Sunday: a drop caught in its first week is far easier to explain and fix.

## Example

`references/example-report.md` shows a report where paid search stopped. Use it for tone and layout, never for numbers.
