# Fields for this job

Checked on 2026-12-03. The dataset and field IDs below come from `list_fields` on Datapipe. None of Instantly, lemlist, Smartlead and HubSpot is in the Sample project, so no rows could be read there: the read behavior (time zone, labels, limits) and the change actions were checked in Datapipe's production code and are marked "from code". Call `list_fields` at the start of each run anyway and follow what it returns; if an ID below has changed, use the new one and mention it in the data notes.

## Instantly (`instantly`), dataset `replied_leads`

One row per lead whose **latest** reply falls in the selected UTC days, newest first. A lead who replied twice appears once, with the later reply.

| Field ID | Meaning |
|---|---|
| `replied_leads.lead_id` | Lead ID (a UUID); the record for `instantly.lead.interest` |
| `replied_leads.campaign_id` | Campaign ID |
| `replied_leads.campaign_name` | Campaign name; the key for the campaign owners setting |
| `replied_leads.lead_email` | Lead email, already lowercased by Datapipe (from code) |
| `replied_leads.company_name` | Company |
| `replied_leads.company_domain` | Company domain |
| `replied_leads.job_title` | Job title |
| `replied_leads.interest_status` | Interest status as a label (from code): `Interested`, `Meeting booked`, `Meeting completed`, `Won`, `Not interested`, `Out of office`, `Wrong person`, `Lost`, `No show`; `Lead` when nobody labeled the reply; `Custom status N` for a workspace's own statuses |
| `replied_leads.last_reply_at` | Time of the latest reply, ISO UTC |
| `replied_leads.last_interest_change_at` | When the interest status last changed |
| `replied_leads.workspace_name` | Workspace, to confirm the right one |

Names, phone numbers and custom variables are left out, so a new contact starts with email, company and job title. Datapipe reads up to 20,000 replied leads per workspace; a bigger workspace returns an error saying so rather than a partial list (from code).

```json
{"project": "<project>", "source": "instantly", "level": "replied_leads",
 "dimensions": ["replied_leads.lead_id", "replied_leads.campaign_name", "replied_leads.lead_email",
                "replied_leads.company_name", "replied_leads.company_domain", "replied_leads.job_title",
                "replied_leads.interest_status", "replied_leads.last_reply_at"],
 "metrics": [],
 "start": "2026-11-20", "end": "2026-12-03"}
```

## lemlist (`lemlist`), dataset `replied_leads`

