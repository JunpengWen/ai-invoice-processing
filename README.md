# AI Invoice Processing

I built an n8n prototype for a consulting project about workflow automation for small businesses. It takes invoices from email, extracts structured data, and routes high-value records for manual review.

## Workflow

1. A Gmail trigger starts the workflow when an invoice arrives.
2. An OpenAI step extracts structured invoice fields.
3. The workflow compares those fields with existing records in Google Sheets.
4. An amount-based rule flags high-value invoices for manual review. A registration step writes invoice data to Google Sheets.

## My contribution

I built the n8n workflow, connected Gmail, OpenAI, and Google Sheets, and configured record matching and review routing.

## Verification

This repository documents a prototype. The next validation pass will use synthetic invoices to check standard intake, duplicate records, missing fields, and high-value routing.
