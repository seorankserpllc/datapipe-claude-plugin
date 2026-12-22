---
name: datapipe-pages-traffic-no-leads
description: Match Search Console clicks and GA4 organic visits to lead events by page through Datapipe, find pages with traffic but too few leads, and propose one WordPress edit each. Run monthly.
---

# Pages with traffic but no leads

A page can hold its search traffic and still stop sending leads: the demo button got vaguer, a form moved below the fold, the page answers a different question than the searches that reach it. Search Console shows the search clicks, GA4 shows the organic visits and the lead events, WordPress holds the page itself. Matched on the page path for the same days, they give a short list of pages where visits stopped turning into leads, ranked by the leads they're missing, and one focused edit to test on each.

Before the first tool call, read `references/datapipe-tools.md`. It covers choosing the project, reading safely and proposing changes, and every step below depends on it. Field IDs, path matching and Sample data quirks are in `references/fields.md`.

## Settings

| Setting | Default | Why it matters |
|---|---|---|
| Project | the only project, or ask | Keeps one client's data apart from another's. |
| Search Console property, GA4 property, WordPress site | the only connection of each, or ask | All three must describe the same website. |
| Site host | the host of the Search Console property, such as `www.example.com` | GA4 properties often track several hosts (app, docs, a shop); pages are matched on this host only. |
| Lead event | ask; never assume | The GA4 event that means a lead, such as `generate_lead` or `demo_request`. All key events together would count newsletter sign-ups and purchases as leads. |
| Lead pages | ask on the first run; none until then | Pages where the form itself sits or that people see after it (`/demo/`, `/contact/`, `/thank-you/`). Their lead rate is distorted either way, so they're left out of the ranking. |
| Minimum visits | 300 organic sessions in the current window | Below that, a lead rate moves by chance from month to month. |
| Period | the 28 days ending three days ago, against the 28 days before | Search Console needs about two days to settle, and GA4 one to two; both sources use the same days. |
| Edit log sheet | none | A Google Sheets tab with one row per page edit, if the team keeps one. Without it, the run uses Datapipe's change history. |
| Changes on a scheduled run | none | A WordPress edit to a published page goes live right away, so edits are proposed in chat runs. A scheduled run may append rows to the edit log if the settings allow it. |

**First run with someone in the chat:** confirm the project and the three data sources, show the ten GA4 events with the most counts last month and ask which one is the lead event, ask which pages hold the form, and use defaults for the rest. End with the settings line (see "Output").

**Scheduled run (nobody to ask):** never ask questions. If the project, lead event or site host can't be settled, stop and reply with one line naming the missing settings and the settings-line format. Lead pages default to none.

## Steps

### 1. Check sources and dates

Call `list_sources`. Search Console and GA4 are required; without either there is no lead rate to rank. WordPress is required only for step 6: if it's missing, still rank the pages and say the page review needs it, with the add link. Google Sheets is optional. Work out both 28-day windows from today.

### 2. Read the windows

For each window, three reads (exact calls in `references/fields.md`):

- Search Console `web` by `page`: clicks, impressions, position.
- GA4 `property` by `landingPage`, `hostName` and `sessionDefaultChannelGroup`: sessions, engaged sessions.
- GA4 `property` by `landingPage`, `hostName`, `sessionDefaultChannelGroup` and `eventName`, filtered to the lead event: event count.

Keep only GA4 rows whose channel group is `Organic Search`, whose host is the site host and, in the event read, whose event name is the lead event, even when the read was filtered, and say how many rows were dropped. Read sessions and lead events separately: adding `eventName` to a sessions read splits each session across its events.

### 3. Match pages

Normalize every page the same way: take the path of a Search Console URL, drop the query string and fragment, decode `%20`-style characters, lowercase, and remove a trailing slash except on `/`. GA4 `landingPage` is already a path; normalize it the same way. Add up rows that land on the same path. Leave out `(not set)` landing pages and the lead pages, and count them in the data notes.

A page in Search Console with no GA4 row (or the reverse) stays on its own list. Never copy one source's number into the other: search clicks and organic sessions measure different things, and a gap between them is normal.

Then run the same-site check in `references/fields.md` ("Matching paths"). If it fails, stop before step 4 and report the two properties by name, unless the project is the Sample project (see the Sample data quirks there).

### 4. Check the site before the pages

Work out the site's organic lead rate: all organic lead events ÷ all organic sessions, for each window. Three patterns mean a page-by-page ranking would mislead, so report them first and rank nothing:

1. **No lead events at all:** zero organic lead events in both windows. The event name may be wrong or the event may not reach GA4; show the ten events with the most counts and ask (or, on a scheduled run, say the lead event setting needs checking).
2. **Lead tracking broke:** organic lead events fell by 50% or more while organic sessions fell by less than 15%. The event probably stopped firing on every page; hand it to whoever manages tracking.
3. **Visits tracking broke:** organic sessions fell by 40% or more while Search Console clicks fell by less than 15%. GA4 is missing visits (consent banner, tag change), so every lead rate is off.

### 5. Sort pages into one group

Only pages with at least the minimum visits in the current window. Check in this order, because a falling page needs attention before a page that never converted:

1. **Leads fell:** at least 10 lead events in the previous window, and the page's lead rate fell by 30% or more (relative).
2. **Below the site rate:** at least one lead event in either window, and a lead rate under half the site's organic lead rate in the current window.
3. **No lead path:** zero lead events in both windows. Many blog posts are meant to inform, so this group is a question for step 6, not a verdict.
4. **Fine:** everything else.

Rank groups 1 and 2 together by **missed leads**: current sessions × (reference rate − page lead rate now), where the reference is the page's own previous lead rate in group 1 and the site's current organic lead rate in group 2. Largest first; round to whole leads. Lead events are events, not people: one person can send two forms. Say so once, next to the table.

Leave out pages edited in the last 28 days (step 7): too early to judge.

### 6. Review the top three pages in WordPress

For the top three by missed leads, read the page with `postSlug` (try `pages`, then `posts`) and read its top ten Search Console queries for the current window. Then say, separately:

- **Observed:** the title, the first heading, every link or button that leads to a lead page and its wording, whether a form shortcode or block is in the content, and how far down the content the first one sits.
- **Possible reason:** the queries' intent against what the page offers (people searching "pricing" get no price; a guide's readers get only "Contact us"). One reason per page, tied to the evidence.

A page whose content has no link to a lead page and no form is the finding in itself. Content held in a theme template or a page builder may not appear in `Content (raw)`; if the stored content looks empty or is mostly shortcodes, say the page needs checking in the browser.

### 7. Read the edits already made

Read `list_change_requests` for WordPress changes in the last 120 days, and the edit log if one is set. For each page edited 28 or more days ago, compare the 28 days after the edit with the 28 days before: organic sessions, lead events, lead rate. Verdict after 28 days: **keep** when the lead rate rose by 20% or more and sessions didn't fall by more than 20%; **revert or rethink** when it fell by 20% or more; otherwise **no clear change**, read again next month. Compare with the site rate over the same days so a site-wide swing isn't credited to the edit.

### 8. Propose the edits

Follow the change steps in `references/datapipe-tools.md`. Check `list_change_actions` for `wordpress.page.replace`, `wordpress.post.replace`, `wordpress.page.update` and `wordpress.post.update`.

- **One edit per page, at most three.** Prefer a replace with the exact stored text, set to exactly one match (a button label, a heading, a sentence). Use update only for the title. Show the page, the field, the text removed and the text added, and the evidence.
- Never remove a form, change prices, change the slug or unpublish. Those stay with the page owner.
- Edit log: append one row per edit made (date, page, change, reason, lead rate before), if a log sheet is set.

## Output

```
**Pages with traffic but no leads, <current window> vs <previous window>** (<project>)
<One or two sentences: site organic lead rate both windows, how many pages need attention, the top page and its missed leads.>

| Page | Search clicks | Organic sessions | Lead events | Lead rate | Change | Missed leads | Group |
(groups 1 and 2, ranked by missed leads, up to 15 rows)

**Page review** (top three): observed, possible reason, proposed edit for each.
**No lead path**, **Edits from earlier runs**, **Only in one source** (only the lists that have rows)
**Changes**: proposed, waiting for approval, done, or recommended.
**Data notes**: both windows and time zones, lead event, site host, rows dropped by channel or host, lead pages left out, row counts, anything that failed.
```

If step 4 found a tracking break or no lead events, the report is that finding with the figures, and no ranking. Still name any missing data source (such as WordPress) with its add link, and end a first run with the settings line.

If no page reaches groups 1 or 2, no earlier edit needs a verdict and nothing failed, reply with one line: the site's organic lead rate for both windows and the number of pages checked.

On a first run, finish with the settings line:

```
Run the Datapipe pages with traffic but no leads check. Settings: project <name>; Search Console <property>; GA4 <property>; WordPress <site>; site host <host>; lead event <event name>; lead pages <paths or none>; minimum visits <number>; edit log <tab or none>.
```

Suggest running it monthly, on the 4th: a lead rate needs a month of visits, and edits need 28 days before they can be read.

## Example

`references/example-report.md` shows a complete report on example data. Use it for tone and layout, never for numbers.
