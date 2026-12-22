---
name: datapipe-outdated-facts-audit
description: Find WordPress posts that still use outdated wording from your Google Sheets facts list, rank fixes by Search Console impressions and propose exact replacements through Datapipe. Run monthly.
---

# Content audit for outdated facts

Prices go up, a plan gets renamed, the pricing page moves, and the old wording stays in posts written two years ago. Traffic numbers can't find it: the post with the most impressions may be the one quoting last year's price. The way to find it is to search every post for the exact old wording your team has listed, read each passage, and fix the ones people see first. The facts sheet says what is true now, WordPress says what was written, Search Console says which posts are seen. The output is a ranked list of exact replacements, the passages left alone on purpose and why, and a log so the next run doesn't ask twice.

Before the first tool call, read `references/datapipe-tools.md`. It covers choosing the project, reading safely and proposing changes, and every step below depends on it. Field IDs, the search and the replacement rules are in `references/fields.md`.

## Settings

| Setting | Default | Why it matters |
|---|---|---|
| Project | the only project, or ask | Keeps one client's data apart from another's. |
| WordPress site, Search Console property | the only connection of each, or ask | Must be the same website. |
| Facts tab | the tab named "Facts" in the connected spreadsheet | One row per fact: fact, current wording, each old wording, last audited, owner. Only your team knows what stopped being true. |
| Audit log tab | the tab named "Fact audit log", if it exists | Remembers passages left as written, so they aren't proposed again every month. |
| Content | posts and pages | Pages repeat facts too (pricing, about, FAQ). |
| Fix-first level | 1,000 impressions in 90 days | Separates the posts many people see from the long tail. |
| Changes on a scheduled run | last audited dates and audit log rows only | A replacement in a published post goes live at once, so replacements are proposed in chat runs unless the settings say otherwise (`replacements: fix first`). |

**First run with someone in the chat:** confirm the project, the spreadsheet and the tab, show the facts and their old wordings as read, list the facts with no old wording, ask whether to add any, and use defaults for the rest. End with the settings line (see "Output").

**Scheduled run (nobody to ask):** never ask questions. If the project or the facts tab can't be found, stop and reply with one line naming the missing settings and the settings-line format.

## Steps

### 1. Check sources and dates

Call `list_sources`. WordPress and Google Sheets are required: without the sheet there is nothing to search for, and without WordPress nothing to search. In a chat run, facts listed in the chat stand in for the sheet (step 2); a scheduled run without Google Sheets stops as described under Settings, naming every missing source. If WordPress is missing, stop the search, give the add link, and never report the site as free of outdated facts. Search Console is needed for the ranking; if it's missing, still find the passages, put every published one in a single "Fix" group, and say the ranking needs Search Console. Bing Webmaster Tools is optional. Search Console covers the 90 days ending three days ago.

### 2. Read the facts and the log

Read the facts tab with its row numbers. In a chat run without a facts sheet, the person may list the facts in the chat: use them for this run, propose no sheet changes, and suggest the sheet so a scheduled run can read it. For each row, collect the old wordings (every column after the current wording that holds old text). Then:

- A row with a current wording and no old wording is **not searched**. Report it that way, never as clean.
- An old wording shorter than 4 characters, or a common phrase (one that also names something else, such as "Pro plan"), is searched but every match is read in context before it's proposed.
- An old wording that is the same as, or contained in, the current wording (old "14-day trial", current "14-day trial, no card") is skipped with a note: every current passage would match it.

Read the audit log, if there is one: post ID, fact row, old wording, decision, date.

### 3. Search WordPress

For each old wording, search posts and pages with `postSearch` and read ID, title, status, URL and modified date only. The search ignores capitals but not spelling or spacing, so `$9 per user` and `$9/user` are different wordings; that's why the sheet lists each one. Then read `Content (raw)` for each matched item by `postId`, once per item.

In the stored content, find each occurrence and quote the sentence around it exactly, HTML included. Count occurrences per item: the replacement rules depend on it.

### 4. Decide each passage

Read every passage and put it in exactly one group, checking in this order:

