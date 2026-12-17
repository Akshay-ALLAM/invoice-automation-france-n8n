# Workflow Export Checklist

Before publishing any n8n workflow export, check that it does not expose private data.

## Replace These Values

| Private value | Public placeholder |
| --- | --- |
| Google Sheet ID | `YOUR_GOOGLE_SHEET_ID` |
| Alert email address | `you@example.com` |
| Credentials block of each node | removed |
| n8n workflow, node and instance IDs | removed |

## Safe To Keep

- Node names
- The AI prompt without private data
- Code-node checking logic
- Sheet column names
- Sample data with fictional suppliers

## Search Before Publishing

Search the exported JSON for:

```text
token
secret
api_key
access_token
refresh_token
client_secret
@gmail.com
AIza
sk-
docs.google.com/spreadsheets/d/
```

If any real token, account or private Sheet ID appears, replace it before committing.
