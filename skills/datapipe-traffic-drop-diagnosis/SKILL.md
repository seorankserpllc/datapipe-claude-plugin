---
name: datapipe-traffic-drop-diagnosis
description: Find out why website traffic dropped through Datapipe. Compare GA4 channels, Search Console and Google Ads over matching weeks and draft the likely cause for review. Use when sessions fall.
---

# Why website traffic dropped

Find the channel that lost visits, one likely cause and checks. Read only; nothing is sent.

## Settings
- GA4, Search Console, Google Ads: the only connection, or ask. Same site.
- Brand terms: ask, never assume. Include misspellings and the domain name.
- Drop threshold: sessions down 15%+ against both last week and four weeks ago.
- Known changes (launches, tags, pauses, sales, holidays): none; ask on a first run.
- Paid channels: Paid Search, plus Cross-network with Performance Max.

End a first run with the settings line. Scheduled run: never ask; if project or brand terms are missing, stop and name them.

Run the Datapipe traffic drop check. Settings: project NAME; GA4 PROPERTY; Search Console PROPERTY or none; Google Ads ACCOUNT or none; brand terms TERMS; known changes DATE: CHANGE or none.

## Steps
1. GA4 is required. Search Console and Google Ads are optional: skip a missing one's branch, give the add link, say what stays open. If a named account isn't listed, skip it, list the others. This week: 7 days ending three days ago. Last week: the 7 before. Four weeks ago: 28 days earlier. Last year: 364 days earlier, and the 7 days before that.
2. Read totals:
   - `ga4` / `property`: `date`, `sessions`, four weeks ago to now in one read, last year in another. Sum weeks yourself.
   - `search-console` / `web` by `date`: `clicks`, `impressions`, `ctr` (0-1), `position`, same days and last year's week.
   - `google-ads` / `daily`: `daily.date`, `daily.currency`, `daily.clicks`, `daily.cost`, `daily.impressions`. Currency units, not micros; never add currencies.
   Drop days outside the range. If a source lacks a day, drop that weekday from all its weeks and say so. Time zones: GA4 property's, Search Console Pacific, Google Ads account's.
3. Read GA4 by `sessionDefaultChannelGroup` (`sessions`, `engagedSessions`, `keyEvents`) for the three weeks. If the threshold isn't met, give the short reply and stop, naming any channel with 10%+ of sessions that fell 30%+ against both weeks.
4. Give each channel's change and share of the net loss; investigate the one or two making half+. Same-site check, last week: Organic Search sessions / search clicks, and paid sessions / ad clicks, are normally 0.4 to 2.5. Outside that, the account may be another site's, or another platform shares the channel: say so, name no cause from it.
5. First cause that fits; report what you checked before it.
   1. Known change or season: a known change falls in either week, or last year's week-on-week change is within 10 points of this year's.
   2. Tracking: search clicks and ad clicks each moved under 10%, and three or more channels holding 5%+ each fell 10%+. Find the first day sessions fell 25%+ against the same weekday a week earlier; check tag, consent and releases.
   3. Paid search: GA4 paid and ad clicks fell, ad clicks by 15%+. Read `campaigns` once per week (no dates): `campaign`, `campaign_status`, `clicks`, `cost`, `search_budget_lost_impression_share`, `search_rank_lost_impression_share`, prefixed `campaigns.`; shares are 0-1. Cost zero: paused, billing, budget, end date, approvals. Budget-lost up 10 points: budget. Rank-lost up 10 points: bids, quality or competition. Ad clicks held but paid sessions down 15%+: untagged visits (auto-tagging, redirects, consent).
   4. Organic: Organic Search fell 15%+. If search clicks fell too, split `query` by brand: `searchFilters` `includingRegex`, then `excludingRegex`, `(?i)term1|term2`, with `request.dimensionFilters` in dimensions; recheck rows. Never compare with totals: rare queries are hidden. Brand down 15%+: fewer name searches. Non-brand impressions down 15% and position worse by 0.5+: rankings. Impressions down, position steady: demand or season. Impressions steady, click rate down 15%+: layout or snippets. By `page`: five pages with 60%+ of the loss is page-specific, else site-wide. Search clicks held: tracking or channel grouping, not SEO.
   5. Other. Email: a send missing this week. Referral: name the `sessionSource` that fell. Direct: untagged links or tracking. Paid Social, Display: ask who runs them.
6. Draft for the owner: observations with numbers, likely cause, what would rule it out, checks with who and where. Then a client draft, three or four plain sentences, marked as a draft.

Never add sessions, search clicks and ad clicks together. Never call a likely cause the cause.

## Output
Summary; sources by week; channels; what the data shows; likely cause; checks; client draft (not sent); data notes. No drop: one line with this week's sessions and both changes. Suggest every Wednesday.

## Working rules

- **Project:** use the one in the settings, or the only one. If there are several, ask; if nobody is in the chat, stop and name the missing setting. Never guess.
- **Sources:** call `list_sources` once. If one is missing, say so and get the add link from `add_data_source`. If one needs reconnecting, try the read once, then skip what depends on it.
- **Fields:** call `list_fields` before the first read of a source. If an ID differs from this skill, use the one it returns and say so.
- **Reads:** use complete days. Never invent a row or fill a gap from another source. If a result looks cut off, split the dates. State the dates, filters and row counts.
- **Changes:** propose only what `list_change_actions` allows, and skip anything already in `list_change_requests`. Show the record, the current value and the new value, then wait for a yes. On a scheduled run, propose only what the settings allow. `succeeded` is live, `pending` waits for approval; never retry either.
- **Money:** never refund, invoice, pay or move money.
- **Sample data:** label it as Sample data and propose no changes there.
