# Setup Guide

How to import and run the Invoice Automation for France workflow.

## 1. Create Accounts

- n8n Cloud or self-hosted n8n
- A Gmail account that receives the invoices
- A Google Gemini API key (Google AI Studio)
- A Google account with Sheets access

## 2. Create the Google Sheet

Create a sheet with two tabs, `Invoices` and `Duplicates`, and this header row in both:

```text
invoice_number | supplier | supplier_siret | supplier_vat | invoice_date | due_date | total_ht | vat_rate | vat_amount | total_ttc | status | issue | received_at
```

## 3. Import the Workflow

1. Open n8n and create a new workflow.
2. Choose `Import from file` and select `workflow.json`.

## 4. Add Credentials

- **Gmail OAuth2:** select it in the Gmail trigger and the alert email node.
- **Google Sheets OAuth2:** select it in the four Google Sheets nodes and pick your sheet and tabs (the export contains `YOUR_GOOGLE_SHEET_ID`).
- **Google Gemini (PaLM) API:** select it in the HTTP Request node.
- In the alert email node, replace `you@example.com` with your address.

## 5. Test

Publish the workflow, then email the PDFs in `samples/` to the connected Gmail account.

| PDF | Expected result |
| --- | --- |
| facture_FA-2026-0412 | OK |
| facture_TR-88731 | OK |
| facture_TS-2026-077 | OK |
| facture_IT-2026-1190 | TO CHECK, alert email |
| facture_FA-2026-0412_doublon | DUPLICATE |

## 6. Troubleshooting

- If the AI step fails with a temporary error, enable retry on fail (5 tries, 10 seconds).
- If several emails arrive in one minute and rows are missing, check that every branch returns to the Loop Over Items node.
- If Google Sheets does not update, confirm the headers match exactly.
- If a PDF is a scan with no text, the extraction step returns nothing and the invoice needs manual entry.
