# Pipeline

`pipeline/pipeline.js` runs the whole process as one sequence of 10 stages.

```mermaid
flowchart LR
    S1[1 Drive watch] --> S2[2 OCR] --> S3[3 Claude extraction] --> S4[4 File routing + database]
    S4 --> S5[5 Accounting] --> S6[6 Inventory] --> S7[7 Payroll] --> S8[8 Scheduling]
    S8 --> S9[9 Discord reports] --> S10[10 Cleanup]
```

| # | Stage | File | What happens |
| --- | --- | --- | --- |
| 1 | Drive watch | `pipeline/drive-watcher.js` | Picks up new files from the client's watched Google Drive folder |
| 2 | OCR | `pipeline/ocr-pipeline.js` | Extracts text from digital PDFs; falls back to Tesseract for scans |
| 3 | Extraction | `pipeline/claude-extractor.js` | Claude turns the text into structured data |
| 4 | Routing | `pipeline/file-router.js` | Classifies the document, files it in cloud storage, writes it to the database |
| 5 to 8 | Agents | `agents/` | Accounting, inventory, payroll, scheduling |
| 9 | Reports | `discord/` | Each agent posts its report to its channel |
| 10 | Cleanup | `pipeline/pipeline.js` | Moves processed files to `processed/` so they are not read twice |

## Document types

Extraction prompts exist for: invoice, payroll, permit, contract, bill of quantities (BOQ) and project file.

## Behaviour

- Stages only run when there are new files.
- Two modes: `--once` for a single pass, or continuous polling.
- In production it runs in single-pass mode every 5 minutes. See [deployment](deployment.md).

## Manual review

`discord/review-queue.js` sends any low-confidence document to the manual review channel. A person approves, rejects or corrects it. It runs as its own always-on process.

## Confidence on record

| Document | Confidence | Filed under |
| --- | --- | --- |
| Garments invoice | 97% | `invoices/` |
| Construction bill of quantities | 90% | `projects/` |

The confidence threshold that triggers manual review is not recorded. Document it here once confirmed from the code.
