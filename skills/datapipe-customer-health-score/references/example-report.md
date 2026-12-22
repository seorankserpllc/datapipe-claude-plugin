# Example report (example data)

Every figure below is made up to show the layout and tone. Never reuse these numbers.

---

**Customer health, week ending Nov 29, 2026** (Lanternly)
28 of 30 paying accounts scored. Two are newly at risk: Halden Robotics has an invoice open after 3 attempts and usage down 58%, and Brightmoor Foods pays on time but nobody there has viewed a report in two weeks. Call Halden first.

| Band | Accounts | Last invoice total (USD) |
|---|---|---|
| At risk | 3 | $5,100 |
| Watch | 6 | $6,300 |
| Healthy | 19 | $19,800 |
| Not scored | 2 | $900 |

**Needs attention this week**

| Account | Score (last week) | Band move | Billing | Usage | Support |
|---|---|---|---|---|---|
| Halden Robotics | 15 (50) | Watch → At risk | Risk: $2,400 open, 3 attempts | Risk: 7,900 → 3,320 (−58%) | Watch: 1 ticket open 9 days |
| Brightmoor Foods | 45 (85) | Healthy → At risk | Fine: all paid | Risk: none in the last 2 weeks | Watch: 1 ticket open 8 days |
| Tessaly Legal | 65 (100) | Healthy → Watch | Fine: all paid | Watch: 2,600 → 1,790 (−31%) | Watch: 3 tickets in 30 days |
| Corrigan Media | 50 (70) | Watch, falling | Fine: all paid | Watch: 4,100 → 2,950 (−28%) | Risk: 6 tickets in 30 days |
| Oakfield Vets | 85 (70) | Watch → Healthy | Fine: the open invoice was paid | Fine: +6% | Watch: 1 ticket open 10 days |

Quill Studios stays At risk at 30 for a second week; it got an Asana task last week, so no new one is proposed.

**Not scored**: Wren Tutors bills to a free mailbox address. Vale Fitness is billed at valefitness.example and has no usage row; PostHog has valefit.example, which may be the same company. Confirm it and add it to the domain exceptions.

**No HubSpot company**: Ardent Schools (ardentschools.example).

**Changes**
- Done: 30 rows appended to "Health score history".
- Done: Asana tasks "Call Halden Robotics: health score 15" and "Call Brightmoor Foods: health score 45" in Customer success follow-ups, due Dec 3, assigned to each company's owner.
- Waiting for approval: Health status on Halden Robotics, Brightmoor Foods, Tessaly Legal and Oakfield Vets; Health reason on Halden Robotics, Brightmoor Foods, Tessaly Legal and Corrigan Media.
- Stays with finance: the Halden Robotics payment in Stripe. Stays with the account team: the calls and the open tickets.

**Data notes**: Stripe invoices created Aug 2–Nov 29 (UTC), 118 invoices, USD only. PostHog insight 482913 "Reports viewed by company domain, weekly", refreshed Nov 30 06:10, weeks of Oct 5–Nov 23 in UTC, 27 breakdown values. Zendesk tickets created Oct 31–Nov 29 and every open ticket. Rules v1 (billing 30, usage 40, support 30; bands 80/50).
