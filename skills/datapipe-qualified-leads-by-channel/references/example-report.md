# Example report (example data)

Every figure below is made up to show the layout and tone. Never reuse these numbers.

---

**Qualified leads by channel, contacts created October 2026, read Dec 2, USD** (Ledgerly)
$37,400 of ad spend brought 350 new HubSpot contacts in October. Paid social had the cheapest leads at $86, but only 12 became sales-qualified or later, so each cost $1,767; Google Ads cost $675 per sales-qualified lead. 37 leads were never worked, and they go to sales before any budget moves.

| Channel | Spend | Contacts | Qualified | Sales-qualified | Customers | Never worked | Cost per lead | Cost per sales-qualified | Label |
|---|---|---|---|---|---|---|---|---|---|
| Google Ads (Paid search) | $16,200 | 104 | 52 | 24 | 6 (small) | 6 (small) | $156 | $675 | Add budget |
| Paid social (Meta Ads + LinkedIn Ads) | $21,200 | 246 | 41 | 12 | 3 (small) | 31 | $86 | $1,767 | Move budget, then recheck |
| Not paid | — | 388 | — | — | — | — | — | — | — |
| **Total paid** | **$37,400** | **350** | **93** | **36** | **9** | **37** | **$107** | **$1,039** | |

Paid social stays one line: the contact fields this connection returns don't include HubSpot's drill-down that names the network, so the HubSpot counts aren't split between Facebook and LinkedIn. Platform figures for context: Meta Ads $9,800, 231 leads in Meta, 198 `generate_lead` events from facebook / paid; LinkedIn Ads $11,400, 58 lead form leads, 41 events from linkedin / paid.

**GA4 check**: 112 lead events from google / cpc against 104 Paid search contacts (+8%); 239 from facebook / paid and linkedin / paid against 246 Paid social contacts (−3%). Both within 15%, so HubSpot credits the right channels.

**Early look, November**: Google Ads 97 contacts, 41 not worked yet; Paid social 233 contacts, 128 not worked yet. Too early for costs.

**Proposal**: move $2,000 of December budget from Paid social to Google Ads, after checking impression share lost to budget in Google Ads. Which platform gives it up is your call: Meta brought far more lead events per dollar, LinkedIn far fewer. Judge it on the December cohort, read Feb 2: keep it if Google Ads stays under about $810 per sales-qualified lead (within 20%) and Paid social doesn't rise above about $2,120. Against September, Google Ads improved from $702 and Paid social worsened from $1,540.

**Never-worked leads for sales** (37; the contact fields this connection returns include no record ID for a list change, so sales adds them to "Paid leads to review" in HubSpot): oct-lead-01@example.com (Oct 3, Paid social), oct-lead-02@example.com (Oct 6, Paid search), oct-lead-03@example.com (Oct 9, Paid social) … the first 25 by created date in the attached list.

**Changes**
- Proposed: 2 rows in "Lead quality review" (Google Ads, Paid social) for October.
- Recommended: the 37 never-worked contacts to "Paid leads to review", added in HubSpot by sales.
- Stays with the account owners: budgets, bids and targeting in Google Ads, Meta Ads Manager and LinkedIn Campaign Manager.

**Data notes**: Spend Oct 1–31: Google Ads and Meta Ads in each account's time zone, LinkedIn Ads in UTC. HubSpot contacts created Oct 1–31 UTC, read Dec 2 (4,912 contacts read, 738 created in October). Lifecycle stages counted as standard; 2 contacts at "other". Microsoft Ads isn't in the project, so Paid search is Google Ads only. Counts under 10 marked small.
