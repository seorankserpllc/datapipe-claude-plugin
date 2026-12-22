# Example report (example data)

Every figure below is made up to show the layout and tone. Never reuse these numbers.

---

**Shopping feed vs Shopify, Dec 2, 2026** (Harbor & Pine)
5 products need a look, and together they had 1,455 of the account's 3,120 product clicks from Nov 4 to Dec 1 (47%). The most clicked one, the Ceramic Pour-Over Set, shows as out of stock on Google while the store has 38 units.

| Product | Group | Google | Shopify | Clicks, 28 days | Suggested owner |
|---|---|---|---|---|---|
| Ceramic Pour-Over Set | Out of stock on Google, store has stock | Out of stock | 38 in stock, tracked | 640 | Feed manager |
| Linen Napkins (4) | Price differs | $28.00 | $22.00, no compare-at price | 410 | Store team |
| Oak Serving Board, Large | In stock on Google, sold out in the store | In stock | 0, tracked | 265 | Feed manager |
| Glass Carafe | Not eligible | Not eligible, 2 item issues | 21 in stock, $34.00 | 88 | Feed manager |
| Stoneware Bowl Set | Not in Shopify | In stock, $48.00 | no variant with this ID | 52 | Feed manager |

**Why each side looks wrong**
- Ceramic Pour-Over Set: the variant was restocked on Nov 30 and Google still holds out of stock. The update hasn't reached Merchant Center; if it's still out of stock tomorrow, resubmit the product.
- Linen Napkins (4): the store price changed to $22.00 on Nov 21 without a compare-at price, and Google reports "Mismatched product price" on the price attribute. If $22.00 was a sale, the store should show $28.00 with a compare-at price, or the sale price should go to Google separately. The store team decides which price is right.
- Oak Serving Board, Large: the Main warehouse has 0 available, 0 on hand and 30 incoming. Until the delivery is received, Google should get out of stock.

**Merchant Center issues**: Glass Carafe, "Image too small" (image link) and "Missing value" (GTIN), both disapproving in the US.

**Missing from Google**: Wool Table Runner, Grey (active, 14 units).

**Other currency**: Linen Napkins (4), `shopify_CA_…`, 36.00 CAD, 19 clicks. Not compared with the USD store price.

**Check by hand**: Candle Trio is a preorder on Google; check that the availability date shows on the product page.

**Changes**
- Waiting for approval: Linen Napkins (4), variant 44120558, price $22.00 → $28.00, compare-at price left empty, after the ecommerce manager confirmed $28.00 is the regular price.
- Recommended: a log sheet, so tomorrow's run can tell new gaps from old ones.
- Stays with the feed manager: resubmitting the pour-over set, out of stock for the serving board, the Glass Carafe issues, removing the old bowl set offer and adding the table runner, in Merchant Center or the Google & YouTube app.

**Data notes**: product status and Shopify stock read Dec 2, 08:10 UTC. Clicks Nov 4–Dec 1 in the account's time zone, free listings and ads together. ID format: shopify pattern; 214 offers, 213 matched to a variant. Fulfillment location: Main warehouse.
