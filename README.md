# Invoice Automation for France

An invoice checking workflow built with **n8n, Gmail, Google Gemini AI, JavaScript checks and Google Sheets**.

The workflow reads supplier invoices that arrive by email as PDF files, extracts the data with AI, checks the maths, the VAT and the SIRET, blocks duplicates, and logs every invoice to a Google Sheet. Invoices with a problem are marked `TO CHECK` and trigger an alert email.

> This is a portfolio automation demo. All invoices, suppliers, SIRET and VAT numbers, amounts and dashboard rows are fictional. The workflow export is scrubbed for public GitHub use.

---

## Demo

Narrated walkthrough (AI voice): [English](demo/walkthrough-en.mp4) | [Français, voix IA](demo/walkthrough-fr.mp4)

![n8n workflow canvas](screenshots/workflow-canvas.jpg)

The canvas shows the full path from the email to the checks and the Google Sheet.

### Dashboard

![Dashboard overview](screenshots/dashboard-overview.jpg)
![Dashboard charts](screenshots/dashboard-charts.jpg)
![Dashboard table](screenshots/dashboard-table.jpg)

The dashboard reads the same Google Sheet. The screenshots use 49 fictional sample invoices ([sample-data/sample_invoices.csv](sample-data/sample_invoices.csv)). A live view reads the real sheet.

![Live view](screenshots/dashboard-live.jpg)

### Output Example

![Invoices tab](screenshots/sheet-invoices.png)
![Duplicates tab](screenshots/sheet-duplicates.png)

---

## Problem

Suppliers send invoices as PDF attachments. Someone has to open each one, read the numbers, check the total and the VAT, type everything into a sheet, and notice when the same invoice arrives twice. It is slow, and mistakes slip through.

---

## Solution

1. An email with a PDF invoice arrives in Gmail.
2. n8n processes one invoice at a time.
3. The text is extracted from the PDF.
4. Gemini AI returns the invoice data as JSON. The prompt tells it to copy what is written and never to calculate or correct amounts.
5. A Code node checks the data.
6. The invoice number is looked up in the sheet to catch duplicates.
7. The invoice is saved as `OK`, `TO CHECK` or `DUPLICATE`, and an alert email is sent when it needs a person.

---

## Checks

| Check | Rule |
| --- | --- |
| Total | HT + VAT = TTC, 2 cents tolerance |
| VAT rate | One of 20%, 10%, 5.5%, 2.1% |
| VAT amount | Matches HT x rate |
| SIRET | 14 digits |
| VAT number | `FR` + 11 characters |
| Duplicate | Same invoice number already in the sheet |

---

## Workflow Export

Full public-safe n8n export: [workflow.json](workflow.json)

The file keeps the real node structure and logic. Credentials, the Google Sheet ID, node IDs and email addresses are removed or replaced with placeholders.

---

## Workflow Overview

![Public-safe architecture diagram](screenshots/public-safe-architecture.svg)

```text
Gmail trigger (email with PDF)
      |
      v
Loop Over Items (one invoice at a time)
      |
      v
Extract from File (PDF text)
      |
      v
Gemini AI (extract invoice data as JSON)
      |
      v
Code: maths, VAT and SIRET checks
      |
      v
Google Sheets lookup (invoice number)
      |
      v
Duplicate? --yes--> Duplicates tab
      |
      no
      v
All checks OK? --yes--> Invoices tab (OK)
      |
      no
      v
Invoices tab (TO CHECK) + alert email
```

---

## Workflow Logic

| Step | Node | Purpose |
| --- | --- | --- |
| 1 | Invoice email arrives | Gmail trigger, checks every minute, PDF attachments only |
| 2 | One invoice at a time | Loop Over Items, batch size 1 |
| 3 | Read PDF text | Extract from File |
| 4 | AI extracts invoice data (Gemini) | HTTP Request to the Gemini API, retry on fail |
| 5 | Check maths, VAT and SIRET | Code node, sets `check_ok` and `check_issues` |
| 6 | Look up invoice number | Google Sheets lookup |
| 7 | Duplicate? | If node |
| 8 | All checks OK? | If node |
| 9 | Log duplicate / approved / to check | Google Sheets append |
| 10 | Alert email | Gmail, only for `TO CHECK` |

