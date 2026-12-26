# ⚙️ Customer Operations

Four workflows that run the back office: recovering abandoned carts, triaging support tickets, generating monthly invoices, and reporting weekly sales.

[← All workflows](../README.md) · [Setup guide](../../docs/setup-guide.md) · [Credential checklist](../../docs/credential-checklist.md)

## At a glance

| Workflow | Nodes | Trigger | Storage | AI | Unique placeholders |
|---|---:|---|---|---|---:|
| [Abandoned Cart Recovery](abandoned-cart-recovery.json) | 79 | Webhooks `POST /product-abandoned`, `POST /product-order-paid` | 4 n8n Data Tables | — | 4 |
| [Support Ticket System](support-ticket-system.json) | 27 | Webhook `POST /support-ticket-system` | Airtable · HubSpot | OpenAI `gpt-4o-mini` + Gemini 2.5 Flash fallback | 8 |
| [Monthly Billing — Supabase to PDF Invoice via Gotenberg](monthly-billing-invoice-automation.json) | 26 | Monthly 1st 09:00 + Manual | Postgres/Supabase · Google Drive | — | 0 |
| [Weekly Sales Summary](weekly-sales-summary.json) | 8 | Every Monday 08:00 | Google Sheets | Claude | 2 |

---

## 1. Abandoned Cart Recovery

📄 [`abandoned-cart-recovery.json`](abandoned-cart-recovery.json) · 79 nodes (including 17 sticky notes) · 2 webhooks · 4 n8n Data Tables

**What it does:** a full cart-recovery state machine. It validates abandoned-cart events, blocks duplicates and paid customers, checks inventory, waits, re-checks payment before every follow-up, sends a 1h → 4h → 24h email sequence (Gmail with SMTP fallback), and records state plus an audit trail in n8n Data Tables.

```mermaid
flowchart TD
    W1["POST /product-abandoned"] --> V["Validate Product Event"]
    V -->|"invalid"| REJ["Audit: payload rejected<br/>→ stop"]
    V -->|"valid"| AUD["Audit: payload accepted"]
    AUD --> DUP{"Already processed<br/>or already paid?"}
    DUP -->|"yes"| STOP["Audit: duplicate / purchased<br/>→ stop"]
    DUP -->|"no"| STK{"All items in stock?"}
    STK -->|"no"| OOS["Audit: out of stock<br/>→ Gmail owner alert"]
    STK -->|"yes"| PEND["Save cart as pending"]

    PEND --> WAIT1["Wait: wait_minutes<br/>(default 60)"]
    WAIT1 --> C1{"Paid during wait?"}
    C1 -->|"yes"| REC1["Audit recovered<br/>→ mark recovered, stop"]
    C1 -->|"no"| E1["1-hour email<br/>Gmail → SMTP fallback"]
    E1 --> WAIT2["Wait: 4-hour step*"] --> C2{"Paid?"}
    C2 -->|"yes"| REC2["Audit recovered<br/>→ mark recovered, stop"]
    C2 -->|"no"| E2["4-hour value-add email<br/>Gmail → SMTP fallback"]
    E2 --> WAIT3["Wait: 24-hour step*"] --> C3{"Paid?"}
    C3 -->|"yes"| REC3["Audit recovered<br/>→ mark recovered, stop"]
    C3 -->|"no"| DISC["Calculate 10% discount<br/>code SAVE10"]
    DISC --> E3["24-hour discount email<br/>Gmail → SMTP fallback"]
    E3 --> DONE["Mark discount_sent<br/>(sequence complete)"]

    W2["POST /product-order-paid"] --> NORM["Normalize Paid Order"] --> SAVE["Upsert into mock_orders_v2"]
```

<sub>*Test timings in this export: the 4-hour wait is **2 minutes** and the 24-hour wait is **3 minutes**. For production set them to **3 hours** and **20 hours** so the emails land at 1 h, 4 h and 24 h.</sub>

