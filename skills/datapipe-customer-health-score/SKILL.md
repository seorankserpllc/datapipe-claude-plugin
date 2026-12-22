---
name: datapipe-customer-health-score
description: Weekly customer health score for paying accounts from Stripe billing, PostHog usage and Zendesk tickets through Datapipe; keeps a score history and flags churn-risk band drops in HubSpot and Asana.
---

# Customer health score

Most accounts that cancel looked fine in the one tool somebody checked: the invoice was paid, the queue was quiet, and the usage drop sat in an analytics tool the account owner never opens. This job puts billing, usage and support for each paying account in one row every week, scores it with the same fixed rules each time, and compares with last week's score so a drop shows the week it happens. The score is three rules anyone can read, not a prediction: it says which accounts to look at first.

Before the first tool call, read `references/datapipe-tools.md`. It covers choosing the project, reading safely and proposing changes. Field IDs and quirks are in `references/fields.md`.

## Settings

| Setting | Default | Why it matters |
|---|---|---|
| Project | the only project, or ask | Keeps one client's data apart from another's. |
| Stripe, PostHog, Zendesk, HubSpot connections | the only one of each, or ask | |
| Usage insight | ask; list saved insights on the first run | A saved PostHog trend counting one key event per week, broken down by the property that holds the company domain. |
| Rules | billing 30, usage 40, support 30; Healthy 80+, Watch 50–79, At risk under 50; thresholds in step 4; version `v1` | Scores are only comparable week to week if the rules don't move. Changing any number starts a new version. |
| Domain exceptions | none | Billing domain → usage or support domain pairs the owner confirmed, such as `yarrowby.example → yarrowbyfit.example`. Never inferred. |
| History sheet | ask; a Google Sheets tab | One row per account per week. Without it a run can't tell what changed since last week. |
| HubSpot properties | ask; Health status (Healthy, Watch, At risk) and Health reason | Properties the owner created and allowed on the Changes page. |
| Asana project, assignees | none | Where a task goes for each account newly At risk, and who gets it per HubSpot owner. |
| Changes on a scheduled run | history rows; status and reason on companies whose band changed; a task per account newly At risk | Unchanged companies aren't rewritten every week. |

**First run with someone in the chat:** confirm the project and connections, list the PostHog saved insights and ask which one, ask for the history sheet and HubSpot properties, show the rules and ask whether to keep them, and use defaults for the rest. End with the settings line.

**Scheduled run:** never ask questions. If the project or usage insight is missing, stop and reply with one line naming the missing settings and the settings-line format. Without a history sheet, score and report but claim no band moves and propose no HubSpot or Asana changes, since every account would look new each week; without HubSpot properties, skip the company updates.

## Steps

### 1. Check sources

Call `list_sources`. Stripe, PostHog and Zendesk are needed for a score; HubSpot for the company update; Google Sheets and Asana are optional. If Stripe, PostHog or Zendesk is missing or fails, don't score anyone: a score with one signal left out isn't comparable to last week's. Report what the available ones of these three show per account, name the missing data source with its add link, and stop the changes. Never stand in another data source for a missing one (store or ad customers aren't paying accounts). If HubSpot is missing, score and report, and skip the company updates.

### 2. Build the account list

Read Stripe invoices created in the last 120 UTC days. Leave out drafts, voids and invoices with nothing due. Each paying customer's domain is the part after `@` in the latest invoice's customer email, trimmed and lowercased, with the domain exceptions applied. Stripe customers that share a domain are one account. A free mailbox (gmail.com, googlemail.com, outlook.com, hotmail.com, yahoo.com, icloud.com, proton.me) goes to **Not scored**: there's no company domain to match on. Amounts are in the smallest currency unit; divide by 100 for USD and EUR, and never add currencies together.

### 3. Read usage and support

- PostHog `trend_buckets` for the usage insight. Check `last_refresh`: if it's more than 8 days old, the saved result is stale; stop scoring and say the insight needs refreshing in PostHog, because Datapipe returns the saved result without rerunning it. Parse the breakdown value (JSON text), lowercase it and strip `www.`. Drop the current, unfinished week. Use the last 8 complete weeks.
- If the insight returns exactly 25 breakdown values, PostHog probably loaded only its first 25; say so and suggest one insight per plan or segment. An account with no usage row is Not scored, never zero usage.
- Zendesk `users` and `tickets_expanded`. Join each ticket's requester to the user, take the user's email domain, and count only end users' tickets.

