# Example report (example data)

Every figure below is made up to show the layout and tone. Never reuse these numbers.

---

**Cash coverage, Nov 30–Dec 27, 2026, USD** (Harbor & Pine Studio)
Every week ends above the $20,000 buffer, but the week of Dec 21 ends only $1,100 above it and needs Tidewater Group's $18,000 invoice to land on time. On payroll day, Dec 24, cash dips to $3,100 because that payment is expected a day later. $6,300 is overdue or failing and isn't counted.

| Week | Cash in | Planned out | Ending cash | vs buffer |
|---|---|---|---|---|
| Nov 30–Dec 6 | $18,800 | $7,600 | $75,200 | +$55,200 |
| Dec 7–13 | $12,000 | $39,000 | $48,200 | +$28,200 |
| Dec 14–20 | $2,000 | $11,500 | $38,700 | +$18,700 |
| Dec 21–27 | $18,000 | $35,600 | $21,100 | +$1,100 |

**Tight week, Dec 21–27**
- Depends on: Tidewater Group, invoice HP-3318, $18,000, due Dec 22, counted on Dec 25 after the plan's 3-day payout lag. If it arrives 7 days late, the week ends at $3,100, $16,900 below the buffer.
- Payroll day: $34,000 goes out on Dec 24 (row 9). Counting only cash that has landed by then, the balance that day is $3,100.
- What can help: the $5,000 ad budget on Dec 8 (row 7) is marked as movable; moving it past Dec 27 would end the week at $26,100. Collecting the two at-risk invoices would add $6,300.

**At risk, not counted**
| Invoice | Customer | Amount | Why |
|---|---|---|---|
| HP-3271 | Fable Print | $4,800 | 21 days past due |
| HP-3302 | Kiln Coffee | $1,500 | charged automatically; 2 failed attempts, next retry Dec 3 |

**Left out**: Wren Media $3,000 is still a draft, so the customer hasn't received it. Basalt GmbH owes €6,000; the plan is in USD and no rate was applied. Ostrava Supply's $9,000, due Dec 28, lands after the forecast.

**Since last run**: last Monday's run expected $21,400 to arrive Nov 23–29; payouts that arrived those days total $19,900. The difference is Kiln Coffee's $1,500 renewal, whose card charge failed on Nov 26.

**Changes**
- Proposed: a row in "Forecast log" for this run.
- Recommended: mark HP-3271 and HP-3302 with `cash_forecast` = `at_risk` in Stripe; this needs approval in a chat run. If the founder decides to move the ad budget, the run proposes the new date for row 7.
- Stays with the finance team: reminders to Fable Print, asking Kiln Coffee to update its card, sending the Wren Media draft, and any decision on the EUR invoice.

**Data notes**: bank balance $64,000 on Nov 29 (1 day old). Payout lag 3 days, from the plan. Stripe invoices created Aug 3–Nov 30 UTC (41 rows); payouts created Nov 17–30 UTC (7 rows: 5 paid on or before the balance date, 1 in transit arriving Dec 1, 1 pending arriving Dec 2). Cash plan tab "Cash plan", 14 rows, none flagged.