### Abandoned-cart branch

- Accepts `cart_id` (or `view_id`), `visitor_id` (or `customer_id`), a valid `email`, `marketing_consent === true`, a valid ISO `viewed_at`, and at least one item with SKU, name, price and quantity. `product_sku`, `price`, `quantity` and `product_url` can also be sent as flat fields for a single-item cart. `currency` defaults to `USD`.
- `test_wait_minutes` (1–60) overrides `wait_minutes` to shorten the first wait for testing.
- Duplicate check uses `cart_state_v2` (`cart_id` / `view_id`); already-paid and during-wait checks query `mock_orders_v2` by email + SKU + `paid_at >= viewed_at`.
- Inventory is checked against `mock_inventory_v2` by `sku` and `stock`. Out-of-stock carts are audited and the owner is emailed via Gmail (2 tries); the customer gets no email and the cart is not stored.
- If both Gmail and SMTP fail, an audit row records the failure and the cart is marked `email_failed` / `manual_review` with no further follow-ups.

### State and audit lifecycle

`pending` → `reminded` → `value_add_sent` → `discount_sent` — or `recovered` / `email_failed` (`manual_review`).

| Data Table | Placeholder | Purpose / columns |
|---|---|---|
| `cart_state_v2` | `YOUR_DATA_TABLE_CART_STATE_V2_ID` | Cart state: `cart_id`, `visitor_id`, `customer_id`, `email`, `product_sku`, `product_name`, `price`, `currency`, `viewed_at`, `status`, `follow_up_sent`, `follow_up_sent_at`, `created_at`, `updated_at`, `event_id`, `next_stage`, `next_due_at` |
| `mock_orders_v2` | `YOUR_DATA_TABLE_MOCK_ORDERS_V2_ID` | Paid orders: `order_id`, `email`, `product_sku`, `sku`, `amount`, `status`, `paid_at` |
| `mock_inventory_v2` | `YOUR_DATA_TABLE_MOCK_INVENTORY_V2_ID` | Stock: `sku`, `stock` |
| `audit_log` | `YOUR_DATA_TABLE_AUDIT_LOG_ID` | Audit trail: `timestamp`, `execution_id`, `event_id`, `view_id`, `workflow_name`, `stage`, `action`, `outcome`, `severity`, `customer_email`, `product_sku`, `product_name`, `reason`, `stock_qty`, `amount`, `currency`, `email_to`, `message_id`, `details_json` |

### Paid-order branch

- `POST /product-order-paid` accepts `{ order_id, email, product_sku, amount, paid_at }`. It normalizes the email/SKU, inserts or updates the paid order in `mock_orders_v2`, and lets any waiting recovery branch detect the purchase at its next payment check.
- **No audit log entry is written on this branch** in the current export; the audit trail records the recovery decision when a waiting branch detects the purchase.
- Both webhooks acknowledge immediately, so rejected payloads are recorded in `audit_log` rather than returned as HTTP errors.

### Setup checklist

- [ ] Connect **Gmail OAuth2** (4 nodes: 3 customer emails + owner alert) and **SMTP** (3 fallback senders).
- [ ] Create the four n8n Data Tables above and replace their placeholders.
- [ ] Seed `mock_inventory_v2` with your SKUs and stock; add test paid orders if you want to exercise the paid paths.
- [ ] Replace `you@example.com` (SMTP fallback *From*), `owner@example.com` (out-of-stock alert), store brand `Example Store`, and coupon `SAVE10` (create a matching coupon in your store or change the code in `Calculate 10 Percent Discount`).
- [ ] Set production wait times: `Wait Until 4-Hour Follow-up` = **3 hours**, `Wait Until 24-Hour Offer` = **20 hours**.
- [ ] Send a sample abandoned-cart event with `test_wait_minutes: 1` and your own email to test the full sequence safely.

---

## 2. Support Ticket System

