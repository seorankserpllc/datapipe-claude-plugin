---
name: datapipe-cold-email-replies-to-hubspot
description: Match Instantly, lemlist or Smartlead replies to HubSpot contacts by email through Datapipe, then create or assign interested leads. Use daily when cold email replies never reach HubSpot.
---

# Cold email replies into HubSpot

An interested reply is worth most on the day it arrives, and that's the day it sits in the sending tool's inbox. Instantly, lemlist and Smartlead know who replied and how the reply was labeled, but nothing about the CRM. HubSpot knows contacts, owners and Lead status, but a contact that was never created is simply missing, so no HubSpot report can list it. Matching the two on email shows the three ways a reply gets lost: no contact, a contact nobody owns, and a reply nobody labeled. The useful output is a short list of contacts to create or assign, with the owner your team chose for each campaign.

Before the first tool call, read `references/datapipe-tools.md`. It covers choosing the project, reading safely and proposing changes, and every step below depends on it. Field IDs, each tool's labels, example calls and read quirks are in `references/fields.md`.

## Settings

Look for them in the request (a scheduled task usually carries them), then in this conversation.

| Setting | Default | Why it matters |
|---|---|---|
| Project | the only project, or ask | Keeps one client's data apart from another's. |
| Sending tools | every Instantly, lemlist and Smartlead connection in the project | Teams often run more than one; each is read with its own dataset and labels. |
| HubSpot account | the only connection, or ask | An agency project can hold several. |
| Campaign owners | ask; never guess | Which HubSpot owner gets each campaign's replies, as numeric HubSpot owner IDs (`SaaS founders, US → 76210455`), plus one for any other campaign or `none`. Prefix the tool (`lemlist: Agency owners, UK → …`) when two tools share a campaign name. Who follows up is the team's decision. |
| Interested Smartlead categories | `Interested`, `Meeting Request`, and any category whose sentiment is Positive | Smartlead categories are the account's own; the team can add theirs, such as `Information Request`. |
| Lead status for new leads | `OPEN` | Set on new and unowned contacts so they show in a rep's list. Use the value as HubSpot stores it. |
| Reply property | none | A text contact property the team created, such as `outbound_reply`, that gets one line: status, tool and campaign, reply date. |
| Window | the last 14 UTC days, ending today | A reply missed on Monday is still caught on Tuesday; contacts already created show as followed up, so nothing is created twice. |
| Changes on a scheduled run | contact creates and missing owner or Lead status | Status changes in the sending tools are proposed in chat runs, or when the settings allow them. |

**First run with someone in the chat:** confirm the project, sending tools and HubSpot account; list the campaigns that have interested replies (per tool) and ask for each one's owner in one message; for Smartlead, show the categories found with their sentiment and confirm which mean interested. If owners are given by name, ask for the numeric HubSpot owner IDs (Settings → Users & Teams in HubSpot). Use defaults for the rest. End with the settings line.

**Scheduled run:** never ask questions. If the project or campaign owners are missing, or an owner is given as a name instead of a number, stop before reading any data and reply with one line naming what's missing and the settings-line format.

## Steps

### 1. Check the sources and dates

Call `list_sources`. HubSpot and at least one of Instantly (`instantly`), lemlist (`lemlist`) and Smartlead (`smartlead`) are required. With no sending tool or no HubSpot there's nothing to match: stop and say which is missing, with its add link (HubSpot, plus the sending tools the settings name, or all three when they name none). Read nothing else and invent no rows; on a first run, still end with the settings line. If one of several sending tools fails, finish with the others and name the one you couldn't read.

### 2. Read the replies and the contacts

Read each connected sending tool's `replied_leads` dataset for the window (fields and labels in `references/fields.md`):

- **Instantly**: one row per lead whose latest reply falls in the window, with interest status, job title and last reply at.
- **lemlist**: one row per lead and campaign with a reply in the window, with lead state and last reply at. A LinkedIn-only reply can come without an email.
- **Smartlead**: one row per lead and campaign who has replied and had campaign activity since the window's first day, with category and sentiment. It has no reply date, so days waiting can't be shown for Smartlead leads.

Then HubSpot `contacts`: record ID, email, additional emails (if `list_fields` offers them), lifecycle stage, Lead status, owner ID, created. These are current records. If the read stops because the account holds more contacts than one read returns, stop the matching: a reply missing from a partial list isn't a missing contact.

### 3. Turn each tool's label into one status

- **Interested**: Instantly Interested, Meeting booked, Meeting completed or Won; lemlist Interested, Meeting booked or Opportunity created; Smartlead an interested category from the settings.
- **Not a lead**: Instantly Not interested, Out of office, Wrong person, Lost or No show; lemlist Not interested, Bounced or Unsubscribed; Smartlead Negative sentiment or a category such as Not Interested, Do Not Contact or Out Of Office.
- **No label**: Instantly `Lead` or `Custom status N`; lemlist any other state (Replied, Replied by email, Replied on LinkedIn and so on); Smartlead no category, or a Neutral category not in the interested list.

