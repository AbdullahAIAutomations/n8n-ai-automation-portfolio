# 🚀 Setup Guide

This guide walks you through importing any workflow from this portfolio into n8n, replacing the placeholders, connecting your own credentials and testing safely — followed by short recipes for each of the 17 workflows.

> **Short on time?** Read [Before you start](#before-you-start), [Import a workflow](#-import-a-workflow), [Replace placeholders](#-replace-placeholders--example-values) and [Connect credentials](#-connect-credentials). Then jump to the recipe for the workflow you want.

---

## Before you start

### n8n

- Use a recent n8n version (Cloud or self-hosted). Some nodes rely on newer capabilities: **n8n Data Tables** (Abandoned Cart Recovery), recent LangChain nodes (`@n8n/n8n-nodes-langchain.*`), and Facebook Graph API nodes up to `v25.0`.
- Two verified community node packages are used:
  - **`n8n-nodes-serpapi`** — the SerpApi tool nodes in *Perplexity Agent*.
  - **`n8n-nodes-cloudinary`** — image/video hosting in *Instagram Video Publisher Workflow*.
  Install them from **Settings → Community Nodes** (or when prompted from the node picker) before importing those two workflows.
- Know your instance **timezone** (Settings → General / Workflow settings). Schedule triggers fire in the instance timezone. Some node names keep the original "9 AM" label while the cron rule in the node is the source of truth — check the node's schedule rule if timing matters.

### Accounts & keys you may need

Only for the workflows you plan to run:

| Category | Services used in the catalogue |
|---|---|
| AI | OpenAI, Anthropic Claude, Google Gemini, Groq, Cloudflare Workers AI |
| Data | Airtable, Google Sheets, Google Docs, Google Drive, Supabase/Postgres, HubSpot, n8n Data Tables |
| Messaging | Slack, Gmail, SMTP, Telegram, Pushover |
| Media & publishing | Cloudinary, ImgBB, Facebook Graph API (Instagram), WordPress REST API, Gotenberg |
| Research & scraping | SerpApi, Apify, RSS feeds |

---

## 📥 Import a workflow

1. Open the workflow file you want from the [`workflows/` catalog](../workflows/README.md) on GitHub and download it (**Raw** → save as `.json`), or copy its raw URL.
2. In n8n open **Workflows → Add workflow**.
3. On the empty canvas open the **⋯** menu → **Import from File…** (or **Import from URL**) and choose the JSON file. On some n8n versions you can also click the canvas and paste the JSON directly with `Ctrl/Cmd + V`.
4. The workflow opens with `active: false`. Nothing runs until you finish the setup below and activate it.

> **Why does every node say "Credential not set"?** All credential references were removed during sanitization. That is expected — see [sanitization-notes.md](sanitization-notes.md).

---

## 🔍 Replace placeholders & example values

### 1. Find every `YOUR_*` placeholder

- In the workflow JSON on your computer, search for `YOUR_` (any text editor). Each hit maps to a row in the [credential checklist](credential-checklist.md).
- Or open each node listed for your workflow in the checklist and update the resource selector / header / query / code field directly.

There are **34 unique placeholders** across the whole catalogue (Airtable IDs, Google Sheets IDs, Slack channel IDs, n8n Data Table IDs, Apify/Cloudflare/ImgBB/Telegram/Pushover values and the Instagram Business Account ID).

### 2. Replace example domains & emails

| Example value | Where | Replace with |
|---|---|---|
| `your-blog.example.com` | Content Repurposing (`Read RSS`), WordPress Blog Writing (`HTTP Request`, `HTTP Request1`), writer system prompt | Your blog / WordPress domain and RSS feed URL |
| `your-portfolio.example.com` | AI Lead Outreach (`Set: Owner Profile & Service Pitch`) | Your real portfolio or proof link |
| `gotenberg.example.com` | Monthly Billing (`HTML to PDF (Gotenberg)`) | Your Gotenberg server URL |
| `your-n8n.example.com` | Global Error Notifier (`Format Notification`) | Your n8n base URL |
| `contact@example.com` | AI Lead Outreach (`sender_email`) | Your verified sender address |
| `owner@example.com` | Abandoned Cart (`Email Owner - Out of Stock`), Monthly Billing (`Send Invoice via Gmail`) | Your inbox / billing recipient |
| `you@example.com` | Abandoned Cart (SMTP fallback *From*) | Your SMTP sender address |
| `name@example.com` | Support Ticket System (redaction example only) | Can stay — it is only a comment/example |

### 3. Sample copy and test settings

These are intentional demo values, not leaks — review them before going live:

- **Abandoned Cart Recovery:** store brand `Example Store`, coupon `SAVE10`, owner/from emails above, and the **test wait times** (`Wait Until 4-Hour Follow-up` = 2 minutes, `Wait Until 24-Hour Offer` = 3 minutes). See its recipe below for production timings.
- **WordPress Blog Writing Agent:** media upload filename `new-ai-models-october-2026.png` and fixed excerpt `"Every major AI model released in October 2026 in one place."`
- **Google Maps Scraper:** sample search URL ending in `/maps/search/dentists`.
- **Instagram Post Scraper:** sample profiles `example_profile_1`, `example_profile_2`.
- **LinkedIn Enrichment:** sample handle/name/domain `example-profile`, `Jane Doe`, `example.com` in the tool descriptions.

### 4. Match your sheet tabs and table fields

Google Sheets tab names in this repo are `Sheet1`, `Posts`, `emails` and `Refined_Ideas`. Either rename your tabs to match or reselect the tab in each Google Sheets node. Airtable nodes map fields by name — compare them with your tables (details per workflow in the checklist).

---

## 🔌 Connect credentials

1. Open each integration node that displays **Credential not set**.
2. Choose an existing credential from the dropdown, or click **Create new credential** and follow n8n's sign-in / key steps.
3. Save the node. The warning disappears once a credential is selected.

**Special cases to watch for**

- **Nodes that had no credential in the original export** — attach your own to:
  - *Content Repurposing:* `Telegram Alert` (Telegram credential).
  - *WordPress Blog Writing Agent:* `Push a message`, `Push a message1`, `Push a message2` (Pushover credential).
  - *Google Maps Scraper No API:* `Add to Sheet (or whatever you want!)` (Google Sheets OAuth2).
- **Tokens sent in headers instead of n8n credentials** — the Apify token (`YOUR_APIFY_API_TOKEN`), Cloudflare API token (`YOUR_CLOUDFLARE_API_TOKEN`), ImgBB key and Telegram chat ID live in node fields, not in credential blocks. Replace them in the nodes listed in the checklist.
- **Authentication types are preserved** — where the original node used OAuth2 (e.g. Airtable in Support Ticket System, Slack OAuth2 in Lead Capture) or a generic credential (HTTP Basic Auth for WordPress, HTTP Query Auth for SerpApi), the node still expects that same credential type.
- **Cloudflare API credential** — Content Repurposing uses Cloudflare's predefined credential type on its four image-generation HTTP nodes; Generalized Instagram Refinement calls Workers AI with a literal `Authorization: Bearer YOUR_CLOUDFLARE_API_TOKEN` header.
- **Google Gemini** — Support Ticket System's fallback model is exported with the `googlePalmApi` credential type. In your n8n version, create/select the matching **Google Gemini(PaLM) API** credential.

> 🔐 Never paste real keys into workflow JSON files that you share or commit. Keep secrets in n8n credentials only — the repository's [`.gitignore`](../.gitignore) also blocks common secret file names.

---

## 🧪 Test safely before activating

1. **Open the workflow** and make sure it is **Inactive** (toggle in the top-right).
2. **Run it once by hand** — use the Manual Trigger where the workflow has one, or click **Test workflow** / **Execute workflow** in the editor (for webhook workflows, click **Listen for Test Event** and send one request to the *test* webhook URL).
3. **Check each branch** — not just the happy path. Error outputs (Gmail fallback, out-of-stock alert, dead-letter path, Pushover failures) are worth one test each.
4. **Verify side effects** — rows in sheets/tables, messages in test Slack channels, files in Drive, drafts in Airtable.
5. **Activate** the workflow. Production webhook URLs (`/webhook/...`) and schedules become live. For webhook-only workflows, copy the production URL shown in the Webhook node into the sending service.

**Tips**

- Point notifications at a private test channel or your own inbox first.
- For Google Sheets nodes, make sure header rows match the mapped column names exactly (case and spaces matter — e.g. `Content ID ` and `Script Link ` include a trailing space in the original mappings).
- For AI nodes, model selectors (`gpt-4o`, `claude-sonnet-5`, `gpt-5-mini`, etc.) were kept from the original export. If your API key does not have access to one, pick an available model from the dropdown.
- Keep an eye on API costs — image generation, LLM calls and Apify actors are billed by usage.

---

## 🍳 Workflow recipes

### 🎯 Lead Generation

<details open>
<summary><b>AI Lead Outreach Agent</b> — scheduled cold outreach writer</summary>

1. **Connect:** Airtable Personal Access Token, OpenAI, SMTP.
2. **Replace:** `YOUR_AIRTABLE_BASE_ID`, `YOUR_AIRTABLE_LEADS_TABLE_ID`.
3. **Personalise:** open `Set: Owner Profile & Service Pitch` and edit `owner_name`, `owner_bio`, `service_being_pitched`, `how_i_help`, `portfolio_or_proof`, `tone`, `cta`, `sender_email`, `sender_name`, `signature`, `opt_out_line`.
4. **Airtable leads table:** needs fields `Status`, `Email`, `Company Name for Emails` (or `Company`), `myResearch`, plus any other columns your prompt references (industry, keywords, technologies, SEO description).
5. **Test:** create one test lead with `Status = Ready` and your own email address, run the Manual Test Trigger, check the generated email, then confirm the row flips to `Sent`.
6. **Schedule:** 09:00, 14:00 and 18:00 (instance timezone) via `Schedule: Outreach Times`.

Output parser returns `{ subject, email_text }`; the SMTP node sends the email and the Airtable update sets `Status = Sent`.
</details>

<details>
<summary><b>Lead Capture Assignment</b> — validate, dedupe and route form leads</summary>

1. **Connect:** Google Sheets OAuth2, Anthropic, Slack OAuth2.
2. **Replace:** `YOUR_VALID_LEADS_SHEET_ID`, `YOUR_DUPLICATE_LEADS_SHEET_ID`, `YOUR_INVALID_LEADS_SHEET_ID`, `YOUR_SLACK_LEADS_CHANNEL_ID`, `YOUR_SLACK_INVALID_LEADS_CHANNEL_ID`.
3. **Sheets:** tab `Sheet1` in each spreadsheet. Columns: `Name`, `Email`, `Phone`, `Message`, `Received At` (+ `Reason` on the invalid sheet).
4. **Send a test lead** to `POST /webhook/lead-capture` (activate the workflow first, or use the test URL) with JSON body `{ "name": "...", "email": "...", "phone": "...", "message": "..." }` — `project_details` is also accepted as the message.
5. **Rules:** name ≥ 2 characters, valid email format, phone with 7–15 digits. A lead is a duplicate only when **both** the email and the normalised message already exist in the valid-leads sheet.

Valid leads are saved, then Claude writes a short Slack alert; invalid leads go to the invalid sheet and invalid-leads channel; duplicates go to the duplicate sheet and are skipped.
</details>

<details>
<summary><b>LinkedIn Enrichment Agent</b> — webhook / chat agent with Apify tools</summary>

1. **Connect:** Google Sheets OAuth2, Groq.
2. **Replace:** `YOUR_SPREADSHEET_ID`, `YOUR_APIFY_API_TOKEN` (three tool nodes: `Email By name or company Domain`, `Profile lookup by LinkedIn URL`, `Email from a LinkedIn handle`). Keep the leading `=` on the `Profile lookup by LinkedIn URL` header value.
3. **Sheet:** tab `Sheet1` with columns `Email`, `Hunter Output`, `Phone`, `User Message`, `AI Output`.
4. **Test in the chat panel** ("When chat message received") with a message such as *"Find the email for Jane Doe at example.com"*, or send a `POST /webhook/linkedin-enrichment` request with `{ "message": "...", "sessionid": "test-1" }`.
5. **Known quirk:** `If1` compares `Input trigger` to `"true"`, so the `Respond to Webhook` branch is never taken. Change the comparison value to `webhook` if you want synchronous webhook responses (the chat trigger still works in the editor).

Tools used: Groq `openai/gpt-oss-120b`, Apify actors `pnda~email-finder` and `reapx~linkedin-profile-scraper`, buffer memory keyed by session ID. Rows are appended only when the agent returns `should_save: true`.
</details>

<details>
<summary><b>Google Maps Scraper No API</b> — manual HTML scraper, no API key</summary>

1. **Connect:** Google Sheets OAuth2 on `Add to Sheet (or whatever you want!)`.
2. **Replace:** `YOUR_SPREADSHEET_ID`; output tab `emails` with column `emails`.
3. **Edit the search:** in `Scrape Google Maps` change `https://www.google.com/maps/search/dentists` to your own query (e.g. `plumbers+in+yourcity`).
4. **Run:** click **Test workflow**. It fetches the Maps page, extracts external website URLs, skips Google/schema links, visits up to 10 sites (`Limit`), extracts emails with a regex, removes duplicates and appends them to the sheet.

No paid scraping API is used. Google may serve different HTML or a consent/CAPTCHA page depending on region and rate; if you get no results, the page markup may have changed. Make sure your use complies with Google's terms and applicable privacy/anti-spam laws.
</details>

### 🎬 Content & Social

<details open>
<summary><b>Content Repurposing Workflow</b> — one blog post → four platform drafts</summary>

1. **Connect:** Anthropic, Airtable OAuth2, Cloudflare API (predefined credential on the four image nodes), Telegram (attach to `Telegram Alert`).
2. **Replace:** `YOUR_AIRTABLE_BASE_ID`, `YOUR_AIRTABLE_INSTAGRAM_TABLE_ID`, `YOUR_AIRTABLE_FACEBOOK_TABLE_ID`, `YOUR_AIRTABLE_X_TABLE_ID`, `YOUR_AIRTABLE_LINKEDIN_TABLE_ID`, `YOUR_CLOUDFLARE_ACCOUNT_ID` (×4), `YOUR_IMGBB_API_KEY` (×4), `YOUR_TELEGRAM_CHAT_ID`.
3. **RSS:** update `Read RSS` from `https://your-blog.example.com/feed/` to your blog's feed.
4. **Airtable:** each of the four tables needs fields `Title`, `Post Content`, `Hashtags`, `Image Prompt`, `Image URL`, `Blog URL`.
5. **Run manually** with a recent post on your feed.

Each platform lane runs in parallel: Claude writer → structured format → Cloudflare Workers AI image (`@cf/bytedance/stable-diffusion-xl-lightning`, 1024×768) → ImgBB upload → Airtable draft → Telegram alert per saved post.
</details>

<details>
<summary><b>Generalized Instagram Refinement Agent to Google Sheets</b> — analyze inspiration, generate original prompts + images</summary>

1. **Connect:** Google Sheets OAuth2, OpenAI.
2. **Replace:** `YOUR_SOURCE_SPREADSHEET_ID`, `YOUR_OUTPUT_SPREADSHEET_ID`, `YOUR_CLOUDFLARE_ACCOUNT_ID`, `YOUR_CLOUDFLARE_API_TOKEN`.
3. **Tabs:** source `Posts` (needs `id`/`post_id` and `displayUrl`/`display_url` — the Instagram Post Scraper produces compatible columns), output `Refined_Ideas`. Update the tab names in both `Set: Editable Configuration` and the three Google Sheets nodes if you rename them.
4. **Configure** `Set: Editable Configuration`: `batch_limit` (default 5), `openai_model` (`gpt-4o`), `temperature`, `brand_system_message`, `brand_guidelines` (both empty — add your brand voice), `prompt_separator` (`---SLIDE---`).
5. **Test:** run the Manual Test Trigger with a few rows in `Posts` and check `Refined_Ideas`.

Per post: it tries to skip IDs that are already refined, downloads the image, calls OpenAI vision (`Analyze image`) to write a refined generation prompt, generates a new image through Cloudflare FLUX.1 [schnell] (the HTTP node named `OpenAI: Refine Instagram Idea from Image`), then upserts a normalised row with `Status = Ready for Image Generation` (or `Needs Review - Missing Prompt`) and `Notes` containing `Prompts:` / `Alt Texts:` / `Source Caption:` blocks ready for the publisher.

> **Dedupe quirk:** as exported, `Google Sheets: Read Existing Refined Ideas` points at the source `Posts` tab and the dedupe code only counts `source_post_id` / `Source Post ID` columns, which the scraper doesn't produce — so already-refined posts are not actually skipped. See the [dedupe quirk note](credential-checklist.md#6-generalized-instagram-refinement-agent-to-google-sheets) for the one-line fix.

Schedule: daily at 10:00 (instance timezone) — the original node included a timezone suffix, which was removed during sanitization.
</details>

<details>
<summary><b>Instagram Post Scraper</b> — Apify → Google Sheets inspiration feed</summary>

1. **Connect:** Google Sheets OAuth2.
2. **Replace:** `YOUR_SPREADSHEET_ID`, `YOUR_APIFY_API_TOKEN`.
3. **Profiles:** edit `Edit Fields` → `Page Link` array; replace the two `example_profile_*` URLs with the profiles you want to monitor.
4. **Sheet:** tab `Posts` with columns `id`, `shortCode`, `caption`, `hashtags`, `url`, `dimensionsHeight`, `dimensionsWidth`, `displayUrl`, `alt`, `timestamp`, `ownerUsername` (upsert on `id`).
5. **Test:** run the Manual Test Trigger. The Apify actor `apify~instagram-scraper` runs synchronously with `resultsLimit: 3` per profile and `resultsType: posts`; only posts with `type = Image` are kept.

Schedule: every 2 days at 07:00 (instance timezone). If Google Sheets complains about a missing column after import, inspect the `dimensionsHeight` column mapping in `Append or update row in sheet`.
</details>

<details>
<summary><b>Instagram Video Publisher Workflow</b> — publish single images, carousels and Reels from Google Sheets</summary>

1. **Connect:** Google Sheets OAuth2, Facebook Graph API, OpenAI, Cloudinary (`n8n-nodes-cloudinary` community node).
2. **Replace:** `YOUR_SPREADSHEET_ID` (×5), `YOUR_IG_BUSINESS_ACCOUNT_ID` (×9 container/publish nodes). The `Get Permalink` nodes intentionally use the container/media ID from the previous step.
3. **Sheet:** `Sheet1` with the queue headers described in its two sticky notes (Content ID, Idea Title, Content Type, Target Audience, Key Message, Keywords, Content Pillars, Author/Assignee, Reviewer, Draft Link, Assets Link, Due Date, Publish Date, Target Metrics, Campaign, Priority, Tags, Status, Notes).
4. **Image lane (single or 3-slide carousel):** set `Status = Ready` on a row. `Set: Parse Sheet Row` picks carousel mode when `Content Type` (or `Content ID`) contains `carousel`, otherwise single post. `Notes` should contain:
   ```text
   Prompts:
   slide 1 prompt
   ---SLIDE---
   slide 2 prompt
   ---SLIDE---
   slide 3 prompt

   Alt Texts:
   slide 1 alt text
   ---SLIDE---
   alt 2
   ---SLIDE---
   alt 3

   Source Caption:
   caption text
   ```
   Missing `Source Caption` falls back to `Key Message` / `Idea Title`; `Tags` or `Keywords` are appended as hashtags. OpenAI generates the image(s) (`gpt-image-1-mini`), Cloudinary hosts them, and the Facebook Graph API creates the container(s), waits, publishes and fetches the permalink.
5. **Reel lane:** upload your `.mp4` to Cloudinary and paste the public HTTPS URL into `Assets Link`, set `Content Type` to Video/Reel and set the row's `Status` to whatever the `Get Ready Video Row` filter expects (see below). The workflow creates a `REELS` container, waits 300 seconds, checks container status, publishes and gets the permalink.
6. **Status filter quirk:** in this export both `Get Ready Row` and `Get Ready Video Row` filter `Status = Ready`, while the sticky note calls the video status `Ready Video`. Pick one convention and update the lookup filter in `Google Sheets: Get Ready Video Row` if needed.
7. **Schedules:** two Schedule Trigger nodes run the image lane (`Get Ready Row`, exported at 07:00) and the Reel lane (`Get Ready Video Row`, exported at 08:00). Check both rules and align them with your instance timezone.

What gets written back to the row (matched on `Content ID`):
- **Single:** `Status = Posted`, `Assets Link` (Cloudinary image URL), `Publish Date` and `row_number`. The Graph API media ID/permalink is fetched by `IG Single: Get Permalink` but is not stored in the sheet.
- **Carousel:** `Status = Posted`, `Assets Link` (three Cloudinary URLs joined with ` - `), `Draft Link` (the permalink), `Publish Date` and `row_number`. Media IDs are not stored.
- **Reel:** `Status = Posted`, `Post Format` (`video`), `Caption`, `Hashtags`, `Assets Link` (video URL), `Draft Link` / `Instagram URL` (permalink), `IG Creation ID`, `IG Media ID`, `Publish Date`, `Posted At` and `row_number`.

The sticky note's "Output headers" list is broader than what the single and carousel update nodes actually map — add the missing fields if you want them recorded. Images/videos must be publicly reachable by Meta, and your Instagram account must be a Business/Creator account linked to a Facebook Page.
</details>

<details>
<summary><b>WordPress Blog Writing Agent</b> — research → write → publish draft with featured image</summary>

1. **Connect:** Google Sheets OAuth2, OpenAI, **HTTP Query Auth** (SerpApi key; query parameter name `api_key`), **HTTP Basic Auth** (WordPress username + Application Password), Pushover (attach to all three `Push a message*` nodes — their message/title fields are empty in this export, so configure the texts you want or remove the nodes).
2. **Replace:** `YOUR_SPREADSHEET_ID`; replace `your-blog.example.com` in `HTTP Request` (media upload) and `HTTP Request1` (post create) with your WordPress domain.
3. **Sheet:** `Sheet1` headers read by the first Code node: `Topic`, `Primary Keyword`, `Status` (`Ready`), and optionally `Secondary Keywords`, `Search Intent`, `Target Audience`, `Tone / Style`, `Word Count`, `Blog Type`, `Internal Links`, `Publish Date`, `Category`, `SEO Title`, `Meta Description`, `Slug`, `Tags`, `Featured Image Prompt`, `Featured Image ID`.
4. **Review sample copy:** the `Content-Disposition` header uses the filename `new-ai-models-october-2026.png` and `HTTP Request1` sets the fixed excerpt `"Every major AI model released in October 2026 in one place."` — change both or make them dynamic.
5. **Test** with one `Status = Ready` row.

Flow: daily at 09:00 → picks the first valid Ready row (otherwise Pushover alert) → SerpApi Google search → research summary (news, top pages, People Also Ask, related searches) → `gpt-4o` writer with structured output → `gpt-image-1-mini` featured image → upload media to WordPress → create draft post → update the sheet (`Status = Done`, `Publish Date`, `Final Content`, `WP Post ID`, `Draft URL`, `Created At`, `Featured Image ID`, `Featured Image Prompt`) → Pushover success alert.
</details>

<details>
<summary><b>Script Generation Agent</b> — topic → POV short-video script → Google Doc</summary>

1. **Connect:** Google Sheets OAuth2, Google Docs OAuth2, OpenAI, Pushover.
2. **Replace:** `YOUR_SPREADSHEET_ID`.
3. **Sheet:** `Sheet1` with `Title`, `Word` (target word count), `Status` (`Ready`) and `Script Link ` (mapping includes a trailing space).
4. **Options:** change `folderId: "default"` on `Create a document` if you want scripts in a specific Drive folder; adjust the model or the system prompt if you want a different tone.
5. **Test** with one Ready row.

Daily at 06:00 → reads all rows where `Status = Ready` (the `Limit` node has no cap configured in the export) → `gpt-5-mini` agent writes the POV script for the requested word count → creates a Google Doc titled with the topic → inserts the script → updates the row (`Status = Done`, `Script Link `) → Pushover priority-1 notification.
</details>

### ⚙️ Customer Operations

<details open>
<summary><b>Abandoned Cart Recovery</b> — 79-node recovery state machine with audit trail</summary>

1. **Connect:** Gmail OAuth2 (three customer emails + owner alert), SMTP (three fallback senders).
2. **Create four n8n Data Tables** (Data tables → Create) and replace the placeholders with their IDs:
   - `YOUR_DATA_TABLE_CART_STATE_V2_ID` — cart status records.
   - `YOUR_DATA_TABLE_MOCK_ORDERS_V2_ID` — paid orders.
   - `YOUR_DATA_TABLE_MOCK_INVENTORY_V2_ID` — stock per SKU.
   - `YOUR_DATA_TABLE_AUDIT_LOG_ID` — audit trail.
   Column lists are in the [credential checklist](credential-checklist.md#11-abandoned-cart-recovery).
3. **Seed inventory:** add rows with `sku` and `stock` (and optional product name) to the inventory table. Add a few paid orders to the orders table if you want to test the "already paid" path.
4. **Replace emails and copy:** `you@example.com` (SMTP fallback From), `owner@example.com` (out-of-stock alert), `Example Store` (brand copy), and `SAVE10` (the coupon code — create a matching coupon in your store or change the code).
5. **Set production timings:** `Wait Before Follow-up` uses `wait_minutes` from the payload (default 60; `test_wait_minutes` 1–60 shortens it for a test). `Wait Until 4-Hour Follow-up` is **2 minutes** and `Wait Until 24-Hour Offer` is **3 minutes** in this export — change them to **3 hours** and **20 hours** to get the 1 h → 4 h → 24 h cadence.
6. **Test:** activate (or use test URLs) and POST a cart event to `/webhook/product-abandoned`:

   ```json
   {
     "cart_id": "test-cart-001",
     "visitor_id": "visitor-001",
     "email": "customer@example.com",
     "marketing_consent": true,
     "viewed_at": "2026-01-01T10:00:00Z",
     "test_wait_minutes": 1,
     "items": [
       { "product_sku": "SKU-1", "product_name": "Sample Product", "price": 49.9, "quantity": 1, "product_url": "https://shop.example.com/sku-1" }
     ]
   }
   ```

   Then send a paid order to `/webhook/product-order-paid` with `{ "order_id": "ORD-1", "email": "customer@example.com", "product_sku": "SKU-1", "amount": 49.9 }` while a wait is in progress. At the next payment check the branch should audit the recovery, mark the cart `recovered`, and skip the remaining follow-ups. (The Order Paid branch itself writes only to the orders table — not to the audit log.)

**Lifecycle:** `pending` → `reminded` → `value_add_sent` → `discount_sent` (or `recovered` / `email_failed` + `manual_review`). Gmail retries 3 times before falling back to SMTP; if both fail the sequence stops, the audit log records the failure, and the cart is flagged for manual review. Invalid payloads and duplicate `cart_id`s are audit-logged and stopped. The paid-order webhook branch is not written to the audit log (as noted in the workflow's sticky notes).
</details>

<details>
<summary><b>Support Ticket System</b> — redact → dedupe → classify → route → audit</summary>

1. **Connect:** Airtable OAuth2 (6 nodes), HubSpot OAuth2, OpenAI, Google Gemini (PaLM) credential, Slack OAuth2 (5 nodes).
2. **Replace:** `YOUR_AIRTABLE_BASE_ID`, `YOUR_AIRTABLE_TICKETS_TABLE_ID`, `YOUR_AIRTABLE_AUDIT_LOG_TABLE_ID`, `YOUR_AIRTABLE_DEAD_LETTER_TABLE_ID`, `YOUR_SLACK_BILLING_TEAM_CHANNEL_ID`, `YOUR_SLACK_TECHNICAL_TEAM_CHANNEL_ID`, `YOUR_SLACK_GENERAL_TEAM_CHANNEL_ID`, `YOUR_SLACK_TRIAGE_CHANNEL_ID`.
3. **Airtable fields:** see the checklist for ticket, audit log and dead-letter columns.
4. **HubSpot:** `Find Customer` searches by `email` and requests `email`, `customer_tier`, `account_history`, `lifecyclestage` — adjust to your portal's property names.
5. **Cost table:** update `PRICE` in `Build Ticket` to current per-1M-token pricing.
6. **Test:** activate and POST to `/webhook/support-ticket-system` with `{ "from": "customer@example.com", "from_name": "Test User", "subject": "Refund request", "body": "..." }`.

Flow: `Redact` strips tokens, emails, cards, bank/ID numbers, phones, addresses, names and more → `Build Fingerprint` / `Check Duplicate` compares against open/duplicate tickets → HubSpot tier + history merged → `gpt-4o-mini` classifies (with `gemini-2.5-flash` as fallback when both models are attached in order and `needsFallback` is on) → ticket + audit rows created → `Switch` routes to Billing / Technical / General Slack → duplicates are logged and noted in General; classification failures are saved to the dead-letter table and announced in the triage channel.
</details>

<details>
<summary><b>Monthly Billing — Supabase to PDF Invoice via Gotenberg</b> — monthly invoice batch</summary>

1. **Connect:** Postgres (5 nodes — Supabase, SSL), Google Drive OAuth2 (5 nodes), Gmail OAuth2, and HTTP Basic Auth for Gotenberg — the node is preconfigured for Basic Auth, so select a credential if your server requires auth or switch Authentication to None if it doesn't.
2. **Replace:** the Gotenberg URL in `HTML to PDF (Gotenberg)` (`https://gotenberg.example.com/forms/chromium/convert/html`) with your server; the Gmail recipient `owner@example.com` in `Send Invoice via Gmail` with the recipient you want (or an expression from your data).
3. **Check your database schema** against the SQL: `public.clients` (`client_id`, `client_name`, `company_name`, `billing_email`, `currency`, `tax_percentage`), `public.billing_records` (`id`, `client_id`, `billing_month`, `invoice_status`, `processing_started_at`, `invoice_number`, `invoice_total`, `sent_date`, `drive_file_id`, `drive_file_url`) and `public.billing_line_items` (`id`, `billing_record_id`, `description`, `quantity`, `unit_price`).
4. **Drive folder:** `Workflow Config` sets `invoicesRootFolderId: root`; Year and Month folders are created under **My Drive**.
5. **Attachments:** the Gmail body says the invoice *"is attached"*, but the exported Gmail node has no attachment configured. Add the PDF binary field `data` under the Gmail node's **Attachments** option if you want the PDF attached; otherwise the email only includes the Drive link.
6. **Test with the Manual Test Trigger and one test row** for the current month in `billing_records` (status `pending`), plus line items and a client with `billing_email`.

Flow: claim up to 500 eligible pending records for the current month → loop per record → fetch line items → validate (`billing_email` present, valid line items, `YYYY-MM` month) → invalid rows get `billing_email_missing` / `invalid_line_items` → build HTML → Gotenberg renders the PDF → Drive Year/Month folder lookup/create → upload PDF → Gmail sends the email (Drive link in body; add the binary attachment as noted above) → record updated to `sent` with invoice number, total, sent date and Drive link. Schedule: 09:00 on the 1st of each month (`0 9 1 * *`).
</details>

<details>
<summary><b>Weekly Sales Summary</b> — Monday Slack digest from a sheet</summary>

1. **Connect:** Google Sheets OAuth2, Anthropic, Slack OAuth2.
2. **Replace:** `YOUR_SPREADSHEET_ID`, `YOUR_SLACK_WEEKLY_SALES_SUMMARY_CHANNEL_ID`.
3. **Sheet:** `Sheet1` with columns `Order ID`, `Order Date`, `Product`, `Quantity`, `Amount`. Dates must parse cleanly (ISO 8601 works); orders can span multiple rows and are grouped by `Order ID` in the prompt.
4. **Test:** run once manually; the agent computes revenue, unique orders, average order value and top product and returns a Slack-ready summary. The workflow posts it to Slack.

Schedule: every Monday at 08:00 (instance timezone). The Claude model selector is `claude-sonnet-5` — pick a model available to your Anthropic key.
</details>

### 🤖 AI Assistants

<details>
<summary><b>Perplexity Agent</b> — research assistant with web search, memory and response styles</summary>

1. **Connect:** Anthropic (`Anthropic Chat Model`), SerpApi (`SerpApi` and `Google_news` tool nodes).
2. **Replace:** nothing — review the webhook path `perplexity-agent` and the Claude model selector.
3. **Call it** (after activation) with a POST to `/webhook/perplexity-agent`:

   ```json
   { "question": "What changed in AI this week?", "user_id": "demo-user", "type": "Brief" }
   ```

   `type` controls response style: `Brief`, `Detailed`, `Bullet`, or `Simple` / `ELI5` (anything unknown falls back to Brief).
4. **Behaviour:** the code node accepts `question` (or `questionn`) and `user_id`; missing question returns HTTP 400 with `Please enter a question to continue.` Otherwise the agent plans with the Think tool, searches Google News and Google (SerpApi) up to three times, uses the Calculator when needed, keeps the last 10 messages per `user_id`, and returns an answer ending with a **Sources** section.
</details>

<details>
<summary><b>Retell Voice Agent</b> — transcript → name + summary → Sheets + Slack</summary>

1. **Connect:** OpenAI, Google Sheets OAuth2, Slack API (bot token credential, exported as `slackApi`).
2. **Replace:** `YOUR_SPREADSHEET_ID`, `YOUR_SLACK_CALL_SUMMARY_CHANNEL_ID`.
3. **Sheet:** tab `Sheet1` with `Name` and `Call Summary`; rows are appended or updated by `Name`.
4. **Point Retell at it:** activate the workflow and add `/webhook/retell-agent` to your Retell agent's post-call webhook settings. The payload must include `call.transcript` under `body` (the standard `call_analyzed` webhook shape).
5. **Output:** `gpt-5-mini` returns `{ user_name, call_summary }` — the caller's name only if stated, otherwise an empty string, and a 2–4 sentence summary covering reason, request, what the agent said and anything unresolved. The summary is written to Sheets and posted to Slack.

There is no Respond to Webhook node; n8n returns its default acknowledgement to Retell.
</details>

### 🛡️ Reliability

<details>
<summary><b>Global Error Notifier — Pushover</b> — alert on any workflow failure</summary>

1. **Connect:** Pushover API credential on `Pushover: Send Alert` (application token + user key in the credential).
2. **Replace:** `YOUR_PUSHOVER_USER_KEY` in the Pushover node (`userKey`), and `your-n8n.example.com` in `Format Notification` with your n8n base URL (only used when n8n doesn't provide an execution URL).
3. **Make it global:** in n8n go to **Settings → Workflows → Error Workflow** (wording varies slightly by version) and select this workflow.
4. **Test:** trigger a deliberate failure in a disposable workflow that uses this error workflow, or run the Error Trigger manually in the editor if your version supports it.

The formatter builds a title like `❌ FAILED: <workflow>` and a message with workflow name + ID, failed node, error message, description, trigger mode, UTC timestamp and execution number, plus a link to the execution. **Priority note:** the Pushover node is exported with `priority: 2` (Emergency) while the formatter emits `priority: 1` (not wired to the node). Change the node's priority to `1` (High) or `0` if you don't want emergency retries.
</details>

---

## 🛠️ Troubleshooting

| Symptom | Likely cause & fix |
|---|---|
| Node shows *Credential not set* | Open the node → select or create a credential. See [credential-checklist.md](credential-checklist.md). |
| `Could not find sheet …` / tab errors | Tab names in the repo are `Sheet1`, `Posts`, `emails`, `Refined_Ideas`. Rename your tabs or reselect them in the node. |
| Google Sheets row not updated / header errors | Check header spelling and spacing (`Content ID `, `Script Link `, `dimensionsHeight`, `Word Count`, …). |
| Airtable `Table not found` / `Invalid field` | Replace base/table IDs and match field names to your tables. |
| Schedule didn't run | Workflow must be **Active**; check the trigger hour in the node and your n8n instance timezone. |
| Webhook 404 | Use the **production** URL (`/webhook/<path>`) with the workflow active, or the **test** URL (`/webhook-test/<path>`) while listening for a test event. |
| Expression evaluates to `undefined` | A previous node returned different fields — open the last node's output and compare field names (capitalisation and trailing spaces matter). |
| Facebook Graph API 400 / 403 | Check `YOUR_IG_BUSINESS_ACCOUNT_ID`, token scopes (`instagram_basic`, `instagram_content_publish`, `pages_show_list` etc.), that the IG account is Business/Creator and linked to a Page, and that Cloudinary/ImgBB URLs are public HTTPS. |
| Reel or carousel fails during publish | Container processing needs time (60–90 s for images, 300 s for video in this workflow). Very large videos may need a longer wait or a status check. |
| Cloudflare 401 / 403 | Verify `YOUR_CLOUDFLARE_ACCOUNT_ID` and API token, and that Workers AI is enabled with access to the model. |
| Apify 401 / 402 / 404 | Check `YOUR_APIFY_API_TOKEN`, that the actor is accessible on your plan, and that you have remaining credits. |
| Gmail / SMTP failures | Reconnect OAuth2; for SMTP use host, port, user and password/app-password from your provider, and a From address that provider allows. |
| Gotenberg returns 401 or non-PDF | Point the node at your Gotenberg server; if it requires auth, set the HTTP Basic Auth credential (or switch Authentication to None if it doesn't); keep the multipart form field name `files` (it sends the `htmlFile` binary from the previous node). |
| Postgres `relation "public.billing_records" does not exist` | Your schema differs — align table/column names or edit the SQL in the five Postgres nodes. |
| Pushover 400 `user identifier is missing` | Provide a user key (in the credential and/or `YOUR_PUSHOVER_USER_KEY`) and a valid application API token in the Pushover credential. |
| Gemini node error | Select the Google Gemini(PaLM) API credential type expected by your n8n version; fallback only triggers when both models are attached in order. |
| Claude / OpenAI model not found | The export references specific models (e.g. `claude-sonnet-5`, `gpt-5-mini`). Pick a model available to your key from the dropdown. |

---

## 🔐 Security & compliance checklist

- [ ] Keep credentials in n8n only; never commit real keys, raw exports or exported credentials to git.
- [ ] Use least-privilege API keys / tokens (scoped Airtable tokens, restricted Slack apps, test-mode keys where possible).
- [ ] Review outbound workflows for consent and anti-spam compliance (cold outreach, abandoned-cart emails, scraped emails and ticket processing can be regulated).
- [ ] Respect third-party terms of service (Google Maps, Instagram/Apify scraping, LinkedIn data, email providers, WordPress).
- [ ] Sanitize or restrict what you send to AI models where personal data is involved — the Support Ticket System includes a redaction layer, but you are responsible for your own data-processing obligations.
- [ ] Rotate any key that was ever pasted into a shared workflow JSON.

---

Back to the [README](../README.md) · [Credential checklist](credential-checklist.md) · [Sanitization notes](sanitization-notes.md)
