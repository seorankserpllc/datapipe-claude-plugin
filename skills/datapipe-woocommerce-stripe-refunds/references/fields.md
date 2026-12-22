# Fields for this job

Checked on 2026-12-03. Call `list_fields` at the start of each run anyway and follow what it returns.

WooCommerce was read live on the "Sample project" (Sample data). The Sample project has no Stripe, so Stripe field IDs come from `list_fields` (Datapipe lists them without a connection) and how they're read was checked in the production read code. Behavior of the WooCommerce Stripe plugin and of Stripe refunds was checked against Stripe's documentation and the plugin's public support answers.

## Limits that apply to every read

- One `query_data` call covers at most 120 days (`start` to `end` inclusive). Charges and orders older than that need a second call for the 120 days before.
- One Stripe read returns at most 20,000 records; past that it fails and returns nothing. Split the window.
- One Stripe resource per read: refunds, charges and payments are separate calls.

## WooCommerce (`woocommerce`)

### Dataset `refund_events` (live on Sample data)

Refunds are selected by the date they were created **in store time**, including refunds on older orders. Needs WooCommerce 9.0 or later.

| Field ID | Meaning |
|---|---|
| `refund_events.id` | Refund ID (text) |
| `refund_events.parent_id` | Order ID (text) |
| `refund_events.currency` | Currency of the order |
| `refund_events.amount` | Refund amount, positive, in currency units (`30.1` means $30.10) |
| `refund_events.reason` | Reason typed by staff; often empty |
| `refund_events.refunded_by` | WordPress user ID who recorded it; `0` when no user did (often a copy from the Stripe plugin) |
| `refund_events.refunded_payment` | `"true"` when WooCommerce asked the gateway to send the money; `"false"` for refunds recorded by hand and for dashboard refunds copied back by the plugin. Text, not a boolean. |
| `refund_events.date_created` | Created, store time, no offset (`2026-11-16T01:13:06`) |
| `refund_events.date_created_gmt` | Created, UTC (`2026-11-16T07:13:06Z`) |

The difference between the two timestamps is the store's offset on that day (6 hours in the Sample data). Use it per row; it changes with daylight saving time.

```json
{"project": "<project>", "source": "woocommerce", "level": "refund_events",
 "dimensions": ["refund_events.id", "refund_events.parent_id", "refund_events.currency", "refund_events.reason", "refund_events.refunded_by", "refund_events.refunded_payment", "refund_events.date_created", "refund_events.date_created_gmt"],
 "metrics": ["refund_events.amount"],
 "start": "2026-11-19", "end": "2026-12-02"}
```

### Dataset `account` (orders)

| Field ID | Meaning |
|---|---|
| `id` | Order ID, what refunds point to |
| `number` | Order number customers see; differs from the ID when a numbering plugin is used |
| `status` | `completed`, `processing`, `refunded`, `cancelled`, `failed`, `on-hold`… |
| `payment_method` | Gateway ID, such as `stripe`, `stripe_sepa`, `ppcp-gateway`, `cod` |
| `total` | Order total |
| `currency` | Currency |
| `date_created` | Created (store time) |

```json
{"project": "<project>", "source": "woocommerce", "level": "account",
 "dimensions": ["id", "number", "status", "payment_method", "currency", "date_created"],
 "metrics": ["total"],
 "start": "2026-08-05", "end": "2026-12-02"}
```

Sample data quirk: in the Sample project this read returns status and currency but empty `id`, `number`, `payment_method`, `date_created` and `total`, and the refund events' order IDs match no order. On Sample data, say the refunds can't be tied to orders or payment methods; don't treat that as a finding about the store.

### Dataset `order_refunds` (one order)

Pass `orderId` (the order ID) and include `order_refunds.parent_id`. Not filtered by dates. Fields mirror `refund_events` with the `order_refunds.` prefix. Use the rows only when `order_refunds.parent_id` equals the order you asked for: in the Sample project this read returns a fixed example order whatever ID is passed.

## Stripe (`stripe`)

Each read filters by **creation time in UTC days**, `start` 00:00:00 to `end` 23:59:59. Timestamps are Unix seconds. Amounts are integers in cents (smallest currency unit; zero-decimal currencies such as JPY are whole units). Currency codes are lowercase. Nested objects such as `metadata` come back as JSON text.

### Dataset `refund`

| Field ID | Meaning |
|---|---|
| `refund.id` | `re_…` |
| `refund.charge` | The charge refunded (`ch_…`) |
| `refund.payment_intent` | The payment refunded (`pi_…`) |
| `refund.amount` | Amount in cents |
| `refund.currency` | Currency |
| `refund.status` | `pending`, `requires_action`, `succeeded`, `failed`, `canceled` |
| `refund.reason` | `duplicate`, `fraudulent`, `requested_by_customer`, `expired_uncaptured_charge`, or empty |
| `refund.failure_reason` | `lost_or_stolen_card`, `expired_or_canceled_card`, `charge_for_pending_refund_disputed`, `insufficient_funds`, `declined`, `merchant_request`, `unknown` |
| `refund.created` | Created (Unix seconds) |

```json
{"project": "<project>", "source": "stripe", "level": "refund",
 "dimensions": ["refund.id", "refund.charge", "refund.payment_intent", "refund.currency", "refund.status", "refund.reason", "refund.failure_reason", "refund.created"],
 "metrics": ["refund.amount"],
 "start": "2026-11-18", "end": "2026-12-03"}
```

When a refund fails, Stripe returns the money to the account balance; the customer hasn't received it.

### Dataset `charge`

| Field ID | Meaning |
|---|---|
| `charge.id` | `ch_…` (or `py_…`) |
| `charge.payment_intent` | Its payment |
| `charge.amount`, `charge.amount_refunded` | In cents; amount refunded is the total Stripe has refunded on this charge so far |
| `charge.currency` | Currency |
| `charge.created` | Created (Unix seconds) |
| `charge.description` | The plugin usually writes "<store name> - Order <number>" |
| `charge.metadata` | JSON text; the plugin writes `order_id` (and `site_url`) |

```json
{"project": "<project>", "source": "stripe", "level": "charge",
 "dimensions": ["charge.id", "charge.payment_intent", "charge.currency", "charge.created", "charge.description", "charge.metadata"],
 "metrics": ["charge.amount", "charge.amount_refunded"],
 "start": "2026-08-06", "end": "2026-12-03"}
```

Parse `charge.metadata` as JSON and read the order key. The plugin's value is text (`"4127"`). Match it against both the order `id` and `number`, and say which one matched on the first run.

### Dataset `payment_intent`

Only for charges without the order key: `payment_intent.id`, `payment_intent.metadata`, `payment_intent.created`. Stripe copies a payment's metadata to its charge once, when the charge is created; later changes stay on the payment.

## Change actions (from the production code)

- `woocommerce.order.comment`: record is the numeric order ID; fields `note` and `visibility` (`private` for staff only, `customer` emails the customer immediately). Notes can't be edited afterwards. Switched off in the Sample project.
- `google-sheets.row.append`: record `new`; adds a row after the table in the exceptions tab. Formulas are never written.

## Errors you may see

- A source that isn't in the project returns "This source has no usable live connection in this project." Check `list_sources`: not listed means not added (give `https://trydatapipe.com/app/connections?source=stripe`), listed with `needs_reconnect` means reconnect.
- "Use a range of at most 120 inclusive days": split the read.
