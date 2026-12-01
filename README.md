# n8n Workflow: Bulk EU VIES VAT Validator & Audit Proof Extractor

Ready-to-import **n8n workflow template** for validating European Union VAT numbers in bulk against the official European Commission VIES API (all 27 EU countries + Northern Ireland `XI`).

Powered by the **EU VIES VAT Bulk Validator** Actor on Apify Store:
https://apify.com/lupik/eu-vies-vat-bulk-validator

## Why use this workflow instead of calling VIES directly?
- **No VIES Rate-Limit Failures:** Automatically throttles concurrent requests per member state and retries transient `MS_MAX_CONCURRENT_REQ` and `MS_UNAVAILABLE` errors.
- **Legal Audit Proof (`consultationNumber`):** Add your own EU VAT number in `requesterVatNumber` to receive an official VIES consultation ID for 0% reverse-charge invoice compliance.
- **Automatic Formatting:** Strips spaces/dashes and converts Greek `GR` prefixes to official `EL`.
- **Clean Routing:** Splits valid vs. invalid VAT numbers in n8n so you can connect directly to Stripe, HubSpot, Xero, Fakturownia, or Google Sheets.

## Quick Setup (2 Minutes)
1. Download `n8n-eu-vies-vat-workflow.json` from this repository.
2. In n8n, go to **Workflows -> Import from File** and select the downloaded JSON.
3. Open the **Validate EU VAT via Apify VIES** node and replace `YOUR_APIFY_API_TOKEN` with your Apify API token.
4. Click **Test workflow** to validate the sample EU VAT numbers (PL, IE, LU).

## Pricing
Pay-per-event on Apify: **$0.005 per validated VAT number** ($5.00 per 1,000 checks). Invalid formats and temporary member-state outages are never charged.
