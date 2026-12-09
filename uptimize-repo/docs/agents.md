# Agents

Each agent owns one area of admin work. All of them use Claude for extraction or categorisation and write their results to the database.

| Agent | File | Built | Test result on record |
| --- | --- | --- | --- |
| Accounting | `agents/accounting-agent.js` | 21 May 2026 | 71 line items categorised from 2 documents |
| Inventory and supplier | `agents/inventory-agent.js` | 2 Jun 2026 | 71 items, 2 suppliers |
| Payroll | `agents/payroll-agent.js` | 2 Jun 2026 | 10 employee records, PHP 330,250 over 209 days |
| Scheduling | `agents/scheduling-agent.js` | 2 Jun 2026 | 1 deadline, 1 task |

File organisation is handled by the pipeline itself. See [pipeline](pipeline.md).

## Accounting agent

- Categorises each line item into 10 categories: materials, labor, equipment, permits, utilities, subcontractor, transport, furnishing, professional_fees, misc.
- Detects anomalies: duplicate documents, missing fields, unusual amounts, missing prices.
- Produces daily summaries broken down by category and by supplier.
- Writes to: `accounting_summaries`. Reads: `documents`, `line_items`, `suppliers`.

## Inventory and supplier agent

- Creates or updates an inventory record for every line item.
- Tracks quantity, average unit price, last purchase price and supplier per item.
- Reorder alerts when an item falls below a configurable threshold.
- Price alerts when a supplier's price moves 10% or more from the average.
- Supplier spend ranking with transaction counts and totals.
- Writes to: `inventory_items`, `price_history`.

## Payroll agent

- Parses labour line items into role, number of workers, days, daily rate and total pay.
- Builds the employee directory automatically, including grouped entries such as "3 workers x 40 days".
- Flags discrepancies: missing rates, missing days, unusually high rates.
- Writes to: `employees`, `payroll_records`.
- Test note: 6 records were missing a daily rate and 3 were missing days worked, and both were flagged.

## Scheduling agent

- Scans documents for dates, deadlines and milestones.
- Seven deadline types: permit_expiry, contract_renewal, project_milestone, payment_due, inspection, delivery, warranty_expiry.
- Creates tasks with a priority by urgency: 7 days or less is high, 30 days or less is medium, more than 30 days is low.
- Updates days remaining daily, flags overdue items, and avoids duplicates on re-runs.
- Writes to: `deadlines`, `tasks`.

## Test scope

All results above come from the same 2 documents: a garments invoice (PHP 41,500) and a construction bill of quantities (PHP 1,423,894). The agents have not been run on a client's live data.
