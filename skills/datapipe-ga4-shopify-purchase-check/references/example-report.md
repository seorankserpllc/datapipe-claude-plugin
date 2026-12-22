# Example report (example data)

Every figure below is made up to show the layout and tone. Never reuse these numbers.

---

**GA4 purchase check, Nov 2–8, 2026** (Northwind Coffee)
Purchase tracking broke on Nov 5: GA4 found 78 of the store's 128 orders from Nov 5–8 (61%), against 98% the week before. Store orders held steady, so this is tracking, not a sales drop.

| Day | Shopify orders | Found in GA4 | Share |
|---|---|---|---|
| Nov 2 | 31 | 30 | 97% |
| Nov 3 | 33 | 33 | 100% |
| Nov 4 | 32 | 31 | 97% |
| Nov 5 | 30 | 19 | 63% |
| Nov 6 | 34 | 20 | 59% |
| Nov 7 | 33 | 21 | 64% |
| Nov 8 | 31 | 18 | 58% |
| Baseline, Oct 26–Nov 1 | 221 | 217 | 98% |

**Missing from GA4**: Nov 2 #4815; Nov 4 #4870; Nov 5 #4911, #4914, #4917 … (52 orders, full list in the brief)

**In GA4 with no order**: TEST-0091, TEST-0092, TEST-0093 on Nov 6 (test purchases)

**Tag Manager**: live version 38 has an unpaused GA4 event tag "GA4 - purchase", fired by "CE - checkout_completed", with no extra consent required. The "Purchase tag fix" workspace holds an unpublished change to that tag. Check in Tag Manager: the trigger's conditions, when version 38 was published, and the workspace change.

**Questions for the store team**: were #4815 (Nov 2) and #4870 (Nov 4) created in Shopify admin? Who placed the three TEST- purchases on Nov 6?

**Brief for the tag owner**
- Observed: from Nov 5, about 4 in 10 orders send no purchase event; the tag is live and unpaused; an unpublished workspace change touches it.
- To check: whether version 38 went live around Nov 5, and whether the checkout_completed event still fires on every thank-you page (Preview mode on a test order, then GA4 DebugView, confirming transaction_id matches the order name without "#").
- After a fix: wait three complete days and rerun this check. Annotate Nov 5 onward in reports; GA4 won't add the missed purchases back, so use Shopify orders for those days.

**Data notes**: GA4 Oct 26–Nov 8 in America/New_York, 392 rows. Shopify orders read Oct 25–Nov 9 UTC, 445 orders kept in the local days, 4 cancelled orders kept. ID format: order name without "#".
