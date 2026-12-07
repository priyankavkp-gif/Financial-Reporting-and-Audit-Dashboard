# Financial Reporting & Audit Dashboard (Excel)

A one-page Excel dashboard that brings accounts payable, accounts receivable, budget, expense claims and general ledger data together, converted to USD, so a finance or audit reviewer can see where the money stands at a glance.

## What business questions it answers
**- How much do we owe suppliers, and how much are customers yet to pay?**
<img width="1136" height="683" alt="Financial & Audit Dashboard Overview" src="https://github.com/user-attachments/assets/571f7392-c098-4b72-880e-5359158a8b2d" />

**- Are we on budget? Where are we over or under?**
<img width="1175" height="739" alt="Budget Analysis" src="https://github.com/user-attachments/assets/2e287bab-d05a-474f-b54c-77ecf18be985" />

**- Where is employee spend going, and which claims are stuck?**
<img width="1167" height="664" alt="Expenses & Claims" src="https://github.com/user-attachments/assets/6f3eda5d-0107-436a-8f28-ee06ac935077" />

**- What do the books say: revenue, expenses and net income over time?**

<img width="1162" height="698" alt="Gen Ledger 1" src="https://github.com/user-attachments/assets/dd06b4a4-e119-4a9d-a171-d0bdeab76a1d" />

<img width="1162" height="677" alt="Gen Ledger 2" src="https://github.com/user-attachments/assets/302c9565-f775-4add-87a0-da99eadb4a50" />

## Data

Sample (synthetic) data in `Consolidated.xlsx`: accounts payable, accounts receivable, expense claims, budget and forecast, general ledger and monthly exchange rates (USD, GBP, EUR, AUD, CAD).

## How it works

- **Currency conversion:** a lookup on month and currency converts every amount to USD. CAD is quoted per USD, so it is divided; GBP, EUR and AUD are multiplied.
- **Pivot tables and pivot charts** drive the visuals.
- **Ledger logic:** revenue is the credit total, expenses are the debit total, and net income is credit minus debit.
- **Error-proof formulas:** ratios use `IFERROR` so tiles never show `#DIV/0!`.

## Key results

| Metric | Value |
|---|---|
| AP outstanding | $1,348,794 |
| AR outstanding | $2,277,485 |
| Budget vs actual | $3.74M vs $3.79M (about 1.5% over) |
| GL net income | $755,264 |

## Skills shown

Pivot tables and charts, slicers, `SUMIFS`, `INDEX`/`MATCH`, calculated fields, multi-currency conversion, KPI and dashboard design.

## How to use

Open `Consolidated.xlsx` in desktop Excel and go to the **Dashboard** sheet. Use **Data > Refresh All** after changing the source data.

## Meena Prakash




