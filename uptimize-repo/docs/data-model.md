# Data model

Structured data lives in Supabase (Postgres). There are 10 tables, all with row-level security enabled and read-access policies for the dashboard.

| Table | Purpose | Written by |
| --- | --- | --- |
| `documents` | One row per processed document | File routing |
| `line_items` | Line items with prices, quantities and units | File routing |
| `suppliers` | Supplier directory, de-duplicated, with running transaction totals | File routing |
| `accounting_summaries` | Daily summaries by category and supplier | Accounting agent |
| `inventory_items` | Tracked materials and items | Inventory agent |
| `price_history` | Unit price per item per supplier over time | Inventory agent |
| `employees` | Worker directory with roles, rates and earnings | Payroll agent |
| `payroll_records` | Pay calculations per period, linked to source documents | Payroll agent |
| `deadlines` | Permit expiry, renewals, payments due, milestones | Scheduling agent |
| `tasks` | Action items generated from deadlines | Scheduling agent |

```mermaid
erDiagram
    documents ||--o{ line_items : contains
    suppliers ||--o{ documents : issues
    line_items ||--o{ inventory_items : updates
    inventory_items ||--o{ price_history : has
    employees ||--o{ payroll_records : has
    documents ||--o{ payroll_records : source
    documents ||--o{ deadlines : source
    deadlines ||--o{ tasks : creates
```

The relationships above are inferred from the build log. Confirm them against the live schema.

## Indexes on record

- Documents and line items: document type, vendor, date, category.
- Inventory: item name, category, date.
- Payroll: employee, period, document.
- Deadlines and tasks: due date, type, status, priority.

## To do

- Export the schema (`supabase db dump --schema-only`) into `docs/schema.sql` so the column definitions are under version control.
- Add a client identifier to every table before a second client is onboarded. See [security](security.md).
