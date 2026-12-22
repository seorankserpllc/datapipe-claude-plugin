# Fields for this job

Call `list_fields` at the start of each run and use the IDs it returns. If one differs from this file, say so in the data notes.

## Google Ads (`google-ads`), dataset `campaigns`

One row per campaign for the whole period. Days are in the account's time zone, which Datapipe doesn't return; say "the account's time zone".

| Field ID | Meaning |
|---|---|
| `campaigns.campaign` | Campaign |
| `campaigns.channel` | Campaign type, as a code such as `SEARCH`, `PERFORMANCE_MAX`, `SHOPPING`, `DISPLAY`, `VIDEO`. Write it in words in the report. |
| `campaigns.campaign_status` | Status |
| `campaigns.currency` | Account currency |
| `campaigns.cost` | Cost, in currency units |
| `campaigns.conversions` | Conversions counted by the account's conversion actions |
| `campaigns.conversion_value` | Conversion value |
| `campaigns.view_through_conversions` | View-through conversions, if you need to explain a Display or Video claim |

```json
{"project": "<project>", "source": "google-ads", "level": "campaigns",
 "dimensions": ["campaigns.campaign", "campaigns.channel", "campaigns.currency"],
 "metrics": ["campaigns.cost", "campaigns.conversions", "campaigns.conversion_value"],
 "start": "2026-11-01", "end": "2026-11-30"}
```

## Meta Ads (`meta-ads` or `facebook-ads`), dataset `campaign`

| Field ID | Meaning |
|---|---|
| `date` | Day, in the ad account's time zone |
| `campaign_name` | Campaign |
| `account_currency` | Currency |
| `spend` | Spend |
| `website_purchases` | Purchases Meta attributes to the campaign |
| `website_purchase_value` | Their value |
| `attribution_setting` | The window used, such as `7d_click,1d_view` |

```json
{"project": "<project>", "source": "meta-ads", "level": "campaign",
 "dimensions": ["date", "campaign_name", "account_currency", "attribution_setting"],
 "metrics": ["spend", "website_purchases", "website_purchase_value"],
 "start": "2026-11-01", "end": "2026-11-30"}
```

If `attribution_setting` returns something that isn't a window (a campaign name, say), write "not in the data I can see" for it.

## Shopify (`shopify`), dataset `orders_graphql`

Times are UTC, and the date range selects UTC days. Read one extra day on each side (Oct 31 to Dec 1 for November), convert `createdAt` to the store time zone, then keep orders inside the local month.

| Field ID | Meaning |
|---|---|
| `orders_graphql.name` | Order number, such as `#4815` |
| `orders_graphql.createdAt` | Created at (UTC) |
| `orders_graphql.cancelledAt` | Cancelled at; empty if not cancelled |
| `orders_graphql.totalPriceSet.shopMoney.amount` | Order total in the shop currency |
| `orders_graphql.customerJourneySummary.lastVisit.source` | Source of the visit before the order |
| `orders_graphql.customerJourneySummary.lastVisit.utmParameters.source` | UTM source of that visit |
| `orders_graphql.customerJourneySummary.lastVisit.utmParameters.medium` | UTM medium of that visit |
| `orders_graphql.customerJourneySummary.customerOrderIndex` | 1 for a customer's first order |
| `orders_graphql.orders`, `orders_graphql.newCustomerOrders` | Aggregates, when order rows are too large to read |

Responses are large: read only these columns. Normalize UTM values to lowercase and trim them before grouping.

## GA4 (`ga4`), dataset `property`

| Field ID | Meaning |
|---|---|
| `sessionSourceMedium` | Session source / medium, such as `facebook / paid` |
| `sessions` | Sessions |
| `ecommercePurchases` | Purchases |
| `purchaseRevenue` | Revenue |

If `sessionSourceMedium` returns only a medium (no " / "), the tag check can't separate platforms: say so and skip it.

## Google Sheets (`google-sheets`), optional

Use `list_fields` for the tab's columns and `list_change_actions` for the update and append actions. Never write formulas.
