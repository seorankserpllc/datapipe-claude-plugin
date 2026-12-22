---
name: datapipe-paid-organic-overlap
description: Compare Google Ads search terms with Search Console rankings through Datapipe, find paid terms you already rank for, plan pause tests and read them on the next monthly run.
---

# Paid vs organic search terms

This job answers one question per search term: when the site already ranks near the top for a search, how many of the ad's clicks would have come anyway? Google Ads knows what each search term costs and converts but not where the site ranks. Search Console knows the organic position and clicks for the same query but not the spend. Side by side, for the same country and days, the terms fall into groups, and the useful output is a short list of pause tests with end dates, never a permanent cut.

Before the first tool call, read `references/datapipe-tools.md`. It covers choosing the project, reading safely and proposing changes, and every step below depends on it. Field IDs for this job are in `references/fields.md`.

## Settings

The job needs a few choices that only the account owner can make. Look for them in the request (a scheduled task usually carries them), then in this conversation.

| Setting | Default | Why it matters |
|---|---|---|
| Project | the only project, or ask | Keeps one client's data apart from another's. |
| Google Ads account | the only connection, or ask | An agency project can hold several. |
| Search Console property | the only connection, or ask | Must be the site the ads point to. |
| Countries | ask; never assume | Search Console counts every country unless filtered; the ads only serve where they're targeted. Use Search Console's three-letter lowercase codes, such as `usa`, `gbr`. |
| Brand terms | ask | Brand terms are where competitors bid, so they get their own group. Include common misspellings and the domain name. |
| Period | last calendar month on a scheduled run; last 28 complete days otherwise | Long enough for stable positions. |
| Test sheet | the "Paid vs organic tests" tab, if Google Sheets is connected | Lets the run skip terms already tested and read running tests. |
| Changes on a scheduled run | propose sheet rows only | Tasks for people are proposed in chat runs, or when the settings allow them. |

**First run with someone in the chat:** confirm the project and accounts, ask for the countries and brand terms in one message, and use defaults for the rest. At the end, print the settings line (see "Output") so they can paste it into a scheduled task.

**Scheduled run (nobody to ask):** never ask questions. If the project, countries or brand terms are missing, stop and reply with one line naming the missing settings and the settings-line format. Everything else has a default.

## Steps

### 1. Check the sources and dates

Call `list_sources` for the project. Google Ads and Search Console are required; Google Sheets and Asana are optional. Work out the period. Search Console needs its end date at least three days ago; if the period ends later, end both sources on the same earlier day so the days match.

### 2. Read both sources for the same days

- Google Ads, dataset `search_terms`: search term, campaign, ad group, currency, cost, clicks, conversions, impressions.
- Search Console by query, filtered to the countries (`searchFilters` with `country` and `equalsAny`): clicks, impressions, average position. Then a second read by query and page for the matched terms only, to name the page that ranks.

Note each source's row count, currency and the dates used. Google Ads reports in the account's time zone and Search Console in Pacific time, so a day can shift by a few hours; mention this once in the data notes, it doesn't change the result.

Then run the same-site check in `references/fields.md` before going further.

### 3. Match terms to queries

Normalize both sides the same way: lowercase, trim, collapse repeated spaces, and treat curly and straight quotes alike. Match exactly. Add up Google Ads rows for the same term across campaigns and ad groups, keeping the list of campaigns.

Don't merge near matches, but don't drop them either: when a term has no exact query but there's a query with the same words in a different order, or that differs only by a trailing "s", list the pair under "Check by hand" with both sets of figures. These are often the same search, and a person can decide in seconds.

A term with no Search Console row means the site rarely or never ranks for it, not that nobody searches. Search Console hides rare queries for privacy, and Google Ads hides rare search terms, so both lists cover the bigger searches.

### 4. Sort each term into one group

Work through the 20 terms with the most cost (all terms if fewer), checking in this order, because a brand term with a top position still needs a competitor check before any test:

1. **Brand, check competitors first:** contains a brand term. Recommend checking Auction insights in Google Ads before testing. Brand searches with no competitors bidding, such as login pages, are the safest tests.
2. **Too small to test:** under 20 paid clicks in the period. A pause test on so few clicks can't show a difference.
3. **Test pausing:** average position 3.0 or better and more organic clicks than paid clicks.
4. **Keep both:** average position above 3.0 up to 10.
5. **Paid carries it:** position worse than 10, or no Search Console row. If it converts from ads, it's also a content opportunity.

Average position is the average of the site's top position across impressions, so 2.3 doesn't mean always second. Say so once, next to the table.

The money at stake for "Test pausing" is its total cost in the period. Call it the spend under test, not savings: some paid clicks won't be replaced by organic ones, which is exactly what the test measures.

### 5. Read tests already running

If the test sheet is connected, read it first and use it twice:

- Leave out terms that already have a row, whatever its status, so the same test isn't proposed again.
- For each row with a start date in the past, compare the test weeks with the same number of weeks before the start: paid clicks (should be near zero if the ads were paused), organic clicks, and paid plus organic clicks combined. If a term's paid clicks didn't drop, the pause wasn't made; say so rather than judging the test. After the end date, give a verdict: keep paused when organic clicks recovered at least 80% of the combined clicks before the test and conversions held; otherwise turn the ads back on. Compare with two or three similar terms that weren't paused when you can, so a seasonal change isn't read as the test's result.

### 6. Propose the changes

Follow the change steps in `references/datapipe-tools.md`. Check `list_change_actions` for the exact Google Sheets and Asana fields.

- **A row per new test candidate** in the test sheet: term, campaigns, cost, paid clicks, conversions, organic position, organic clicks, the ranking page, plan ("Pause for 4 weeks"), start date (next Monday), end date (four weeks later) and status "to approve". Never write formulas.
- **Asana tasks**, in chat runs or when the settings allow: one for the account owner to set up the non-brand pause test with the terms and dates; one to check Auction insights for the brand terms; one for the content team to brief a page for each converting term in "Paid carries it".

Pausing ads, negative keywords, bid changes and the Auction insights check are made in Google Ads by whoever manages the account. Say so in the report.

## Output

Start with what needs attention. Use this structure:

```
**Paid vs organic, <period>, <countries>** (<project>)
<One or two sentences: spend under test, how many candidates, any running test with a verdict.>

| Group | Terms | Ad spend | Paid clicks | Organic clicks |
(one row per group, then a total)

**Test candidates**
| Search term | Ad spend | Paid clicks | Conv. | Avg. position | Organic clicks | Ranking page |

**Running tests** (only if there are any)
| Search term | Started | Paid clicks before → during | Organic clicks before → during | Verdict |

**Brand terms to check first**, **Check by hand**, **Content opportunities** (only the lists that have rows)

**Changes** — proposed, waiting for approval, done, or recommended (with the reason when a change is switched off).

**Data notes** — dates and time zones, countries, row counts, currency, terms without a Search Console row, anything that failed.
```

If no term reaches "Test pausing", no running test needs a verdict and nothing failed, reply with one line saying so, with the spend reviewed.

On a first run, finish with the settings line to paste into a scheduled task:

```
Run the Datapipe paid vs organic check. Settings: project <name>; Google Ads <account>; Search Console <property>; countries <codes>; brand terms <terms>; test sheet <tab or none>.
```

Suggest running it monthly, on the 2nd: tests need weeks to read, and a monthly run catches new candidates and closes finished tests.

## Example

`references/example-report.md` shows a complete report on example data, including a running test's verdict. Use it for tone and layout, never for numbers.
