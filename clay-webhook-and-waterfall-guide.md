# LeadPilot + Clay Webhook & Waterfall Guide (MIT)

Use **LeadPilot** as a fast, deterministic pre-flight seed layer ahead of **Clay** so you only spend expensive Clay People/Work Email enrichment credits on accounts that are actively hiring, sanctions-clear, and NOT sitting behind aggressive enterprise SEG firewalls (Proofpoint, Mimecast, Barracuda, Cisco IronPort, Broadcom Symantec MessageLabs).

---

## Method A: Automated Clay Webhook Table (Recommended for Growth & Agency)

Receive newly matching, pre-audited B2B companies every Monday (07:00 UTC) straight into Clay with zero manual CSV uploads.

### 1. Create a Clay Webhook Table
1. In Clay, click **+ Create New -> Table -> Import data from Webhook**.
2. Copy the generated Clay Webhook URL (`https://api.clay.com/v3/sources/webhook/...`).

### 2. Connect LeadPilot Weekly Watchlist (or n8n Router)
- **Direct (zero middleware)**: Open [LeadPilot Workbench](https://leadpilot.dovafy.com/app?from=clay) -> **Weekly Automated Watchlists** -> configure your ICP filters + offer pitch -> paste the Clay Webhook URL -> click **Save Weekly Watchlist** -> click **Run Now** to send a live test payload.
- **Via n8n (recommended if you want HMAC verification & 1-row-per-lead splitting)**: Import [`n8n-leadpilot-watchlist-router.json`](./n8n-leadpilot-watchlist-router.json) and paste your Clay Webhook URL into the **Push SAFE to Clay Webhook** node. Every `SAFE_TO_OUTREACH` company arrives in Clay as its own clean top-level row.

### 3. Add a Conditional Clay Enrichment Gate (Saves 30-50% Credits)
In Clay, add your **Find People** and **Work Email Waterfall** columns, then open **Run Settings -> Only run if**:

```javascript
{{outreach_safety}} === "SAFE_TO_OUTREACH"
```

- **`SAFE_TO_OUTREACH`** rows run your Clay contact finder using LeadPilot's `target_buyer_titles`, then merge LeadPilot's pre-verified `subject_line` and `personalization_first_line` straight into Instantly or Smartlead.
- **`CAUTION_SEG`** rows skip automated cold-email contact enrichment (protecting your sender domains from Proofpoint/Mimecast traps) and instead surface LeadPilot's `linkedin_people_search_url` + `linkedin_note` for manual SDR LinkedIn outreach.
- **`SKIP`** rows (sanctions hit, null/disposable MX, or `<30d` shell domain) are suppressed automatically.

### Exact JSON Fields Delivered Per Lead

| Field | Type | Example |
| :--- | :--- | :--- |
| `company_name` | string | `"Linear"` |
| `company_domain` | string | `"linear.app"` |
| `outreach_safety` | enum | `"SAFE_TO_OUTREACH"` \| `"CAUTION_SEG"` \| `"SKIP"` |
| `email_gateway` | string | `"Google Workspace"` or `"Proofpoint Enterprise SEG (SEG)"` |
| `is_seg_gateway` | boolean | `false` / `true` |
| `spf_dmarc_grade` | string | `"A+"` / `"A"` / `"B"` |
| `dmarc_policy` | string | `"reject"` / `"quarantine"` / `"none"` / `"missing"` |
| `sanctions_status` | string | `"CLEAR"` / `"POTENTIAL_MATCH"` / `"EXACT_MATCH"` |
| `gleif_lei` | string \| null | `"5493001KJTIIGC8Y1R12"` |
| `active_jobs` | number | `32` |
| `new_jobs_30d` | number | `14` |
| `intent_score` | number | `86` |
| `hiring_surge` | boolean | `true` |
| `leadership_hire` | boolean | `true` |
| `median_salary_usd` | number \| null | `215000` |
| `detected_tech` | string[] | `["Stripe", "TypeScript", "Snowflake"]` |
| `top_signal_job_title` | string \| null | `"Staff AI Engineer"` |
| `target_buyer_titles` | string[] | `["VP Engineering", "Head of AI", "CTO"]` |
| `linkedin_people_search_url` | string | `"https://www.linkedin.com/search/results/people/?..."` |
| `subject_line` | string | `"Staff AI Engineer + Stripe at Linear"` |
| `personalization_first_line` | string | `"Saw Linear opened a Staff AI Engineer role on Stripe..."` |
| `linkedin_note` | string | `"Saw Linear hiring a Staff AI Engineer on Stripe..."` |
| `evidence_refs` | object[] | `[{"source":"hiresignal","field":"topSignalJobTitle","value":"Staff AI Engineer"}]` |

---

## Method B: Clay CSV Seed Table (All Plans, Including Free 10-Credit Trial)

1. Run an ICP Discovery or BYOL Domain List audit inside [LeadPilot Workbench](https://leadpilot.dovafy.com/app?from=clay).
2. Choose your export lane:
   - **`Safe Only (Main Sequencer)`** (`?safety=safe`): strictly `SAFE_TO_OUTREACH` accounts for automated email enrichment.
   - **`Caution SEG Only (Plain-Text Lane)`** (`?safety=caution_seg`): Proofpoint/Mimecast/Symantec SEG accounts for a separate LinkedIn / plain-text 1:1 Clay table.
3. Optional: edit any opening line inline or click **Rewrite** (0 extra credits) directly in the 4-column table before downloading.
4. Click **Clay CSV** to download the 25-column structured CSV (see [`sample-clay-import.csv`](./sample-clay-import.csv) for exact headers).
5. In Clay, click **+ Create New -> Table -> Import from CSV**.
6. Add **Find People at Company** (filter Job Titles using `{{target_buyer_titles}}`) -> **Work Email Waterfall** -> push to Instantly/Smartlead with `{{subject_line}}` and `{{personalization_first_line}}`.

> **Don't use Clay?** LeadPilot Workbench also includes a built-in, zero-PII-storage **BYOK Contact Finder** (paste your own Prospeo, Apollo, or Hunter key in browser `sessionStorage`) to enrich decision-maker work emails and export a merged Instantly/Smartlead CSV directly from your browser.

---

## Method C: Clay HTTP API Column (Zero API Key, Up to 12 Free Checks/Day)

Want to test LeadPilot's live SEG & sanctions pre-flight inside an existing Clay table before creating a LeadPilot account?

1. Add an **HTTP API** enrichment column in Clay:
   - **Method**: `POST`
   - **Endpoint**: `https://leadpilot.dovafy.com/api/check-domain`
   - **Headers**: `Content-Type: application/json`
   - **Body**:
     ```json
     {
       "domain": "{{company_domain}}"
     }
     ```
2. Map these response JSON paths as Clay columns:
   - `outreachSafety` (`SAFE_TO_OUTREACH` / `CAUTION_SEG` / `SKIP`)
   - `mailtrust.segGatewayLabel` (or `mailtrust.providerLabel`)
   - `mailtrust.dmarcPolicy`
   - `mailtrust.spfValid`
   - `mailtrust.domainAgeDays`
   - `bizverify.sanctionsVerdict`
   - `bizverify.gleifLei`
   - `hiring.activeJobs`
   - `linkedinPeopleSearchUrl`

> **Rate limit note**: `/api/check-domain` is rate-limited to 12 free checks per day per outbound IP. For tables with 20-200+ rows, use Method A (Webhook) or Method B (LeadPilot BYOL CSV) so audits run in bulk without IP throttling.
