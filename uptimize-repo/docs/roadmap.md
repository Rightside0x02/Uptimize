# Roadmap

## Build log

| Phase | What was built | Completed |
| --- | --- | --- |
| 0 | Environment: tools, accounts, credentials, connections verified | 7 May 2026 |
| 1 | Document ingestion and organisation: watch folder, OCR, extraction, routing, review queue | 20 May 2026 |
| 2 | Accounting agent, first 4 database tables | 21 May 2026 |
| 3 | Inventory and supplier agent | 2 Jun 2026 |
| 4 | Payroll agent | 2 Jun 2026 |
| 5 | Scheduling agent | 2 Jun 2026 |
| 6 | Unified 10-stage pipeline under PM2 | 2 Jun 2026 |
| 7 | Client dashboard with login, deployed behind a tunnel | 14 Jun 2026 |

## Next

- [ ] Confirm the database can be restored, or rebuild the schema
- [ ] Copy the code from the host into this repository, after a secrets check
- [ ] Export the database schema into `docs/schema.sql`
- [ ] Test on a larger set of real documents
- [ ] Named Cloudflare tunnel with a fixed address
- [ ] Failure alerts for pipeline runs

## Not started

- [ ] Smart routing and conflict resolution in the orchestrator
- [ ] Client identifier and per-client row-level security
- [ ] Upload through the dashboard
- [ ] Automated daily and weekly summaries for clients
- [ ] System-wide anomaly detection and alerting
- [ ] Natural-language query interface
- [ ] Custom report builder
- [ ] Discord slash commands and client onboarding command

## First client rollout

1. Discovery call to map current workflows.
2. Pilot: file organisation and supplier database.
3. Expand: accounting, payroll and project tracking.
4. Full handover with ongoing managed support.
