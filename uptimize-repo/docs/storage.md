# Storage

Documents are kept in Google Cloud Storage.

## Folder structure

```
/invoices/[year]/[month]/
/receipts/[year]/[month]/
/legal/permits/
/legal/contracts/
/payroll/[year]/[quarter]/
/reports/weekly/
/projects/[project-name]/drawings/draft/
/projects/[project-name]/drawings/final/
/projects/[project-name]/mom/
/projects/[project-name]/boq/
```

## Ownership model (design)

- Storage sits under the client's own cloud account.
- Uptimize gets delegated access to read, write, organise and manage. It cannot transfer ownership or delete the account.
- If the client stops the service, their data stays where it is.

## As built

One bucket under Uptimize's own cloud project, used for testing. Moving to client-owned storage is part of onboarding a real client.

## Intake

Each client has a watched Google Drive folder. Files dropped there are picked up by the pipeline and moved to `processed/` afterwards.
