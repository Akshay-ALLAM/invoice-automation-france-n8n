# Security Notes

This repository is sanitized for public GitHub sharing.

## Removed or Redacted

- Gmail, Google Sheets and Gemini credential IDs
- Google Sheet ID and tab IDs
- Gemini API key
- n8n workflow ID, version ID, node IDs and instance ID
- Real email addresses (replaced by `you@example.com`)

## Public Workflow

`workflow.json` is a scrubbed public export. It uses placeholders such as `YOUR_GOOGLE_SHEET_ID` and contains no credentials.

After importing the workflow into n8n, configure your own credentials privately inside n8n.

## Sample Data

All invoices, suppliers, SIRET and VAT numbers, amounts and dashboard rows are fictional.

## Before Publishing Future Updates

Run a secret scan before every push:

```bash
gitleaks detect --source . --redact --verbose
```

Do not commit `.env` files, exported credentials, API keys, OAuth tokens, live webhook URLs, private Google Sheet IDs, or real supplier invoices.

If a real secret is committed, rotate or revoke it first, then clean the repository history.
