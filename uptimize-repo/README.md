# Uptimize

Managed AI operations for Philippine SMEs. A pipeline of AI agents reads a client's documents and handles the admin work that follows: filing, accounting, inventory, payroll and deadlines.

This repository holds the technical documentation for Uptimize and the structure for its code.

## Status

A first working version was built between 7 May and 14 June 2026 and tested on 2 documents. The code itself still lives on the host machine and has not been copied into this repository yet. Each code folder lists the files that belong in it.

## How it works

```mermaid
flowchart LR
    A[Client uploads a document] --> B[Read text: PDF extraction or OCR]
    B --> C[Claude extracts structured data]
    C --> D[File in cloud storage + save to database]
    D --> E[Accounting agent]
    D --> F[Inventory and supplier agent]
    D --> G[Payroll agent]
    D --> H[Scheduling agent]
    E --> I[Reports to the team on Discord]
    F --> I
    G --> I
    H --> I
    D --> J[Client dashboard]
    C -. low confidence .-> K[Manual review queue]
```

## Documentation

| Document | What it covers |
| --- | --- |
| [Architecture](docs/architecture.md) | The overall design: orchestrator, agents, interfaces |
| [Agents](docs/agents.md) | Each agent, what it does, its files and test results |
| [Pipeline](docs/pipeline.md) | The 10 stages a document passes through |
| [Data model](docs/data-model.md) | The 10 database tables |
| [Storage](docs/storage.md) | Cloud folder structure and data ownership |
| [Discord](docs/discord.md) | The team's command centre |
| [Deployment](docs/deployment.md) | Host, processes, remote access, health checks |
| [Security](docs/security.md) | Secrets, access rules, data separation, privacy law |
| [Roadmap](docs/roadmap.md) | Build log and what is left |

## Repository layout

| Folder | What belongs here |
| --- | --- |
| `pipeline/` | Document intake, text reading, extraction, routing, orchestration |
| `agents/` | Accounting, inventory, payroll and scheduling agents |
| `discord/` | Report formatters and the manual review queue |
| `dashboard/` | The client dashboard (Next.js) |
| `docs/` | The documents listed above |

## Stack

| Layer | Technology |
| --- | --- |
| AI model | Claude (Anthropic API) |
| Text reading | PDF text extraction, Tesseract OCR as fallback |
| Database and login | Supabase (Postgres, row-level security) |
| File storage | Google Cloud Storage |
| Client dashboard | Next.js 16, TypeScript, Tailwind CSS |
| Process manager | PM2 |
| Remote access | Cloudflare Tunnel |
| Team interface | Discord bot |
| Runtime | Node.js, Python |

## Before adding code

1. Copy `.env.example` to `.env` and fill it in. Never commit `.env`.
2. Check every file for passwords, keys and project identifiers before the first commit.
3. Do not commit client documents.