📄 [`support-ticket-system.json`](support-ticket-system.json) · 27 nodes

**What it does:** turns a raw support email webhook into a deduplicated, redacted, classified and routed ticket. It uses OpenAI as the primary classifier, Gemini as a fallback, Airtable as the system of record, HubSpot for customer context, Slack for team routing, and a dead-letter path for classification failures.

```mermaid
flowchart TD
    W["POST /support-ticket-system"] --> RED["Redact<br/>tokens · emails · names · cards · phones · IDs"]
    RED --> FP["Build Fingerprint"] --> OPEN["Airtable: Get Open Tickets"] --> CHK["Check Duplicate"] --> IF{"Duplicate?"}

    IF -->|"yes"| DUPL["Build Duplicate Log → Airtable: Log Duplicate"]
    DUPL --> DUPN["Slack Duplicate Notice<br/>(General channel)"]

    IF -->|"no"| HS["HubSpot: Find Customer"] --> MRG["Merge CRM<br/>tier + account history"] --> PREP["Prepare Ticket"]
    PREP --> AG["AI Agent<br/>OpenAI gpt-4o-mini · Gemini 2.5 Flash fallback"]
    AG -->|"structured result"| BT["Build Ticket<br/>validate + estimate token cost"]
    AG -.->|"error output"| DL["Build Dead Letter"]
    BT -.->|"invalid classification"| DL

    BT --> CT["Airtable: Create Ticket + Log Audit"]
    BT --> SW{"Route by Category"}
    SW -->|"Billing"| SB["Slack Billing"]
    SW -->|"Technical"| ST["Slack Technical"]
    SW -->|"General / default"| SG["Slack General"]

    DL --> DLS["Airtable: Save Dead Letter + Log Dead Letter"] --> TA["Slack Triage Alert"]
```

- **Trigger:** webhook `POST /support-ticket-system` (production URL `/webhook/support-ticket-system`).
- **Input:** JSON body `{ "from": "customer@example.com", "from_name": "Test User", "subject": "…", "body": "…" }`.
- **Redaction (`Redact`):** tags sensitive values before any AI call — tokens, credentials, emails, names, phone numbers, card numbers (Luhn-checked), expiry/CVV, bank/ID numbers, IPs, dates of birth and addresses. Two switches at the top of the code control email and name redaction (`REDACT_EMAILS_IN_BODY`, `REDACT_NAMES`).
- **Dedupe:** `Build Fingerprint` hashes the normalized content; `Get Open Tickets` + `Check Duplicate` compare it with open tickets. Matches are written to the audit log and a duplicate notice is posted to the General channel.
- **CRM enrichment:** HubSpot `Find Customer` searches by email and requests `email`, `customer_tier`, `account_history`, `lifecyclestage`; the tier and history are merged into the prompt.
- **Classification contract:** category (`Billing`, `Technical`, `General`), urgency (`Low`, `Medium`, `High`), confidence, sentiment, extracted entities (order ID, error code, affected product) and a reason. `Build Ticket` rejects anything outside the allowed category/urgency values. Low-confidence results are flagged `needs_review`.
- **AI fallback:** `gpt-4o-mini` is the primary chat model, with `models/gemini-2.5-flash` attached as fallback (`needsFallback: true`). If both fail, or validation fails, the AI error output flows to `Build Dead Letter`.
- **Routing:** a 4-output Switch sends Billing → Billing channel, Technical → Technical channel, and General/default → General channel. Duplicate notices also go to the General channel placeholder.
- **Storage:** Airtable base `YOUR_AIRTABLE_BASE_ID` with three tables — Tickets (`YOUR_AIRTABLE_TICKETS_TABLE_ID`), Audit Log (`YOUR_AIRTABLE_AUDIT_LOG_TABLE_ID`) and Dead Letter (`YOUR_AIRTABLE_DEAD_LETTER_TABLE_ID`).
- **Cost tracking:** `Build Ticket` contains `PRICE = { in: 0.15, out: 0.60 }` (USD per 1M tokens) — update it to current pricing.