---

## Google Sheet Columns

```text
invoice_number | supplier | supplier_siret | supplier_vat | invoice_date | due_date | total_ht | vat_rate | vat_amount | total_ttc | status | issue | received_at
```

The sheet has two tabs, `Invoices` and `Duplicates`, with the same columns.

---

## Results on the Demo Invoices

| Invoice | Case | Result |
| --- | --- | --- |
| FA-2026-0412 | Correct | OK |
| TR-88731 | Correct | OK |
| TS-2026-077 | Correct, 5.5% VAT | OK |
| IT-2026-1190 | Wrong total: 300 + 60 is 360, invoice says 350 | TO CHECK, alert email |
| FA-2026-0412 again | Same invoice sent twice | DUPLICATE |

---

## Important Design Decisions

- **The AI only reads, code decides.** Gemini copies the numbers. The arithmetic and the VAT rules run in a Code node, so the result is predictable.
- **No automatic payment or correction.** A flagged invoice goes to a person with the reason written in the sheet.
- **One invoice at a time.** Several emails arriving in the same minute reach n8n as one bundle. A Loop Over Items node with every branch returning to it stops rows from going missing.

---

## Sample Data

- [Sample invoices for the dashboard](sample-data/sample_invoices.csv) - 49 fictional rows
- [Demo PDFs](samples/) - 5 fictional invoices, including one wrong total and one duplicate

---

## Tech Stack

| Area | Tool |
| --- | --- |
| Automation | n8n |
| Inbox | Gmail |
| AI model | Google Gemini API |
| Checks | n8n Code node (JavaScript) |
| Storage | Google Sheets |
| Dashboard | HTML dashboard reading the sheet |

---

## Repository Structure

```text
invoice-automation-france-n8n/
|-- README.md
|-- LICENSE
|-- workflow.json
|-- docs/
|   |-- SECURITY.md
|   |-- SETUP.md
|   `-- WORKFLOW_EXPORT_CHECKLIST.md
|-- demo/
|   |-- walkthrough-en.mp4
|   `-- walkthrough-fr.mp4
|-- sample-data/
|   `-- sample_invoices.csv
|-- samples/
|   `-- 5 fictional invoice PDFs
`-- screenshots/
    |-- dashboard-*.jpg
    |-- sheet-*.png
    |-- workflow-canvas.jpg
    `-- public-safe-architecture.svg
```

---

## Privacy & Security

This public repository is sanitized.

- No API keys, OAuth tokens or credentials.
- Google Sheet ID replaced by a placeholder.
- Node, workflow and instance IDs removed.
- All invoices and company data are fictional.

See [SECURITY.md](docs/SECURITY.md).

---

## Setup

Configure these inside n8n: Gmail OAuth2, Google Sheets OAuth2, a Gemini API key, your Google Sheet with the two tabs, and your alert email address.

Full steps: [SETUP.md](docs/SETUP.md).

---

## What This Project Demonstrates

- Email trigger with PDF attachment handling
- PDF text extraction and AI data extraction into strict JSON
- Business rules in code: arithmetic, French VAT rates, SIRET and VAT number format
- Duplicate detection against a Google Sheet
- Branching into OK, TO CHECK and DUPLICATE paths with an alert email
- Reliable batch handling with Loop Over Items and retry on fail
- A dashboard on top of the same data

---

## Limitations

- Portfolio demo, not a full accounting system.
- Scanned PDFs without text need OCR, which is not included.
- The checks cover French invoice rules only.
- It does not pay, approve or post invoices to accounting software.

---

## Future Improvements

- Part 2: European invoices, Part 3: international invoices.
- OCR step for scanned PDFs.
- Match invoices to purchase orders.
- Send approved invoices to accounting software.

---

## Author

Built by Akshay Allam as an AI automation portfolio project.

## License

MIT License.

---

## En bref (FR)

Workflow n8n qui lit les factures fournisseurs reçues par email en PDF, extrait les données avec l'IA (Gemini), vérifie les calculs, la TVA et le SIRET, bloque les doublons et enregistre tout dans un Google Sheet. Une facture douteuse est marquée `TO CHECK` et déclenche un email d'alerte. Toutes les données sont fictives.
