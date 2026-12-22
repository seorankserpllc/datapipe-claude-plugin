---
name: datapipe-paid-organic-overlap
description: Compare Google Ads search terms with Search Console rankings through Datapipe, find paid terms you already rank for, plan pause tests and read them on the next monthly run.
---

# Paid vs organic search terms

When the site already ranks near the top for a search, how many of the ad's clicks would have come anyway? Plan pause tests with end dates, never a permanent cut.

## Settings
- Google Ads account, Search Console property: the only connection, or ask. Same site.
- Countries: ask, never assume. Three-letter lowercase codes, such as `usa`.
- Brand terms: ask. Include misspellings and the domain name.
- Period: last calendar month on a scheduled run, else the last 28 complete days.
- Test sheet: "Paid vs organic tests" tab, if Google Sheets is connected.
- Changes on a scheduled run: sheet rows only; tasks if settings allow.

End a first run with the settings line. Scheduled run: never ask; if project, countries or brand terms are missing, stop and name them.

Run the Datapipe paid vs organic check. Settings: project NAME; Google Ads ACCOUNT; Search Console PROPERTY; countries CODES; brand terms TERMS; test sheet TAB or none.

## Steps
1. Google Ads and Search Console are required; if one is missing, give the add link. Google Sheets and Asana are optional. Search Console must end at least three days ago; if the period ends later, end both sources on the same earlier day.
2. Read the same days:
   - `google-ads` / `search_terms`: `search_term`, `campaign`, `ad_group`, `currency`, `cost`, `clicks`, `conversions`, `impressions`, prefixed `search_terms.`. One row per term, campaign and ad group for the period; no dates. Cost is in currency units, not micros. Round conversions to one decimal.
   - `search-console` / `web` by `query`: `clicks`, `impressions`, `position`. Filter countries with `searchFilters` (`country`, `equalsAny`, comma-separated codes) and put `request.dimensionFilters` in dimensions, or the read fails.
   - The same by `query` and `page`, for matched terms only. Name the page with most clicks; note others.
   Google Ads uses the account's time zone (not returned), Search Console Pacific; days can shift by a few hours. Both hide rare searches; Search Console gives top rows only.
3. Check it is one site: a brand term should appear among the queries. If fewer than 2 of the top 20 paid terms match anything, stop and name both accounts.
4. Match exactly after lowercasing, trimming, collapsing spaces and unifying quotes. Add up a term's rows across campaigns and ad groups; keep the campaign list. If only word order or a trailing "s" differs, don't merge: list both under "Check by hand" with figures. No Search Console row means the site rarely or never ranks, not that nobody searches.
5. First group that fits, for the 20 terms with most cost:
   1. Brand, check competitors first: contains a brand term. Check Auction insights before testing; with no competitors bidding they are the safest tests.
   2. Too small to test: under 20 paid clicks.
   3. Test pausing: average position 3.0 or better and more organic than paid clicks.
   4. Keep both: position above 3.0 up to 10.
   5. Paid carries it: worse than 10, or no Search Console row. If it converts, a content opportunity.
   Say once that average position is not a fixed rank. The cost under "Test pausing" is "spend under test", never savings.
6. Read the test sheet. Don't propose terms that already have a row, whatever the status. For started tests, compare the test weeks with the same number of weeks before: paid, organic and combined clicks. If paid clicks didn't drop, the pause wasn't made: say so, don't judge. After the end date: keep paused if organic clicks recovered at least 80% of the combined clicks before the test and conversions held; otherwise turn the ads back on. Compare two or three similar unpaused terms if you can.
7. Propose:
   - `google-sheets.row.append`, one row per new candidate: term, campaigns, cost, paid clicks, conversions, organic position, organic clicks, ranking page, plan "Pause for 4 weeks", start (next Monday), end (four weeks later), status "to approve". No formulas.
   - `asana` tasks, in chat or if settings allow: account owner sets up the non-brand pause test; check Auction insights for brand terms; content team briefs a page per converting "Paid carries it" term. `list_change_actions` gives the action and fields.

Pausing ads, negative keywords, bids and the Auction insights check stay with whoever manages Google Ads.

## Output
Summary (spend under test, candidates, verdicts); groups (terms, spend, paid and organic clicks, total); test candidates with ranking page; running tests; brand terms; check by hand; content opportunities; changes; data notes. No candidate, verdict or failure: one line with the spend reviewed. Suggest monthly on the 2nd.

## Working rules

- **Project:** use the one in the settings, or the only one. If there are several, ask; if nobody is in the chat, stop and name the missing setting. Never guess.
- **Sources:** call `list_sources` once. If one is missing, say so and get the add link from `add_data_source`. If one needs reconnecting, try the read once, then skip what depends on it.
- **Fields:** call `list_fields` before the first read of a source. If an ID differs from this skill, use the one it returns and say so.
- **Reads:** use complete days. Never invent a row or fill a gap from another source. If a result looks cut off, split the dates. State the dates, filters and row counts.
- **Changes:** propose only what `list_change_actions` allows, and skip anything already in `list_change_requests`. Show the record, the current value and the new value, then wait for a yes. On a scheduled run, propose only what the settings allow. `succeeded` is live, `pending` waits for approval; never retry either.
- **Money:** never refund, invoice, pay or move money.
- **Sample data:** label it as Sample data and propose no changes there.
