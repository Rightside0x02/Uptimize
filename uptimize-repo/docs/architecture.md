# Architecture

Uptimize is one orchestrator directing specialist agents. Documents come in through a pipeline, results go out to a client dashboard, and the Uptimize team supervises through a private Discord server.

## Design

```mermaid
flowchart TD
    IN[Inputs: photos, PDFs, scans] --> ORC[Orchestrator]
    ORC --> FO[File organisation]
    ORC --> AC[Accounting and finance]
    ORC --> SI[Supplier and inventory]
    ORC --> PR[Payroll]
    ORC --> SP[Scheduling and permits]
    FO --> ST[(Cloud storage)]
    AC --> DB[(Database)]
    SI --> DB
    PR --> DB
    SP --> DB
    DB --> DASH[Client dashboard]
    DB --> DISC[Team Discord]
```

### Orchestrator

- Receives every input.
- Classifies the document type and content.
- Sends the document to the right agent or agents.
- Resolves conflicts, for example an invoice that touches both accounting and inventory.
- Logs every routing decision.

### Specialist agents

| # | Agent | Responsibility |
| --- | --- | --- |
| 1 | File organisation | Names files consistently, uploads to the right folder, confirms the path |
| 2 | Accounting and finance | Categorises expenses and revenue, tags account codes, keeps running totals |
| 3 | Supplier and inventory | Tracks suppliers, items, prices and stock; flags reorder points |
| 4 | Payroll | Computes hours, rates, deductions and net pay; summaries are reviewed before they are final |
| 5 | Scheduling and permits | Recurring tasks, shifts, permit expiry, calendar events |

## Design compared with what was built

| Area | Design | Built (June 2026) |
| --- | --- | --- |
| Orchestration | Smart routing with conflict resolution | A fixed 10-stage sequence that runs every agent on new data |
| Intake | Upload through the web dashboard | A watched Google Drive folder per client |
| Text reading | Cloud OCR recommended for photos and scans | PDF text extraction with Tesseract as fallback |
| Job handling | A job queue (BullMQ with Redis) between triggers and workers | PM2 runs the pipeline on a 5-minute schedule |
| Team interface | Slash commands, reactions, threads, onboarding command | Agent reports to channels; manual review by reactions |
| Clients | Many clients, fully separated | One test client |

## Interfaces

- **Client:** the web dashboard only. See [deployment](deployment.md).
- **Uptimize team:** Discord. See [discord](discord.md).
- **Data:** Supabase for structured data, Google Cloud Storage for files. See [data model](data-model.md) and [storage](storage.md).