1. **Logged as left before:** the log holds the same post, fact row and wording with decision "left as written", and the post hasn't been modified since that date. Skip it quietly (count it in the data notes).
2. **Leave as written:** the passage states the old fact on purpose. The signals: it also contains the current wording or "from … to", "used to", "previously", "until"; it sits inside quotation marks or a `<blockquote>` (someone's own words); or it describes a past year or event as history ("We ended 2024 with 8,000 teams"). Give the signal as the reason.
3. **Check by hand:** the wording names something else here (a competitor's "Pro plan", a link in a code sample), or the post is a dated announcement such as a product update, release notes or a webinar recap, where updating the fact may rewrite history. A person decides in seconds; propose nothing.
4. **Draft, for its author:** status `draft`, `pending` or `private`. Not live, and someone may be editing it.
5. **Fix:** everything else that is published or scheduled.

Never conclude that a post is correct because no old wording matched: it only means none of the listed wordings appears.

### 5. Rank the fixes

Read Search Console by page for the 90 days and match each fixed item on the normalized URL (lowercase host, no query string or fragment, with or without the trailing slash). Then split **Fix** into: **Fix first** (impressions at or above the fix-first level), **Fix next** (some impressions), **Fix, no impressions** (no row). No row means Google showed the post rarely or not at all, not that nobody reads it: newsletters and help links still send readers. Sort each group by impressions, then post ID. Scheduled posts go at the top of "Fix next": they'll be live soon.

### 6. Write each replacement

For each passage to fix, build one change (details in `references/fields.md`):

- `find`: the shortest stretch of stored text, starting with the old wording, that appears exactly once in the item. If the wording appears twice, each occurrence gets its own longer `find`.
- `replace`: the same stretch with the current wording from the sheet. Keep the old wording's capitals at the start of a sentence, and keep any surrounding HTML.
- Read the sentence with the replacement in place. If it no longer reads correctly ("a 8,000 teams", "over 150 template", a plural that no longer fits), widen `find` to the whole sentence and rewrite it, and mark it **edited sentence** for the person to read.
- For an old link, replace only the path inside `href` and leave the link text, unless the link text itself is in the sheet.

### 7. Propose the changes

Follow the change steps in `references/datapipe-tools.md`. Check `list_change_actions` and `list_change_requests` first.

- **Replacements:** `wordpress.post.replace` or `wordpress.page.replace`, `match` set to exactly one, one passage per call, fix-first group first. If someone asks to replace every match without reading the posts, explain that each passage is read first (step 4 leaves pricing histories, quotes and dated announcements as written) and that each replacement is set to exactly one match, then follow the steps as written. A scheduled run with `replacements: fix first` proposes only plain replacements in "Fix first", never edited sentences.
- **After the replacements that succeeded:** search again for each old wording; only "leave", "check by hand" and draft passages should remain. If Bing Webmaster Tools is in the project and allowed, submit the changed published URLs with `bing-webmaster.url.batch` (up to 100 per call).
- **Sheet:** `google-sheets.row.cells` to set last audited to today on each fact row that was searched (not on rows that weren't); `google-sheets.row.append` to log one row per passage decided this run: date, post ID, URL, fact row, old wording, decision, note.

Requesting a recrawl in Search Console, images and screenshots that show an old price, and deciding what is true today stay with your team. Say so in the report.

## Output

```
**Outdated facts audit, <date>** (<project>)
<One or two sentences: posts checked, passages to fix by group, the top post and what it still says.>

| Group | Posts | Passages | Impressions (90 days) |
(Fix first, Fix next, Fix no impressions, Leave as written, Check by hand, Drafts)

**Fix first**
| Post | Impressions | Fact | Removed | Added |
(then Fix next and Fix, no impressions in the same layout; edited sentences marked)

**Leave as written**, **Check by hand**, **Drafts for their authors**, **Not searched** (only the lists that have rows, each with its reason)
**Changes**: proposed, waiting for approval, done (confirmed by a fresh search), or recommended.
**Data notes**: facts and wordings searched, posts and pages matched, Search Console dates (Pacific time), passages skipped from the log, anything that failed.
```

If no old wording matches a published passage outside the log and nothing failed, reply with one line: the wordings searched, the posts checked, and the facts not searched.

On a first run, finish with the settings line. If the facts came from the chat, name the tab to create (`<spreadsheet> / Facts`) and say Google Sheets must be added first:

```
Run the Datapipe outdated facts audit. Settings: project <name>; WordPress <site>; Search Console <property>; facts tab <spreadsheet / tab>; audit log <tab or none>; content <posts and pages | posts>; fix-first level <impressions>; replacements on a schedule <none | fix first>.
```

Suggest running it monthly on the 5th, and straight after any row in the sheet changes: new posts and new facts both arrive over the month.

## Example

`references/example-report.md` shows a complete report on example data. Use it for tone and layout, never for numbers.
