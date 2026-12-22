# Example report (example data)

Every figure below is made up to show the layout and tone. Never reuse these numbers.

---

**Refund check, Nov 16–29, 2026, USD** (Larkspur Tea Co.)
21 of 24 store refunds on Stripe-paid orders reached Stripe. One refund the store shows as sent through Stripe never arrived there ($64.00, order 5512), two more were recorded in the store only, and one Stripe refund failed at the customer's bank. Two refunds made in the Stripe dashboard on Nov 21 never reached WooCommerce.

| List | Refunds | Amount |
|---|---|---|
| Store says sent through Stripe, none in Stripe | 1 | $64.00 |
| Recorded in WooCommerce only | 2 | $158.50 |
| Stripe refund failed | 1 | $72.00 |
| Refunded in Stripe only | 2 | $134.00 |
| Paired, succeeded | 20 | $1,642.50 |

**Store says sent through Stripe, none in Stripe**
| Order | Amount | Refunded (store time) | By user | Reason | Gateway flag | Stripe |
|---|---|---|---|---|---|---|
| 5512 | $64.00 | Nov 26, 14:08 | 2 | Wrong item | true | no refund; charge shows $0.00 refunded |

**Recorded in WooCommerce only**
| Order | Amount | Refunded (store time) | By user | Reason | Gateway flag | Seen before |
|---|---|---|---|---|---|---|
| 5490 | $120.00 | Nov 18, 11:42 | 5 | (none) | false | yes, first seen Nov 23 |
| 5533 | $38.50 | Nov 28, 16:20 | 5 | Damaged | false | no |

**Stripe refund failed**: order 5501, $72.00, refunded Nov 20, `re_3QxL…7Hk`, failure reason `lost_or_stolen_card`: the card was reported lost or stolen, so the money went back to the Stripe balance.

**Refunded in Stripe only**: order 5478 ($45.00) and order 5481 ($89.00), both refunded in the Stripe dashboard on Nov 21 and both succeeded. The other three dashboard refunds this fortnight reached the store, so look at Nov 21.

**Outside the store**: one $30.00 refund on a charge with no order number (a payment link sale), left out of the counts.

**Who does what**
- Store manager: ask user 2 about order 5512 first; the store told the customer the money was sent. Ask user 5 how orders 5490 and 5533 were paid back.
- Support: contact the customer on order 5501 to agree another way to return $72.00.
- Bookkeeper: record the refunds for orders 5478 and 5481 in WooCommerce without sending a second payment. Whoever manages the store checks the Stripe plugin's webhook history for Nov 21.

**Changes**
- Proposed: 5 rows in "Refund exceptions" (orders 5512, 5533, 5501, 5478 and 5481); 5490 is already there.
- Recommended: a private order note with the Stripe refund ID on 5478 and 5481 once the bookkeeper records them. Order notes are proposed in chat runs only.
- Stays with the store team: every refund, contacting customers, and the webhook check.

**Data notes**: WooCommerce refunds Nov 16–29 in store time (UTC−5 on every row), 31 refunds, 24 on orders paid with `stripe`, 7 on `ppcp-gateway` left out. Orders read Aug 2–Nov 29 (1,386 rows). Stripe refunds created Nov 15–30 UTC (24 rows); charges created Aug 3–Nov 30 UTC (1,212 rows). Order key `order_id` matched the order ID on every charge; none matched by description.
