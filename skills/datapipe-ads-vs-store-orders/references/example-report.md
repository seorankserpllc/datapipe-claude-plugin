# Example report (example data)

Every figure below is made up to show the layout and tone. Never reuse these numbers.

---

**Ads vs store orders, November 2026, USD** (Northwind Coffee)
Both platforms claim about $34 per purchase, but on the store's own orders Google Ads costs $47.97 per order and Meta Ads $102.44. On new customers the gap narrows ($100.71 vs $131.25), because half of Google's orders are returning buyers. Together the platforms claim 910 of the store's 1,240 orders.

| Platform | Spend | Claimed purchases | Store orders | New-customer orders | Cost per store order | Cost per new customer | Claim ratio |
|---|---|---|---|---|---|---|---|
| Google Ads | $14,200 | 412 | 296 | 141 | $47.97 | $100.71 | 1.4× |
| Meta Ads | $16,800 | 498 | 164 | 128 | $102.44 | $131.25 | 3.0× |
| Blended (all spend, every order) | $31,000 | — | 1,240 | 702 | $25.00 | $44.16 | — |

**Store orders by source**: Google Ads 296, Meta Ads 164, other 706 (direct 402, organic search 211, email 93), no visit data 74. 18 cancelled orders dropped.

**Tag check**: GA4 counts 152 purchases from facebook / paid against Shopify's 164, and 281 from google / cpc against 296. Both within 10%, so the tags work.

**What last-visit counting misses**
- Meta's setting counts purchases up to 7 days after a click or 1 day after a view; people who saw an ad and came back through search or by typing the address show under those sources.
- 52% of Google Ads orders came from returning customers, many searching the store's name.

**Proposal**: move $2,000 from Meta Ads to Google Ads for December as a test. On Jan 2, judge it on total store orders and blended cost per order against November's $25.00: if total orders fall by more than Google gains, Meta was bringing buyers that last-visit counting doesn't show, so move it back.

**Changes**
- Proposed: proposed budget, decision and note on the Google Ads and Meta Ads rows of "December paid plan"; store orders and blended cost per order on the Blended row.
- Stays with the account owners: the budget changes in Google Ads and Meta Ads Manager.

**Data notes**: Google Ads Nov 1–30 in the account's time zone, 9 campaigns, all conversion actions are purchases. Meta Ads Nov 1–30, 7d click / 1d view, 12 campaigns. Shopify orders read Oct 31–Dec 1 UTC and kept Nov 1–30 in America/New_York (1,301 rows read, 1,258 inside the month). GA4 Nov 1–30.
