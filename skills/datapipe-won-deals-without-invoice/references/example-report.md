# Example report (example data)

Every figure below is made up to show the layout and tone. Never reuse these numbers.

---

**Won deals vs invoices, deals won Oct 31–Nov 29, 2026** (Brightfield Analytics)
11 deals were won. Three of them, worth $10,800, have no invoice the customer can pay: a draft nobody sent, a voided invoice with no replacement and no invoice at all. Juniper Rail's open invoice is $1,200 below the deal value.

| Group | Deals | Deal value |
|---|---|---|
| Paid | 4 | $21,600 |
| Open, same amount | 2 | $9,600 |
| Amount differs | 1 | $12,000 |
| Draft only | 1 | $3,600 |
| Voided, no replacement | 1 | $4,800 |
| No invoice found | 1 | $2,400 |
| Inside the billing window | 1 | $6,000 |
| **Total** | **11** | **$60,000** |

**Needs an invoice**
| Deal | Owner ID | Won at | Value | What's missing | Days since won |
|---|---|---|---|---|---|
| 4405 Marsh & Co · Team plan | 31 | Nov 10 | $3,600 | draft created Nov 12, never sent | 20 |
| 4398 Oakline Media · Annual plan | 12 | Nov 3 | $4,800 | BF-2187 voided Nov 5, no other invoice | 27 |
| 4417 Cobalt Dental · Starter plan | 31 | Nov 19 | $2,400 | nothing matches deal ID 4417 or nina@cobaltdental.example | 11 |

**Amount or currency differs**: deal 4412, Juniper Rail · Annual plan, $12,000. Invoice BF-2210 is open for $10,800 before tax, $1,200 below the deal value, due Dec 19. Neither record explains the difference.

**Matched by email only**: deal 4401, Tern Logistics, and paid invoice BF-2193, through billing@ternlogistics.example, the second address on the deal's person. The paid total equals the deal value.

**Inside the billing window**: deal 4426, Ferris Labs, $6,000, won Nov 27. No task yet.

**Task done, still not invoiced**: deal 4398, Oakline Media. The "Billing:" task due Nov 20 is marked done, but the only invoice is still the voided one. Raise it with owner 12 directly; no second task was added.

**Changes**
- Proposed: tasks due Dec 2 on deals 4405 ("Billing: send the draft invoice for Marsh & Co · Team plan") and 4417 ("Billing: no invoice yet for Cobalt Dental · Starter plan"), each assigned to the connected Pipedrive user with owner 31 named in the note; a note on deal 4412 with both amounts and the Dec 19 due date.
- Recommended: once finance confirms it, set `pipedrive_deal_id` = `4401` on invoice BF-2193 so the next run matches it directly. This is proposed in a chat run.
- Stays with finance and the deal owners: sending the Marsh & Co draft, issuing invoices for Oakline Media and Cobalt Dental, and deciding whether BF-2210 or the deal value is wrong.

**Data notes**: deals won Oct 31–Nov 29 UTC (11 of 214 won deals in the inventory; no archived deals in the lookback). Invoices created Oct 1–Nov 30 UTC (37 rows). Deal ID key `pipedrive_deal_id` matched 8 deals; 1 matched by email; 2 had no invoice. Amounts compared before tax with 0.5% tolerance. Every won deal has a person with an email address.
