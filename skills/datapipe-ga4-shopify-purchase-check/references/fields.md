# Fields for this job

Call `list_fields` at the start of each run and use the IDs it returns. If one differs from this file, say so in the data notes.

## GA4 (`ga4`), dataset `property`

Days follow the property time zone, which Datapipe doesn't return; it's a setting.

| Field ID | Meaning |
|---|---|
| `date` | Day (`YYYYMMDD` or `YYYY-MM-DD`; handle both) |
| `transactionId` | The ID the purchase event sent; `(not set)` when empty |
| `ecommercePurchases` | Purchases with that ID that day; above 1 means duplicates |

```json
{"project": "<project>", "source": "ga4", "level": "property",
 "dimensions": ["date", "transactionId"], "metrics": ["ecommercePurchases"],
 "start": "2026-11-17", "end": "2026-11-30"}
```

## Shopify (`shopify`), dataset `orders_graphql`

Times are UTC and the range selects UTC days. Read one extra day on each side, convert `createdAt` to the GA4 time zone, then keep the local days.

| Field ID | Meaning |
|---|---|
| `orders_graphql.name` | Order name, such as `#4815` |
| `orders_graphql.legacyResourceId` | Numeric order ID, such as `5512345678901` |
| `orders_graphql.createdAt` | Created at (UTC) |
| `orders_graphql.cancelledAt` | Cancelled at; empty if not cancelled |
| `orders_graphql.displayFinancialStatus` | Paid, pending, refunded… |

Read only these columns; the order read is large.

## Tag Manager (`google-tag-manager`), optional

Read-only configuration of one container. Report dates don't filter it, but `start` and `end` are still required: pass the check week.

| Dataset | Field IDs |
|---|---|
| `container` | `container.live_version_id`, `container.live_version_name`, `container.tags`, `container.paused_tags`, `container.unpublished_changes`, `container.tag_manager_url` |
| `tags` | `tags.name`, `tags.type`, `tags.paused`, `tags.firing_triggers`, `tags.blocking_triggers`, `tags.consent_status`, `tags.consent_types`, `tags.schedule_start`, `tags.schedule_end`, `tags.live_version_name` |
| `workspace_changes` | `workspace_changes.workspace_name`, `workspace_changes.change`, `workspace_changes.entity_type`, `workspace_changes.entity_name`, `workspace_changes.conflict` |

A container with nothing published returns no tag rows. Tag Manager doesn't return publish dates or trigger conditions.

## Google Sheets (`google-sheets`), optional

Use `list_fields` for the log tab's columns and `list_change_actions` for the append action. Never write formulas.
