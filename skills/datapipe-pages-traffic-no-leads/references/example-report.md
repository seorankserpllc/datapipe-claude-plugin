# Example report (example data)

Every figure below is made up to show the layout and tone. Never reuse these numbers.

---

**Pages with traffic but no leads, Nov 3–30 vs Oct 6–Nov 2, 2026** (Brightline Reports)
The site's organic lead rate slipped from 1.10% to 1.00%. Five pages need attention; the agency reporting guide is missing about 54 demo requests a month against the site rate, and the pricing page's lead rate fell 46% while its search clicks fell 30%.

| Page | Search clicks | Organic sessions | Lead events | Lead rate | Change | Missed leads | Group |
|---|---|---|---|---|---|---|---|
| /blog/agency-reporting-guide | 5,920 | 6,840 | 14 | 0.20% | −16% | 54 | Below the site rate |
| /blog/client-reporting-template | 3,610 | 4,120 | 12 | 0.29% | −13% | 29 | Below the site rate |
| /pricing | 2,140 | 2,610 | 26 | 1.00% | −46% | 22 | Leads fell |
| /blog/kpi-dashboard-examples | 2,580 | 2,960 | 11 | 0.37% | −13% | 19 | Below the site rate |
| /features/scheduled-reports | 1,180 | 1,390 | 9 | 0.65% | −56% | 12 | Leads fell |

Lead events count `demo_request` events, not people: one person can send two forms.

**Page review**

1. **/blog/agency-reporting-guide**
   - Observed: title "Agency reporting: the complete guide". Top queries are "agency reporting software", "client reporting tool for agencies" and "agency report template". The only link to a lead page is "Contact us" in the last paragraph, about 2,400 words down. No form in the content.
   - Possible reason: most searchers are comparing tools, and the page offers no next step until the very end.
   - Proposed edit (replace text, one match): after the intro sentence "This guide covers what to put in an agency report and how to automate it." add a line linking to /demo/: "See a finished agency report in a 20-minute demo."
2. **/blog/client-reporting-template**
   - Observed: the template downloads straight from a "Download the PDF" button. No link to /demo/ anywhere in the content.
   - Possible reason: readers get what they came for and have no reason to go further.
   - Proposed edit (replace text, one match): change the closing sentence "Use the template for your next client meeting." to "Use the template for your next client meeting, or book a demo to see it filled in automatically." with the demo link.
3. **/pricing**
   - Observed: title "Pricing". Top queries are "agency reporting plans" and "reporting tool pricing". The demo button says "Contact us".
   - Possible reason: the button doesn't say what happens next. Lead events fell from 69 to 26 while search clicks fell 30%, so the page converts fewer of the visits it still gets.
   - Proposed edit (replace text, one match): button label "Contact us" → "Book a product demo".

**Edits from earlier runs**
| Page | Edited | Lead rate 28 days before → after | Sessions before → after | Verdict |
|---|---|---|---|---|
| /features/white-label-reports | Oct 7 | 0.82% → 1.12% | 1,960 → 1,890 | Keep: +37% while the site rate fell 9% |

**Changes**
- Proposed, waiting for your yes: the three edits above, each in WordPress with the exact text removed and added.
- Stays with the page owner: forms, layout changes outside the stored content, and anything on the /demo/ page itself.

**Data notes**: Search Console and GA4 both Nov 3–30 and Oct 6–Nov 2; Search Console in Pacific time, GA4 in the property's time zone. Lead event `demo_request`, host www.example.com. Organic sessions 48,200 now vs 50,100 before; organic lead events 482 vs 551. Left out: /demo/, /contact/, /thank-you/ (lead pages), 1,240 `(not set)` sessions, and 318 GA4 rows from app.example.com. 412 Search Console pages, 388 GA4 organic landing pages; 27 pages are in only one source.