One row per lead **and campaign** with an email or LinkedIn reply created in the selected UTC days (from code: Datapipe reads lemlist's `emailsReplied` and `linkedinReplied` activities in the window), newest reply first. A lead in two campaigns gives two rows; combine them by email.

| Field ID | Meaning |
|---|---|
| `replied_leads.campaign_id` | Campaign ID, starts with `cam_` |
| `replied_leads.campaign_name` | Campaign name |
| `replied_leads.lead_id` | Lead ID, starts with `lea_`; the record for `lemlist.lead.interest` is `<campaign ID>-<lead ID>` |
| `replied_leads.lead_email` | Lead email, lowercased (from code); empty for a LinkedIn reply from a lead with no email |
| `replied_leads.company_name` | Company |
| `replied_leads.channel` | `Email`, `LinkedIn` or `Email and LinkedIn` |
| `replied_leads.last_reply_at` | Latest reply in the window, ISO UTC |
| `replied_leads.lead_state` | The lead's current state in the campaign, as a label (from code): `Interested`, `Not interested`, `Meeting booked`, `Opportunity created`, `Replied`, `Replied by email`, `Replied on LinkedIn`, `Bounced`, `Unsubscribed`, `Paused` and others such as `Contacted` or `Email opened` |
| `replied_leads.team_name` | Team, to confirm the right one |

No job title or names. Up to 365 days per read.

```json
{"project": "<project>", "source": "lemlist", "level": "replied_leads",
 "dimensions": ["replied_leads.campaign_id", "replied_leads.campaign_name", "replied_leads.lead_id",
                "replied_leads.lead_email", "replied_leads.company_name", "replied_leads.channel",
                "replied_leads.lead_state", "replied_leads.last_reply_at"],
 "metrics": [],
 "start": "2026-11-20", "end": "2026-12-03"}
```

## Smartlead (`smartlead`), dataset `replied_leads`

One row per lead **and campaign** for leads who have replied and have campaign activity after the window's first day (from code: Datapipe asks Smartlead for `emailStatus=is_replied` with `event_time_gt` = the start day). There is no reply date, so this can include a lead who replied before the window and was emailed again inside it; the HubSpot match is the same either way. Draft and child campaigns are left out.

| Field ID | Meaning |
|---|---|
| `replied_leads.campaign_id` | Campaign ID, a number |
| `replied_leads.campaign_name` | Campaign name |
| `replied_leads.lead_id` | Lead ID, a number; the record for `smartlead.lead.category` is `<campaign ID>-<lead ID>` |
| `replied_leads.lead_email` | Lead email, lowercased (from code) |
| `replied_leads.company_name` | Company |
| `replied_leads.category` | Lead category as the account names it, such as `Interested` or `Meeting Request`; empty when uncategorized |
| `replied_leads.category_sentiment` | `Positive`, `Negative` or `Neutral`, from the category's settings |
| `replied_leads.lead_status` | Sequence status: `Started`, `In progress`, `Completed`, `Paused`, `Stopped`, `Blocked` |
| `replied_leads.added_at` | When the lead was added to the campaign (not a reply date) |
| `replied_leads.client_name` | Smartlead client, for agency accounts |

Smartlead's API docs list default categories Interested, Meeting Request, Not Interested, Do Not Contact and Information Request, and accounts add their own (Out Of Office is common), so confirm the interested ones on the first run. Datapipe reads up to 5,000 replied leads per campaign and 300 campaigns, and returns an error rather than a partial list above that (from code).

```json
{"project": "<project>", "source": "smartlead", "level": "replied_leads",
 "dimensions": ["replied_leads.campaign_id", "replied_leads.campaign_name", "replied_leads.lead_id",
                "replied_leads.lead_email", "replied_leads.company_name", "replied_leads.category",
                "replied_leads.category_sentiment"],
 "metrics": [],
 "start": "2026-11-20", "end": "2026-12-03"}
```

## HubSpot (`hubspot`), dataset `contacts`

Current contacts, not filtered by the dates (pass the window anyway; `start` and `end` are required). Values come back as HubSpot stores them, not as display labels (from code): lifecycle stage `lead`, `salesqualifiedlead`, `opportunity`, `customer`; Lead status `NEW`, `OPEN`, `IN_PROGRESS`, `OPEN_DEAL`, `UNQUALIFIED` and so on, or the account's own values. Empty values come back as empty text.

| Field ID | Meaning |
|---|---|
| `contacts.email` | Primary email |
| `contacts.lifecyclestage` | Lifecycle stage |
| `contacts.hs_lead_status` | Lead status |
| `contacts.hubspot_owner_id` | Contact owner ID (numeric) |
| `contacts.createdate` | Created |
| `contacts.company`, `contacts.jobtitle` | Company and job title, for "Possible matches" |
| `contacts.hs_object_id` | Record ID: the record for `hubspot.contact.fields` |
| `contacts.hs_additional_emails` | Additional emails, separated by semicolons |

The first six are in Datapipe's field list for every account. `hs_object_id` and `hs_additional_emails` are HubSpot's own properties: on a connected account `list_fields` adds the account's properties, including custom ones such as the reply property, and Datapipe requests whatever property names you select (from code). If `list_fields` doesn't show the record ID, you can still create contacts, but list "Contact nobody owns" as recommendations, because an update needs the record ID.

Pick fields from one object only (contacts); mixing contacts and deals in one read fails with "Choose one HubSpot object per report."

```json
{"project": "<project>", "source": "hubspot", "level": "contacts",
 "dimensions": ["contacts.hs_object_id", "contacts.email", "contacts.hs_additional_emails",
                "contacts.lifecyclestage", "contacts.hs_lead_status", "contacts.hubspot_owner_id", "contacts.createdate"],
 "metrics": [],
 "start": "2026-11-20", "end": "2026-12-03"}
```

Datapipe reads up to 20,000 contacts. A larger account returns an error saying there are more records than it reads, not a partial list (from code). Report it and stop the matching.

## Change actions (from code; confirm with `list_change_actions`)

| Action | Record | What it sets |
|---|---|---|
| `hubspot.contact.create` | `new` | The contact properties the owner allowed for this action, such as `email`, `company`, `jobtitle`, `hs_lead_status`, `hubspot_owner_id` and the reply property. HubSpot refuses a second contact with the same email. |
| `hubspot.contact.fields` | Record ID | The allowed properties on an existing contact. An owner ID must be an active HubSpot owner in the account; Datapipe checks it before sending. |
| `instantly.lead.interest` | Lead ID (UUID) | `interest_status`: `interested`, `meeting_booked`, `meeting_completed`, `won`, `not_interested`, `out_of_office`, `wrong_person`, `lost`, `no_show`, or `lead` to clear it. The lead isn't emailed. |
| `lemlist.lead.interest` | `<campaign ID>-<lead ID>`, such as `cam_aB12cD34-lea_Xy98Zw76` | `interest`: `interested` or `not_interested`, in that one campaign. The lead isn't contacted. |
| `smartlead.lead.category` | `<campaign ID>-<lead ID>`, such as `1874402-2990001439` | `category`: a category name exactly as Smartlead shows it. Positive reply counts follow; the lead isn't emailed or paused. |

Both HubSpot actions use fields the owner picks on the Changes page, so `list_change_actions` is the only reliable list of what a run may set. If a property you need isn't allowed (for example the reply property), leave it out of the change and say the owner can allow it.

## Provider notes

- HubSpot treats the email address as the main way to avoid duplicate contacts and blocks a second contact with the same email (HubSpot developer docs, contacts guide).
- Each tool's label is set by whoever labels the reply in its inbox, or by the tool's AI labeling if the account uses it; Datapipe returns the stored label only, never the reply text.
- lemlist's interest write has two values only (interested, not interested), so "Meeting booked" can't be set through it; it isn't needed here.

## Errors you may see

- "This source has no usable live connection in this project": the source isn't added or needs reconnecting. Check `list_sources` to tell "not added" (not listed: give `https://trydatapipe.com/app/connections?source=<instantly|lemlist|smartlead|hubspot>`) from "needs reconnecting" (listed with `needs_reconnect`).
- "This Instantly API key is missing a permission Datapipe needs": the key needs read access to campaigns, accounts, leads and the workspace; the owner reconnects with a new key.
- "Smartlead refused this API key. API access needs a Smartlead Pro plan or higher": the Smartlead plan doesn't include API access.
- "A Smartlead campaign has more than 5000 leads who replied in this period": shorten the window for that read.
