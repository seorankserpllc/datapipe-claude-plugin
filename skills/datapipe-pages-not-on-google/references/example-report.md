# Example report (example data)

Every figure below is made up to show the layout and tone. Never reuse these numbers.

---

**Not on Google, Nov 2–29, 2026** (Shiftly)
Of 52 published posts, 15 aren't found on Google for the search they were written for. Two moved into a problem cause this week: the payroll export guide now carries a noindex, and the team schedule template stopped showing for its own search.

| Cause | Posts | What fixes it |
|---|---|---|
| Technical problem | 3 | SEO plugin settings and link fixes |
| Not indexed | 4 | Content and internal links (1 is too new) |
| Thin or out of date | 3 | A refresh once facts are confirmed |
| Shows for a different search | 2 | SEO title and meta description, or keep the search it wins |
| Outranked (past position 40) | 3 | Links, not rewrites |
| Found for its search | 37 | No change |
| **Total** | **52** | |

**Moved into a problem cause**
- Payroll export guide: found → technical. URL Inspection shows Indexing allowed `BLOCKED_BY_META_TAG`; it had 640 impressions Oct 5–Nov 1 and none since. WordPress shows it was edited on Nov 6.
- Team schedule template: found → shows for a different search. All 1,200 impressions now come from "shift templates"; "team schedule template" (inferred) has none, against position 12.8 in the earlier window.

**Top five fixes**

| Post | Cause | Impressions | Own query (position) | Evidence | Fix |
|---|---|---|---|---|---|
| Minimum wage increases | Out of date | 4,100 | minimum wage increases (18.6) | Last edited Jan 6, 2025; title says 2025 | Refresh once the team confirms the 2026 figures; retitle without the year |
| Shift planning checklist | Different search | 3,300 | shift planning checklist, inferred (none) | All impressions for "shift templates" | Choose: retitle around the checklist, or keep "shift templates" and write a checklist post |
| Labor cost percentage | Technical (links) | 2,900 | labor cost percentage (11.4) | 3 internal links return 404 in the Nov 28 audit | Replace the 3 links with the live posts they meant |
| Employee scheduling software | Outranked | 1,800 | employee scheduling software (58.3) | Indexed, 2,400 words, edited Aug 2026, no audit issues | Internal links from 3 found posts and a link outreach work item |
| Team schedule template | Different search | 1,200 | team schedule template, inferred (none) | Moved this week, see above | New SEO title and meta description around "team schedule template" |

**Too new**: Clopening shifts (published Nov 27, "URL is unknown to Google"): inspect again next week.

**Inferred queries to confirm**: shift planning checklist, team schedule template, and 9 others with fewer impressions. A Target queries tab would fix them in place.

**Changes**
- Waiting for approval: 3 link replacements in "Labor cost percentage", and a new SEO title and meta description for "Team schedule template".
- Recommended: the minimum wage refresh (needs confirmed figures); the shift planning checklist choice. The link outreach work item: PageOptimized changes are switched off in this project; the owner, an admin or a project manager can turn them on on the Changes page.
- Stays with the team: removing the noindex on the payroll export guide in the SEO plugin, then requesting indexing in Search Console.
- Log: 2 rows added to "Not on Google log".

**Data notes**: Search Console Nov 2–29 and Oct 5–Nov 1 in Pacific time, filtered to /blog/, 1,940 page and query rows. PageOptimized audit completed Nov 28, 2026, 61 pages crawled. 6 posts inspected (all with no impressions), results from Dec 2. WordPress: 52 published posts. 11 target queries inferred from slugs.
