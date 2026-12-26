# 🧼 Sanitization Notes

Every workflow in this repository was exported from a working n8n instance and then sanitized before publishing. This page explains exactly what was removed or replaced, what was kept on purpose, and how the result was verified.

> The original exports are **not** part of this repository or its git history. Only the sanitized copies in [`workflows/`](../workflows/) are published.

## TL;DR

| Check | Result |
|---|---|
| Workflow JSON files | 17 |
| Nodes preserved | 342 of 342 |
| Credential blocks removed | 112 (across all 17 files) |
| Webhook IDs regenerated | 37 (fresh, unique, deterministic UUID v4) |
| `YOUR_*` placeholder names | 34 unique across the catalogue |
| Pinned data / instance metadata | Removed from all 17 files |
| Workflows active after import | 0 (`active: false` everywhere) |
| Source-literal leak check | 0 findings |
| Structural validation (JSON, connections, expressions) | 0 problems |

## What was removed

### 1. Workflow metadata & runtime artefacts

- `id`, `versionId` — n8n instance identifiers.
- `meta` (including `instanceId`) and `tags`.
- `pinData` — pinned execution data that can contain real output rows.
- `active` is forced to `false`, so nothing starts running on import.
- Node `webhookId` values were replaced with fresh UUID v4 values (deterministic per workflow + node, so re-running the sanitizer is stable). Webhook **paths** were kept where generic and cleaned where needed (for example `Plexity-agent` → `perplexity-agent` and `linkdin-enrichment` → `linkedin-enrichment`).

### 2. Credentials

Every `credentials` object on every node was removed: credential IDs, credential names, and the credential type reference stored on the node. Imported workflows show *Credential not set* on each integration node until you pick or create your own — see the [credential checklist](credential-checklist.md).

### 3. Resource IDs and selectors

Resource locator (`__rl`) objects were normalised to semantic placeholders, and cached display names/URLs (`cachedResultName`, `cachedResultUrl`) were removed:

- Google Sheets document IDs → `YOUR_VALID_LEADS_SHEET_ID`, `YOUR_DUPLICATE_LEADS_SHEET_ID`, `YOUR_INVALID_LEADS_SHEET_ID`, `YOUR_SPREADSHEET_ID`, `YOUR_SOURCE_SPREADSHEET_ID`, `YOUR_OUTPUT_SPREADSHEET_ID`
- Google Sheets tab names → neutral, functional tab names (`Sheet1`, `Posts`, `emails`, `Refined_Ideas`)
- Airtable bases → `YOUR_AIRTABLE_BASE_ID`; tables → `YOUR_AIRTABLE_<NAME>_TABLE_ID`
- n8n Data Tables → `YOUR_DATA_TABLE_<NAME>_ID`
- Slack channels → `YOUR_SLACK_<PURPOSE>_CHANNEL_ID`
- Facebook Graph node IDs and one literal business account ID → `YOUR_IG_BUSINESS_ACCOUNT_ID`

### 4. Secrets & tokens

| Source item | Replacement in this repository |
|---|---|
| Cloudflare account ID (in Workers AI URLs) | `YOUR_CLOUDFLARE_ACCOUNT_ID` |
| Cloudflare API token (`Authorization` header) | `Bearer YOUR_CLOUDFLARE_API_TOKEN` |
| ImgBB API key (query parameter) | `YOUR_IMGBB_API_KEY` |
| Apify API token (`Authorization` headers in LinkedIn Enrichment tools) | `Bearer YOUR_APIFY_API_TOKEN` |
| Pushover user key (node field) | `YOUR_PUSHOVER_USER_KEY` |
| Telegram chat ID | `YOUR_TELEGRAM_CHAT_ID` |
| Email addresses in fields and code | `owner@example.com`, `you@example.com`, `contact@example.com`, `name@example.com` |

The sanitizer kept the leading `=` on one Apify header value so n8n keeps treating it as a literal header string, and removed the leading `=` where an expression became a plain placeholder email.

### 5. Brand, personal and sample data

