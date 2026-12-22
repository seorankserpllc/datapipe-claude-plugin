---
name: datapipe-outdated-facts-audit
description: Find WordPress posts that still use outdated wording from your Google Sheets facts list, rank fixes by Search Console impressions and propose exact replacements through Datapipe. Run monthly.
---

# Content audit for outdated facts

Find the old wording the team listed, read each passage, and fix the most seen first.

## Settings
- WordPress site, Search Console property: the only connection, or ask. Same site.
- Facts tab: "Facts" (fact, current wording, each old wording, last audited, owner).
- Audit log: "Fact audit log" tab, if it exists.
- Content: posts and pages.
- Fix-first level: 1,000 impressions in 90 days.
- Replacements on a schedule: none, only audited dates and log rows.

First chat run: show the facts, ask about any with no old wording, end with the settings line. Scheduled run: never ask; if the project, facts tab or a required source is missing, stop and name it.

Run the Datapipe outdated facts audit. Settings: project NAME; WordPress SITE; Search Console PROPERTY; facts tab SPREADSHEET / TAB; audit log TAB or none; content POSTS AND PAGES or POSTS; fix-first level IMPRESSIONS; replacements on a schedule NONE or FIX FIRST.

## Steps
1. WordPress and Google Sheets are required. Facts listed in chat can replace the sheet: then propose no sheet changes. Without WordPress, stop, give the add link, never call the site clean. Without Search Console, put published passages in one "Fix" group. Bing Webmaster is optional.
2. Read the `google-sheets` facts and log. The first data row is sheet row 2. No old wording: "not searched", never clean. Under 4 characters or a common phrase: read every match in context. Old wording equal to or inside the current one: skip with a note.
3. For each old wording read `wordpress` / `posts` and `pages` with `postSearch` (max 1,000 characters): `posts.id`, `title`, `status`, `link`, `modified_gmt`. It ignores capitals, not spelling or spacing. Then read `content` once per item by `postId`. Quote each sentence exactly; count occurrences. HTML entities can hide a match: note wordings not found.
4. First group that fits each passage:
   1. Logged as left: same post, fact row and wording "left as written", post not modified since. Skip, but count.
   2. Leave as written: also has the current wording, "from ... to", "used to", "previously" or "until"; is a quotation; or tells a past year or event as history. Give the signal.
   3. Check by hand: the wording names something else (a competitor's plan, a code sample), or the post is a dated announcement, release notes or webinar recap. Propose nothing.
   4. Draft, for its author: `draft`, `pending`, `private`.
   5. Fix: everything else published or scheduled (`future`).
5. Read `search-console` / `web` by `page`: `clicks`, `impressions`, `position`, 90 days ending three days ago (Pacific; max 120 a read). If cut off, filter to matched paths: `searchFilters` `includingRegex`, with `request.dimensionFilters` in dimensions. Match ignoring host case, query string, fragment and trailing slash. Split: Fix first (at or above the level); Fix next (some impressions; scheduled posts on top); Fix, no impressions (no row; not proof of no readers). Sort by impressions, then post ID.
6. Write each replacement. `find`: the shortest stored text starting with the old wording that appears exactly once, copied exactly; repeats get longer ones. `replace`: the same with the sheet's current wording, keeping HTML and sentence capitals. If it reads wrong, rewrite the whole sentence, marked "edited sentence". For links change only the path in `href`, unless the link text is in the sheet.
7. Propose, Fix first before the rest:
   - `wordpress.post.replace` or `wordpress.page.replace`: `find`, `replace`, `match` `one`, one passage per call. Published items update at once. Never match all, even if asked. With `replacements: fix first`, a scheduled run proposes only plain Fix first replacements, never edited sentences.
   - Then search again; only left, check by hand and draft passages should remain. If allowed, send changed published URLs with `bing-webmaster.url.batch` (`urls`, one per line, max 100).
   - `google-sheets.row.cells` (record: sheet row number): last audited today, only on rows searched.
   - `google-sheets.row.append` (record `new`): date, post ID, URL, fact row, old wording, decision, note. No formulas.

Never call a post correct because nothing matched. Search Console recrawls, images with old prices and deciding what is true stay with the team.

## Output
Summary; groups (posts, passages, impressions); Fix lists (post, impressions, fact, removed, added); left, check by hand, drafts, not searched, with reasons; changes; data notes. Nothing matched or failed: one line with wordings searched, posts checked, facts not searched. Suggest monthly on the 5th and after sheet changes.

## Working rules

- **Project:** use the one in the settings, or the only one. If there are several, ask; if nobody is in the chat, stop and name the missing setting. Never guess.
- **Sources:** call `list_sources` once. If one is missing, say so and get the add link from `add_data_source`. If one needs reconnecting, try the read once, then skip what depends on it.
- **Fields:** call `list_fields` before the first read of a source. If an ID differs from this skill, use the one it returns and say so.
- **Reads:** use complete days. Never invent a row or fill a gap from another source. If a result looks cut off, split the dates. State the dates, filters and row counts.
- **Changes:** propose only what `list_change_actions` allows, and skip anything already in `list_change_requests`. Show the record, the current value and the new value, then wait for a yes. On a scheduled run, propose only what the settings allow. `succeeded` is live, `pending` waits for approval; never retry either.
- **Money:** never refund, invoice, pay or move money.
- **Sample data:** label it as Sample data and propose no changes there.
