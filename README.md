# Datapipe

Report on Google Analytics, Google Search Console, Google Ads, Meta Ads, Shopify, HubSpot and the other data sources in your Datapipe projects, and make the changes you allow in them.

**With your permission, this plugin's connector can also send messages, publish, delete, cancel, spend from connected accounts and change people's access.** The next section lists what each means.

## What the connector's tools can do

**Read.** Once you sign in, Claude can read data from the data sources in your Datapipe projects, combine them and check its figures.

**Change connected tools** (`propose_change`, `prepare_change_plan`, `undo_change`). Every change is off until the workspace owner, an admin or a project manager turns it on in Datapipe, one kind at a time. Any kind can be set to wait for a person's approval, and every change is recorded. When turned on, Claude can:

- **Send:** emails, email campaigns, text messages, Slack and other chat messages, push notifications, review invitations, and replies to support tickets, reviews and comments. These reach real people.
- **Publish:** blog posts, pages, social posts, website changes and Google Tag Manager versions. It can also merge GitHub pull requests and start deploys.
- **Delete, trash or archive:** contacts, records, tasks, tickets, posts and pages. Some deletions can't be undone.
- **Cancel:** customer subscriptions and memberships, bookings, shipments and running jobs.
- **Create and update:** posts, CRM deals and contacts, tasks, products, prices, discounts and spreadsheet rows.
- **Change access in a connected tool:** give or take away a customer's paid features, membership or course, and subscribe or unsubscribe contacts.
- **Affect money:** change ad budgets and bids, create invoices, place print orders, approve affiliate commissions, and start jobs that use paid credits. It has no tool to refund a customer, charge a card, or transfer or pay out money.

**Change access to Datapipe itself:**

- **Remove access** (`reduce_team_access`): remove teammates from projects or the team, or lower their role. This applies right away, signs their AI tools out, and removing someone from the team also turns off public report links they made unless you keep them.
- **Ask for more access** (`request_team_access`): file a request to invite people or raise a role. Nothing changes until the owner or an admin confirms it in Datapipe.
- **Turn changes off** (`turn_off_changes`) right away, or **ask to turn more on** (`request_changes_on`), which waits for a manager.

**Set up:** `add_data_source` and `set_up_custom_api` return a link where you sign in or paste a key yourself. If you can't add data sources, `add_data_source` sends a request to your project's managers. `report_studio_design` saves a report as a draft for you to review.

## What's included

- The Datapipe connector (https://trydatapipe.com/mcp). Sign in to Datapipe when Claude asks.
- A general Datapipe skill for questions about your connected data.
- 19 skills for recurring jobs, such as finding content decay, checking ad spend against store orders and diagnosing a traffic drop.

## Getting started

1. Create a Datapipe account at https://trydatapipe.com and add your data sources.
2. Install this plugin and sign in to Datapipe.
3. Ask a question, or ask Claude to run one of the skills.

## Example prompts

- "Which data sources are in my Datapipe project, and do any need reconnecting?"
- "Compare last month's Google Ads spend and conversions with the month before, by campaign."
- "Find the pages that lost the most Google search clicks in the last 28 days and tell me why."
- "Check last week's Meta Ads purchases against my Shopify orders."

## If something doesn't work

- **Claude asks you to sign in again:** reconnect Datapipe in Claude's connector settings.
- **A data source is missing or needs reconnecting:** ask Claude for the link, or open Data sources in Datapipe.
- **A change is turned off:** the owner, an admin or a project manager can turn it on from the Changes page in Datapipe.

Guide: https://trydatapipe.com/docs?guide=ai-and-mcp
Support: https://trydatapipe.com/contact

## Data it sends

The skills are instructions for Claude and run no code on your computer. When Claude uses the connector, it sends the request (such as the project, data source, dates and fields, or the change) to Datapipe at trydatapipe.com, which reads or updates the connected tool and returns the result. You sign in to Datapipe in your browser, and the plugin holds no keys or passwords.

Privacy policy: https://trydatapipe.com/legal/privacy
