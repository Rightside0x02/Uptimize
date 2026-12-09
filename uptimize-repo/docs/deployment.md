# Deployment

Everything runs on one dedicated Mac mini, managed by PM2.

## Processes

| PM2 name | What it runs | Schedule |
| --- | --- | --- |
| `uptimize-pipeline` | The document pipeline, single pass | Every 5 minutes; no automatic restart on error |
| `uptimize-review` | The manual review queue | Always on |
| `uptimize-dashboard` | The client dashboard, `next start` on port 3000 | Always on |
| `uptimize-tunnel` | Cloudflare tunnel giving the dashboard a public HTTPS address | Always on |

Processes are saved with `pm2 save`, and `pm2 startup` restarts them after a reboot.

## Dashboard

- Next.js 16, TypeScript, Tailwind CSS.
- Five pages: Overview, Accounting, Inventory, Payroll, Scheduling.
- Login by email and password through Supabase Auth. Every route is behind a guard that redirects to `/login`.
- Built with `npm run build`, served with `next start`.

## Health checks

```
pm2 list            # are all four processes online?
pm2 logs            # recent output and errors
pm2 restart <name>  # restart one process
```

## Known operational risks

| Risk | Detail | Action |
| --- | --- | --- |
| Database pausing | Free Supabase projects pause after 7 days without activity. A paused project can be restored for 90 days; after that only a data download is possible. | Move to a paid plan before a client depends on it, or schedule a keep-alive query |
| Temporary tunnel address | The tunnel was set up as a Cloudflare quick tunnel, whose address changes when it restarts | Use a named tunnel with a fixed domain |
| Single machine | Code, processes and scheduling all sit on one Mac mini | Keep the code in this repository; document a rebuild procedure |
| Pipeline errors | The pipeline does not restart itself on error | Add an alert to #error-queue when a run fails |

## Rebuild checklist

1. Install Node.js, Python, Redis, Tesseract and PM2.
2. Clone this repository and install dependencies.
3. Create `.env` from `.env.example`.
4. Restore or recreate the database schema. See [data model](data-model.md).
5. Start the four processes with PM2, then `pm2 save` and `pm2 startup`.