Keep the tool, campaign, lead ID and campaign ID on each row; the status change needs them.

### 4. Match on email

Lowercase and trim both sides. Match a reply to a contact whose email, or one of whose additional emails, is the same. Never match on name, company or a similar address. A reply with no email (a lemlist LinkedIn reply) goes under "No email" for someone to check. When nothing matches but a contact shares the reply's email domain (ignoring free mailbox domains such as gmail.com, outlook.com, hotmail.com, yahoo.com, icloud.com), list the pair under "Possible matches" as a question. When one email matches two contacts, list it under "Check by hand" and propose nothing for it.

The same person can reply in several campaigns or tools. Combine their rows by email: Interested wins over No label, which wins over Not a lead. If their interested campaigns have different owners, propose the contact without an owner and list it under "Check by hand".

### 5. Sort each person into one group

Check in this order, because a customer with no owner still goes to the account owner, not an SDR:

1. **Not a lead to follow up:** count by tool and label; no CRM change. Creating these as contacts fills HubSpot with people who asked to be left alone.
2. **No label:** if the contact's Lead status is `OPEN_DEAL`, sales is already talking to them, so propose marking the lead interested in its tool. List the rest for someone to read in that tool's inbox. Datapipe reads the label of a reply, not its text, so never guess what an unlabeled reply says.
3. **No HubSpot contact:** interested and no email match. Create the contact.
4. **Customer:** lifecycle stage `customer`. No change; name the contact owner so the account owner answers, and suggest adding customer emails to the tool's blocklist.
5. **Contact nobody owns:** the owner ID or the Lead status is empty. Set only the empty one(s); never replace an owner or a status someone already set.
6. **Already followed up:** an owner and a Lead status are set. No change.

Show days waiting (today's UTC date minus the last reply's date) where the tool gives a reply date. Sort each group oldest first.

### 6. Propose the changes

Follow the change steps in `references/datapipe-tools.md`. Check `list_change_actions` for the HubSpot properties the owner allowed and which tool actions are on, and `list_change_requests` so a change proposed yesterday and still waiting isn't proposed again.

- **Create a contact** (`hubspot.contact.create`, record `new`): email, company, job title (Instantly only), Lead status, owner from the campaign owners, and the reply property, each only if allowed. With owner `none`, create without one and list it as needing an owner. The tools don't return names, so the rep adds them.
- **Update the contact** (`hubspot.contact.fields`, the record ID): the missing owner and/or Lead status, and the reply property.
- **Mark the lead interested in its tool**, for "No label" leads whose contact has Lead status `OPEN_DEAL`, in chat runs or when the settings allow it: Instantly `instantly.lead.interest` (lead ID, `interested`); lemlist `lemlist.lead.interest` (`<campaign ID>-<lead ID>`, `interested`); Smartlead `smartlead.lead.category` (`<campaign ID>-<lead ID>`, the interested category name exactly as Smartlead shows it). None of them emails the lead. If the action is switched off, keep it as a recommendation.

HubSpot refuses a second contact with the same email; if a create fails that way, the contact exists under an address the read didn't show, so list it under "Check by hand". Reading and labeling replies, answering customers, booking meetings, creating deals and choosing owners stay with the team. Say so in the report.

## Output

```
**Cold email replies → HubSpot, <window>** (<project>)
<One or two sentences: interested people across the tools, how many have no contact or no owner, the oldest wait.>

| Group | People | What happens |
(No HubSpot contact, Contact nobody owns, Customer, Already followed up, then a total of interested people; No label)

**To create**: email, company, tool and campaign, status, replied, days waiting, owner
**To assign**: email, record ID, what's missing, owner
**Customers**, **No label**, **No email**, **Possible matches**, **Check by hand** (only the lists that have rows)

**Changes**: proposed, waiting for approval, done, or recommended (with the reason when a change is switched off).

**Data notes**: tools read and any that failed, window in UTC, how each tool selects replies, row counts per tool, the labels counted as interested, anything that failed.
```

Keep observations and guesses apart: "no contact has this email" is an observation; "she probably replied from her personal address" is a guess for the person to check.

If every interested reply is already followed up or a customer and nothing failed, reply with one line: interested people in the window, by tool, and that all are in HubSpot with an owner.

On a first run, finish with the settings line:

```
Run the Datapipe cold email replies to HubSpot check. Settings: project <name>; sending tools <Instantly workspace, lemlist team, Smartlead account, or all>; HubSpot <account>; owners <[tool:] campaign → owner ID; …; other campaigns → owner ID or none>; Smartlead interested categories <names or default>; Lead status <value>; reply property <internal name or none>; tool status changes on schedule <yes or no>.
```

Suggest running it every morning: an interested reply cools within a day.

## Example

`references/example-report.md` shows a complete report on example data. Use it for tone and layout, never for numbers.