- Private domains → `your-blog.example.com`, `your-portfolio.example.com`, `your-n8n.example.com`, `gotenberg.example.com`
- Store brand in the cart-recovery copy → `Example Store`; discount code → `SAVE10` (replace it with a real coupon in your store)
- Owner and signature fields → `Your Name` / `Your Company`
- Sample Instagram profile URLs → `example_profile_1`, `example_profile_2`
- Sample LinkedIn handle, example person and example domain → `example-profile`, `Jane Doe`, `example.com`
- Time-zone abbreviations and other region hints were dropped from node names (for example a schedule node that ended in a local timezone code now reads `Schedule: Daily at 10:00`; schedules use your n8n instance timezone)
- Personal names, company names, account identifiers and sample data that appeared in prompts, sticky notes, code nodes and sample rows were replaced or removed
- Currency labels in sample copy that were region-specific were normalised to USD

## What was kept on purpose

| Kept | Why it is safe |
|---|---|
| Node IDs and condition IDs (UUIDs) | Internal n8n graph identifiers needed for connections and condition references; they carry no account data. |
| Public service endpoints (`api.cloudflare.com`, `api.apify.com`, `api.imgbb.com`, `serpapi.com`, Google Maps, etc.) | Public APIs, not account-specific. |
| Model names (`gpt-4o`, `gpt-4o-mini`, `gpt-5-mini`, `gpt-image-1-mini`, Claude and Gemini model IDs, Groq and Cloudflare model IDs) | Product configuration, not secrets. |
| Functional tab names (`Sheet1`, `Posts`, `emails`, `Refined_Ideas`) | Generic labels used by the workflow logic. Rename them in n8n if your tabs differ. |
| `Hostinger SMTP` in the AI Lead Outreach node and workflow name | Names the mail-provider integration only; no host, username or password is included. |
| The word `cnic` inside the Support Ticket System `Redact` node | A generic PII-redaction pattern in the redaction script; it matches ID formats and contains no data. |
| Placeholder emails on `example.com` and `Bearer YOUR_*` header values | Clearly fake values on a reserved example domain or named placeholders. |
| `your-blog.example.com`, `gotenberg.example.com`, `your-n8n.example.com` | Example domains you replace with your own. |

## Verification performed

After sanitization the 17 output files were checked with automated scripts:

1. **JSON parse** — all 17 files parse as valid JSON.
2. **Structure preservation** — node counts match the source (342 total), connection groups match (271), all connection endpoints resolve to existing nodes, and all `$('Node Name')` / `$node["Node Name"]` expression references resolve.
3. **Webhook IDs** — all 37 are valid UUID v4 values and unique within their workflow.
4. **Forbidden keys** — no `pinData`, `instanceId`, `versionId`, `credentials`, `cachedResultName` or `cachedResultUrl` anywhere in the outputs.
5. **Source-literal leak check** — sensitive literals extracted from the original exports (workflow IDs, credential names/IDs, webhook IDs, emails, bearer tokens, long hex strings, account IDs, resource selectors, private domains and brand terms) were searched for in the sanitized outputs: **0 leaks** across all 17 files.
6. **High-entropy / long-number scan** — no leftover API keys, long digit IDs or suspicious tokens.
7. **Manual diff review** — every changed string in a masked source → sanitized diff was reviewed for intent.

## What is *not* a secret but still needs your attention

- **Placeholders** — every `YOUR_*` value is fake and must be replaced. See the [credential checklist](credential-checklist.md).
- **Example domains and emails** — `your-blog.example.com`, `your-portfolio.example.com`, `your-n8n.example.com`, `gotenberg.example.com`, `owner@example.com`, `you@example.com`, `contact@example.com`, `name@example.com`.
- **Sample data** — the Abandoned Cart workflow includes mock tables (`mock_orders_v2`, `mock_inventory_v2`), test wait times (2 and 3 minutes) and sample copy; the WordPress workflow includes a sample media filename and excerpt; the Google Maps scraper uses the sample query `dentists`; the LinkedIn Enrichment agent mentions `example-profile`, `Jane Doe` and `example.com` in its tool descriptions.

## Reporting a problem

If you spot something that looks like it should have been sanitized, please use the repository's **Security → Report a vulnerability** tab for a private report rather than opening a public issue, and it will be removed promptly.