**Setup checklist**

- [ ] Connect **Airtable OAuth2** (6 nodes), **HubSpot OAuth2** (1 node), **OpenAI** (1 node), **Google Gemini (PaLM) API** (1 fallback node, exported as `googlePalmApi`), **Slack OAuth2** (5 nodes).
- [ ] Replace the Airtable base/table placeholders and the four Slack channel placeholders (`YOUR_SLACK_BILLING_TEAM_CHANNEL_ID`, `YOUR_SLACK_TECHNICAL_TEAM_CHANNEL_ID`, `YOUR_SLACK_GENERAL_TEAM_CHANNEL_ID`, `YOUR_SLACK_TRIAGE_CHANNEL_ID`).
- [ ] Create the Airtable columns listed in the [credential checklist](../../docs/credential-checklist.md#12-support-ticket-system) (Tickets, Audit Log, Dead Letter).
- [ ] Adjust HubSpot property names if your portal differs.
- [ ] Activate the workflow and POST a test ticket.

---

## 3. Monthly Billing — Supabase to PDF Invoice via Gotenberg

📄 [`monthly-billing-invoice-automation.json`](monthly-billing-invoice-automation.json) · 26 nodes

**What it does:** on the 1st of each month, claims eligible billing records from Postgres/Supabase, pulls client details and line items, builds invoice HTML, renders a PDF with Gotenberg, files it in Google Drive (`Year/Month` folders under My Drive), emails it via Gmail, and marks the record `sent`.

```mermaid
flowchart TD
    T["⏰ Monthly Schedule: 1st at 09:00<br/>or Manual Test Trigger"] --> CFG["Workflow Config<br/>invoicesRootFolderId = root"]
    CFG --> CLAIM["Postgres: Claim Eligible Billing Records<br/>current month · pending · limit 500"]
    CLAIM --> LOOP{"Loop Over Clients"}
    LOOP --> EM{"Billing email exists?"}
    EM -->|"no"| UM["Postgres: Update Missing Billing Email<br/>status = billing_email_missing"] --> LOOP
    EM -->|"yes"| LI["Postgres: Fetch Line Items"] --> HTML["Build Invoice Data & HTML"]
    HTML --> VAL{"Invoice data valid?"}
    VAL -->|"no"| UI["Postgres: Update Invalid Line Items<br/>status = invalid_line_items"] --> LOOP
    VAL -->|"yes"| YF["Drive: Search / create Year folder"] --> MF["Drive: Search / create Month folder"]
    MF --> BIN["Create HTML Binary"] --> GOT["Gotenberg: HTML → PDF"]
    GOT --> UPL["Drive: Upload Invoice PDF"] --> CTX["Restore Invoice Context + PDF"]
    CTX --> GM["Gmail: Send Invoice via Gmail"] --> SENT["Postgres: Update Billing Record - Sent<br/>status = sent · invoice number · total · Drive link"] --> LOOP
```

- **Triggers:** monthly schedule `0 9 1 * *` (09:00 on the 1st, instance timezone) + Manual Test Trigger.
- **Eligibility SQL (`Claim Eligible Billing Records`):** joins `public.billing_records` and `public.clients` for the current month (`to_char(CURRENT_DATE, 'YYYY-MM')`), keeps `pending` records, picks one record per `client_id` + `billing_month`, skips clients already `processing` or `sent` for that month, claims up to 500 rows with `FOR UPDATE … SKIP LOCKED`, and sets `invoice_status = 'processing'`.
- **Validation:** missing `billing_email` → `billing_email_missing`; invalid/missing line items or bad billing period → `invalid_line_items`; both clear `processing_started_at` so they can be retried after you fix the data.
- **Folders:** `Workflow Config` sets `invoicesRootFolderId: "root"`. Year and Month folders are searched/created under **My Drive** — no manual parent folder needed.
- **PDF:** `HTML to PDF (Gotenberg)` POSTs multipart form data to `https://gotenberg.example.com/forms/chromium/convert/html`.
- **Email:** Gmail sends to `owner@example.com` in this export (replace it with the real recipient or make it dynamic from the client/billing record), subject `Invoice {invoice_number} for {period}`, with a Drive link in the body.
  - **Attachment gap:** the email body says the invoice *"is attached"*, but the exported Gmail node has **no attachment configured** (the PDF binary is available as `data` after `Restore Invoice Context + PDF`). Add the binary field `data` under the Gmail node's **Attachments** option if you want the PDF attached; otherwise the email only links to Drive.
- **Database schema expected:** `public.clients` (`client_id`, `client_name`, `company_name`, `billing_email`, `currency`, `tax_percentage`), `public.billing_records` (`id`, `client_id`, `billing_month`, `invoice_status`, `processing_started_at`, `invoice_number`, `invoice_total`, `sent_date`, `drive_file_id`, `drive_file_url`), `public.billing_line_items` (`id`, `billing_record_id`, `description`, `quantity`, `unit_price`).
- **Placeholders:** none (`YOUR_*`); you must still edit the Gotenberg URL and the Gmail recipient.

**Setup checklist**

- [ ] Connect **Postgres** (5 nodes; point at Supabase with SSL enabled) and align table/column names with the SQL.
- [ ] Connect **Google Drive OAuth2** (5 nodes) and **Gmail OAuth2** (1 node).
- [ ] Gotenberg is preconfigured with **HTTP Basic Auth** — select a credential if your server requires auth, or switch Authentication to None if it does not.
- [ ] Replace `gotenberg.example.com` and `owner@example.com`.
- [ ] Test with the Manual Test Trigger and one pending record for the current month, line items and a client with `billing_email`.

---

## 4. Weekly Sales Summary

📄 [`weekly-sales-summary.json`](weekly-sales-summary.json) · 8 nodes (including 1 sticky note)

**What it does:** every Monday morning it reads order rows from Google Sheets, keeps the previous 7 days, aggregates them, asks Claude to write a concise performance summary, and posts it to Slack.

```mermaid
flowchart LR
    T["⏰ Every Monday 08:00"] --> GS["Google Sheets:<br/>Read Orders"]
    GS --> FLT["Keep Last 7 Days<br/>(Order Date)"]
    FLT --> AGG["Combine Orders<br/>Order ID · Order Date · Product · Quantity · Amount"]
    AGG --> AG["Weekly Sales Summary Agent<br/>Claude"]
    AG --> SL["Slack: Post to Slack"]
```

- **Trigger:** every Monday at 08:00 (instance timezone) via `Every Monday 8:00 AM`.
- **Input sheet:** `YOUR_SPREADSHEET_ID` → tab `Sheet1` with columns `Order ID`, `Order Date`, `Product`, `Quantity`, `Amount`. `Order Date` must parse as a valid date (ISO 8601 recommended).
- **Filter/aggregate:** keeps rows whose `Order Date` falls within the last 7 days and combines the fields the agent needs per order.
- **AI summary:** Claude (`claude-sonnet-5` selector in the export — pick a model available to your key) writes the summary covering revenue, unique orders, average order value and top product.
- **Output:** `Post to Slack` sends the summary to `YOUR_SLACK_WEEKLY_SALES_SUMMARY_CHANNEL_ID`.
- **Credentials to connect:** Google Sheets OAuth2, Anthropic, Slack OAuth2.
- **Placeholders:** `YOUR_SPREADSHEET_ID`, `YOUR_SLACK_WEEKLY_SALES_SUMMARY_CHANNEL_ID`.

---

[← All workflows](../README.md) · [← Content & Social](../content-and-social/README.md) · [AI Assistants →](../ai-assistants/README.md)