### 4. Score each account

Each signal earns full points when fine, half when it needs watching, none when it's a risk.

- **Billing (30):** risk when any invoice is uncollectible, or an open invoice has 2 or more payment attempts. Watch for any other open invoice with an amount remaining, except an invoice sent to pay by email that isn't past its due date yet, which is fine.
- **Usage (40):** compare the last 4 complete weeks with the 4 before. Risk when down 50% or more, when the last 2 weeks are both zero, or when both periods are zero. Watch when down 25% to 50%. An account with no usage before and some now is fine (it's starting up).
- **Support (30):** risk with 5 or more tickets created in the last 30 days, or any open urgent ticket. Watch with 3 or 4 tickets, or any ticket open (new, open, pending, on hold) for more than 7 days.

Add the points: Healthy at 80 or more, Watch 50–79, At risk under 50. Write the evidence behind every score: open invoices and attempts, the usage change with both totals, the ticket counts.

### 5. Compare with last week

Read the history sheet. For each account, take its most recent row under the same rules version, from 6 to 8 days ago.

- **Dropped a band:** Healthy → Watch, Healthy → At risk, or Watch → At risk.
- **Newly At risk:** At risk now and not At risk last week, including accounts new to the list.
- **Falling:** same band, but 15 or more points lower.
- **Recovered:** up a band.

If the weights changed but the thresholds didn't, rescore last week from its stored signal levels and say so. If the thresholds changed, don't compare bands this week; say the rules changed and start the new version. With no history row, call the account new and claim no movement.

Never read the score as a forecast. A failed payment next to steady usage is a billing task, not a customer leaving; heavy ticket volume next to rising usage is often a rollout. Two similar domains are never treated as one company.

### 6. Match HubSpot companies

Normalize the company domain (strip `https://`, `www.` and any path, lowercase) and match it to the account domain exactly. Accounts with no company are listed; creating companies stays with the team.

### 7. Changes

Follow the change steps in `references/datapipe-tools.md` and check `list_change_actions` for the exact HubSpot property, Asana and Google Sheets fields.

- History: append one row per scored and Not scored account (week ending, domain, account, score, band, billing, usage and support levels, rules version).
- `hubspot.company.fields`: Health status on each matched company whose band changed or that has no history row; Health reason (score, date, evidence) on Watch and At risk companies.
- `asana.task.create`: one task for each account newly At risk, due in three working days, with the evidence in the notes and the assignee mapped from the HubSpot owner when set.

In chat runs, show the list and wait for approval. Failed payments, subscriptions, refunds and credits stay with finance in Stripe; calls, offers and ticket replies stay with the account team.

## Output

```
**Customer health, week ending <date>** (<project>)
<One or two sentences: accounts scored, how many dropped a band or are newly at risk, and the one to call first.>

| Band | Accounts | Last invoice total (per currency) |

**Needs attention this week**
| Account | Score (last week) | Band move | Billing | Usage | Support |

**Not scored** (reason per account), **No HubSpot company** (only lists with rows)
**Changes**: proposed, waiting for approval, done, or recommended.
**Data notes**: invoice dates, PostHog insight and refresh time, weeks used, ticket window, rules version, anything that failed.
```

If no account dropped a band, none is newly At risk or falling, and nothing failed, reply with one line: accounts scored, the count in each band, and no changes since last week.

On a first run, finish with the settings line:

```
Run the Datapipe customer health score. Settings: project <name>; Stripe <account>; PostHog insight <ID and name>; Zendesk <account>; HubSpot <account>; rules v1 (billing 30, usage 40, support 30; bands 80/50); domain exceptions <pairs or none>; history sheet <tab or none>; HubSpot properties <status>, <reason>; Asana <project or none>.
```

Suggest running it every Monday morning: usage and payments shift week to week, and early warning is the point.

## Example

`references/example-report.md` shows a report on example data. Use it for tone and layout, never for numbers.
