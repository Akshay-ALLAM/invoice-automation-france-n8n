# Invoice Automation for France (n8n + Gemini + Google Sheets)

An n8n workflow that reads supplier invoices from email, extracts the data with AI, checks the maths and French VAT rules, blocks duplicates and logs everything to a Google Sheet. A dashboard shows the results.

> All invoices, suppliers and numbers in this repo are fictional demo data.

![Workflow](assets/workflow-canvas.jpg)

## What it does

1. **Email arrives** with a PDF invoice attached (Gmail trigger, checked every minute).
2. **One invoice at a time** - a loop processes each email separately, so several emails in the same minute never get mixed up.
3. **Read PDF text** - the text is extracted from the PDF.
4. **AI extracts the data** - Gemini returns JSON: invoice number, supplier, SIRET, VAT number, dates, HT, VAT rate, VAT amount, TTC. The prompt forbids the AI from calculating or correcting amounts, it only copies what the invoice says.
5. **Checks** (JavaScript node):
   - HT + VAT = TTC (2 cents tolerance)
   - VAT rate is a valid French rate (20%, 10%, 5.5%, 2.1%)
   - VAT amount matches HT x rate
   - SIRET has 14 digits
   - VAT number looks like `FR` + 11 digits
6. **Duplicate check** - the invoice number is looked up in the sheet.
7. **Saved and alerted**
   - Duplicate: written to the `Duplicates` tab, marked `DUPLICATE`
   - All checks pass: written to `Invoices`, marked `OK`
   - A check fails: written to `Invoices`, marked `TO CHECK`, and an alert email is sent with the reason

## Results on the demo invoices

| Invoice | Case | Result |
|---|---|---|
| FA-2026-0412 | Correct | OK |
| TR-88731 | Correct | OK |
| TS-2026-077 | Correct (5.5% VAT) | OK |
| IT-2026-1190 | Total wrong: 300 + 60 is 360, invoice says 350 | TO CHECK + alert email |
| FA-2026-0412 (again) | Same invoice sent twice | DUPLICATE |

![Invoices tab](assets/sheet-invoices.png)
![Duplicates tab](assets/sheet-duplicates.png)

## Dashboard

A dashboard reads the same Google Sheet and shows invoices received, approved automatically, flagged for review, duplicates blocked and value processed, plus charts by outcome, month and supplier.

![Dashboard](assets/dashboard-overview.jpg)
![Charts](assets/dashboard-charts.jpg)

The dashboard screenshots use 49 fictional sample invoices (`sample-data/sample_invoices.csv`). A live view reads the real Google Sheet.

![Live view](assets/dashboard-live.jpg)

## Stack

n8n (Gmail trigger, Extract from File, HTTP Request, Code, Google Sheets, If, Split in Batches), Google Gemini API, Google Sheets, Gmail.

## Run it yourself

1. Import `workflow/invoice-automation-france.json` into n8n.
2. Create a Google Sheet with two tabs, `Invoices` and `Duplicates`, and these columns: `invoice_number, supplier, supplier_siret, supplier_vat, invoice_date, due_date, total_ht, vat_rate, vat_amount, total_ttc, status, issue, received_at`.
3. In the Google Sheets nodes, pick your sheet (the file contains `YOUR_GOOGLE_SHEET_ID` as a placeholder).
4. Add your own credentials in n8n: Gmail OAuth2, Google Sheets OAuth2, Google Gemini API key.
5. In the alert email node, replace `you@example.com` with your address.
6. Publish the workflow and email one of the PDFs in `samples/` to the connected Gmail account.

## Files

- `workflow/` - n8n workflow export (no credentials)
- `samples/` - 5 fictional PDF invoices, including one with a wrong total and one duplicate
- `sample-data/` - fictional invoice rows used by the dashboard
- `assets/` - screenshots

## Lessons learned

- Several emails arriving in the same minute reach the nodes as one bundle. Without a loop, the sheet lookup drops items. A **Loop Over Items** node with batch size 1 and every branch returning to the loop input fixed it.
- Gemini can return a temporary "service unavailable" error, so the AI node has retry on fail enabled.
- Telling the AI not to calculate keeps its job to reading, and the maths check stays in code where it is predictable.

---

## En bref (FR)

Un workflow n8n qui lit les factures fournisseurs reçues par email, extrait les données avec l'IA (Gemini), vérifie les calculs, la TVA, le SIRET, détecte les doublons et enregistre tout dans un Google Sheet. En cas d'erreur, une alerte email est envoyée. Un tableau de bord présente les résultats.

Toutes les factures et données de ce dépôt sont fictives.

Auteur : Akshay ALLAM
