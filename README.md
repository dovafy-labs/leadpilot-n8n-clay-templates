# LeadPilot Free n8n & Clay Automation Kit (MIT)

Open-source, copy-paste workflow templates connecting **[LeadPilot by Dovafy Labs](https://leadpilot.dovafy.com)** to **n8n**, **Clay**, **Google Sheets**, **Slack**, **Instantly**, and **Smartlead**.

> **Zero proprietary backend code.** Every file in this package is MIT-licensed workflow JSON, sample schema payloads, and Clay waterfall configuration documentation. LeadPilot strictly processes public B2B company intelligence (official ATS boards, US/UK/UN sanctions lists, GLEIF/SEC registries, and public DNS/MX/SPF/DMARC/RDAP records) and never scrapes personal consumer PII or sends cold emails from Dovafy Labs servers.

## What's Included

| File | Auth Required? | What It Automates |
| :--- | :--- | :--- |
| [`n8n-leadpilot-free-seg-check.json`](./n8n-leadpilot-free-seg-check.json) | **None (0 API keys)** | Import and click **Test Workflow** in 10 seconds. Audits B2B domains via `POST /api/check-domain` (12 free checks/day) for Proofpoint/Mimecast SEG firewalls, SPF/DMARC, RDAP age, sanctions, and live ATS hiring intent. |
| [`n8n-leadpilot-watchlist-router.json`](./n8n-leadpilot-watchlist-router.json) | Watchlist Webhook + HMAC Secret | Receives LeadPilot Monday Watchlist webhooks, verifies `X-LeadPilot-Signature` (HMAC-SHA256), pushes `SAFE_TO_OUTREACH` accounts to Clay/Sheets, routes `CAUTION_SEG` accounts to Slack + LinkedIn People search, and logs `SKIP` accounts to a suppression list. |
| [`n8n-leadpilot-byol-preflight.json`](./n8n-leadpilot-byol-preflight.json) | Free/Paid `X-API-Key` | Reads an Apollo/Crunchbase domain sheet (`Prospect_Domains`), queues a LeadPilot BYOL audit via `POST /api/runs`, polls `/step` automatically (3 companies/step with auto-refund on failures), and writes 3 clean safety queues to Google Sheets. |
| [`clay-webhook-and-waterfall-guide.md`](./clay-webhook-and-waterfall-guide.md) | Optional | Step-by-step Clay setup for (A) Automated Webhook Tables from Monday Watchlists, (B) CSV Seed Tables, and (C) Clay HTTP API Enrichment calling `/api/check-domain`. |
| [`sample-webhook-payload.json`](./sample-webhook-payload.json) | Sample Fixture | Exact JSON payload sent by LeadPilot Watchlists (`watchlist.weekly_delta`) for local testing in n8n or Clay. |
| [`sample-clay-import.csv`](./sample-clay-import.csv) | Sample Fixture | Exact 25-column Clay CSV schema exported by LeadPilot Workbench. |

Direct HTTPS downloads (always in sync with production):
- https://leadpilot.dovafy.com/downloads/n8n-leadpilot-free-seg-check.json
- https://leadpilot.dovafy.com/downloads/n8n-leadpilot-watchlist-router.json
- https://leadpilot.dovafy.com/downloads/n8n-leadpilot-byol-preflight.json

---

## 3-Lane Outbound Safety Architecture

```
Apollo / Crunchbase List OR Monday ICP Watchlist
                     |
                     v
    LeadPilot 4-Step Pre-Flight Engine
    (HireSignal ATS + BizVerify OFAC/LEI + MailTrust SEG/DMARC + Grounded Copy)
                     |
        +------------+------------+
        |            |            |
        v            v            v
 SAFE_TO_OUTREACH  CAUTION_SEG   SKIP
 (Google/M365 +    (Proofpoint/  (Sanctions hit,
  Sanctions CLEAR)  Mimecast/     null/disposable MX,
        |           IronPort)     or <30d shell)
        v            |            |
 Clay Webhook ->     v            v
 Find People &     Slack SDR     Suppression_List
 Sequencer         + LinkedIn    (Never email)
```

---

## Quick Start in n8n (30 Seconds)

### Option 1: Try With Zero API Keys (`n8n-leadpilot-free-seg-check.json`)
1. Download [`n8n-leadpilot-free-seg-check.json`](./n8n-leadpilot-free-seg-check.json).
2. In n8n, open **Workflows -> Add workflow -> Menu (...) -> Import from File**.
3. Click **Test Workflow**. It audits `salesforce.com`, `okta.com`, `stripe.com`, and `hubspot.com` live against `https://leadpilot.dovafy.com/api/check-domain` and splits Proofpoint Enterprise SEGs away from clean Google Workspace domains automatically.

### Option 2: Automated Monday Watchlist Router (`n8n-leadpilot-watchlist-router.json`)
1. Import [`n8n-leadpilot-watchlist-router.json`](./n8n-leadpilot-watchlist-router.json) and activate it to get your public HTTPS webhook URL.
2. Open **[LeadPilot Workbench](https://leadpilot.dovafy.com/app?from=n8n)** -> **Weekly Automated Watchlists** -> paste your n8n webhook URL -> save and copy the one-time `whsec_lp_...` signing secret.
3. Set `LEADPILOT_WEBHOOK_SECRET` in your n8n environment variables (the `Verify HMAC Signature` Code node validates `X-LeadPilot-Signature` using constant-time `crypto.timingSafeEqual`).
4. Replace `REPLACE_WITH_CLAY_WEBHOOK_ID` and `REPLACE_WITH_GOOGLE_SHEET_ID`, connect Slack/Sheets credentials, and click **Run Now** inside LeadPilot Workbench to test live delivery.

### Option 3: Batch-Audit Your Own Domain Sheet (`n8n-leadpilot-byol-preflight.json`)
1. Grab your free 10-credit `lp_live_...` API key at **[leadpilot.dovafy.com/app](https://leadpilot.dovafy.com/app?from=n8n)** (no credit card required).
2. In n8n, create a **Header Auth** credential (`Header Name: X-API-Key`, `Value: lp_live_...`) and attach it to the 3 HTTP Request nodes.
3. Put up to 100 domains in a Google Sheet tab named `Prospect_Domains` (`company_name`, `company_domain`) and execute.

---

## Useful Links
- **Free Single-Domain SEG Checker & Shareable Reports**: https://leadpilot.dovafy.com/check (e.g. https://leadpilot.dovafy.com/check/okta.com or https://leadpilot.dovafy.com/check/stripe.com)
- **60-Second Integration Guide**: https://leadpilot.dovafy.com/guide
- **LeadPilot vs Clay Comparison**: https://leadpilot.dovafy.com/vs/clay
- **Workbench (10 Free Credits + Split `Safe Only` / `Caution SEG Only` Export + Zero-PII BYOK Prospeo/Apollo/Hunter Contact Finder)**: https://leadpilot.dovafy.com/app?from=n8n
- **OpenAPI Spec**: https://leadpilot.dovafy.com/openapi.json

## License
MIT License. See [`LICENSE`](./LICENSE).
