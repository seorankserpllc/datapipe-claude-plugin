# Example report (example data)

Every figure, address and ID below is made up to show the layout and tone. Never reuse them.

---

**Cold email replies → HubSpot, Nov 20–Dec 3, 2026** (Northwind Outbound)
14 people replied with interest across Instantly (9), lemlist (3) and Smartlead (2). 5 have no HubSpot contact (the oldest replied on Nov 24, 9 days ago) and 3 are contacts nobody owns; 5 are already being followed up and 1 is a customer.

| Group | People | What happens |
|---|---|---|
| No HubSpot contact | 5 | Create and assign |
| Contact nobody owns | 3 | Set the missing owner or Lead status |
| Customer | 1 | Tell the account owner |
| Already followed up | 5 | No change |
| **Interested people** | **14** | |
| No label | 7 | Mark 2 interested, read 5 |

**To create**

| Email | Company | Tool and campaign | Status | Replied | Waiting | Owner |
|---|---|---|---|---|---|---|
| dana@fernhill.example | Fernhill Software | Instantly · SaaS founders, US | Interested | Nov 24 | 9 days | 76210455 |
| omar@brightpath.example | Brightpath Agency | lemlist · Agency owners, UK | Meeting booked | Nov 28 | 5 days | 76210519 |
| li@quartzlabs.example | Quartz Labs | Instantly · SaaS founders, US | Interested | Dec 1 | 2 days | 76210455 |
| sam@ledgerline.example | Ledgerline | Instantly · Fintech operations | Interested | Dec 2 | 1 day | 76210455 |
| noor@kestrelpay.example | Kestrel Pay | Smartlead · Fintech CFOs | Meeting Request | not given | — | 76210588 |

**To assign**

| Email | Record ID | Missing | Owner |
|---|---|---|---|
| ruth@tallgrass.example | 48213300107 | Owner and Lead status | 76210455 |
| ivan@mossandmain.example | 48213300112 | Owner and Lead status | 76210519 |
| chloe@paywise.example | 48213300118 | Lead status (owner 76210455 kept) | — |

**Customers**: jo@ridgewaypay.example replied Interested in Instantly on Nov 27; the contact is a customer owned by 76210588, who should answer. Add customer emails to each tool's blocklist so the next campaign skips them.

**No label**: pat@vantaforms.example (Instantly) and lena@greyfield.example (lemlist, state Replied by email) are contacts with Lead status OPEN_DEAL, so sales is already talking to them. 5 more need someone to read and label the reply: 3 in Instantly, 1 in lemlist, 1 uncategorized in Smartlead.

**No email**: one lemlist LinkedIn reply in Agency owners, UK (lead lea_Qm41Tz88) has no email to match.

**Possible matches**: sam@ledgerline.example has no contact, but samantha.ortiz@ledgerline.example is contact 48213300131 at Ledgerline. Same person or a colleague? Check before approving the new contact.

**Changes**
- Proposed: 5 HubSpot contacts with email, company, Lead status OPEN, the campaign's owner and Outbound reply (for example "Interested · Instantly · SaaS founders, US · replied 2026-11-24"), plus job title for the 3 from Instantly; owner and Lead status on 3 contacts nobody owns.
- Recommended: mark pat@vantaforms.example Interested in Instantly and lena@greyfield.example interested in lemlist. Status changes in the sending tools are left to chat runs in these settings.
- Stays with the team: reading the 5 unlabeled replies, answering the customer, adding names, booking meetings and creating deals.

**Data notes**: Instantly leads whose latest reply was Nov 20–Dec 3 (UTC), 31 leads. lemlist leads with a reply Nov 20–Dec 3, 9 rows for 8 people. Smartlead leads who replied and had campaign activity since Nov 20, 6 leads; Smartlead gives no reply date. Interested: Instantly Interested, Meeting booked, Meeting completed, Won; lemlist Interested, Meeting booked, Opportunity created; Smartlead Interested, Meeting Request. HubSpot contacts read Dec 3, 4,812 contacts, matched on primary and additional emails in lowercase.
