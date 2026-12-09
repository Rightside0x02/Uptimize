# Discord: the team's command centre

Discord is how the Uptimize team supervises the system. Clients never use it.

## Server structure

```
SYSTEM
   #orchestrator-logs
   #error-queue
   #manual-review

CUSTOMER: [CLIENT NAME]
   #intake
   #file-org
   #accounting
   #inventory
   #payroll
   #scheduling
   #reports
```

Each client's channels sit in their own category with role-based permissions.

## Built

| Channel | What is posted | File |
| --- | --- | --- |
| #manual-review | Low-confidence documents; approve or reject by reaction | `discord/review-queue.js` |
| #accounting | Category breakdown with percentages, supplier totals, anomaly alerts | `discord/accounting-discord.js` |
| #inventory | Supplier spend, reorder and price alerts; top 10 items by spend | `discord/inventory-discord.js` |
| #payroll | Payroll summary and per-employee breakdown | `discord/payroll-discord.js` |
| #scheduling | Deadlines by urgency and action items | `discord/scheduling-discord.js` |

Reports use the brand colours: orange `#D5662B` and navy `#1A1B30`.

## Designed, not built

- Slash commands: `/review accounting client-a last-7-days`, `/status client-a`, `/override inventory client-b item:"cement" set-quantity:500`
- Onboarding: `/onboard name:"Client C" type:construction` to create channels, provision storage and seed the database
- Thread conversations for complex issues
