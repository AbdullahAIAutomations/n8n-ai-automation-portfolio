# 🔑 Credential & Placeholder Checklist

Every workflow imports **inactive** and with **no credentials attached**. Use this page as a tick-list for each workflow: connect the credentials, replace the `YOUR_*` placeholders, then review the example values (emails, domains and sample copy) before you switch it on.

> **Why are credentials gone?** See [sanitization-notes.md](sanitization-notes.md). All 112 credential blocks were stripped from the exports, and all account-specific IDs, tokens and resource selectors were replaced with placeholders.

---

## 🧭 Placeholder glossary (34 unique `YOUR_*` values)

### Airtable

| Placeholder | What it is | Used in |
|---|---|---|
| `YOUR_AIRTABLE_BASE_ID` | Base ID (`app…`, from the base URL) | AI Lead Outreach, Content Repurposing, Support Ticket System |
| `YOUR_AIRTABLE_LEADS_TABLE_ID` | Leads table (`tbl…`) | AI Lead Outreach |
| `YOUR_AIRTABLE_INSTAGRAM_TABLE_ID` | Instagram drafts table | Content Repurposing |
| `YOUR_AIRTABLE_FACEBOOK_TABLE_ID` | Facebook drafts table | Content Repurposing |
| `YOUR_AIRTABLE_X_TABLE_ID` | X drafts table | Content Repurposing |
| `YOUR_AIRTABLE_LINKEDIN_TABLE_ID` | LinkedIn drafts table | Content Repurposing |
| `YOUR_AIRTABLE_TICKETS_TABLE_ID` | Support tickets table | Support Ticket System |
| `YOUR_AIRTABLE_AUDIT_LOG_TABLE_ID` | Ticket audit log table | Support Ticket System |
| `YOUR_AIRTABLE_DEAD_LETTER_TABLE_ID` | Failed-classification dead-letter table | Support Ticket System |

### Google Sheets

| Placeholder | What it is | Used in |
|---|---|---|
| `YOUR_VALID_LEADS_SHEET_ID` | Spreadsheet for valid leads (read + write) | Lead Capture Assignment |
| `YOUR_DUPLICATE_LEADS_SHEET_ID` | Spreadsheet for duplicate leads | Lead Capture Assignment |
| `YOUR_INVALID_LEADS_SHEET_ID` | Spreadsheet for invalid leads | Lead Capture Assignment |
| `YOUR_SPREADSHEET_ID` | Main working spreadsheet | LinkedIn Enrichment, Google Maps Scraper, Instagram Post Scraper, Instagram Video Publisher, WordPress Blog Writing, Script Generation, Weekly Sales Summary, Retell Voice Agent |
| `YOUR_SOURCE_SPREADSHEET_ID` | Spreadsheet with scraped Instagram posts (read) | Generalized Instagram Refinement Agent |
| `YOUR_OUTPUT_SPREADSHEET_ID` | Spreadsheet for refined ideas (upsert) | Generalized Instagram Refinement Agent |

### Slack

| Placeholder | What it is | Used in |
|---|---|---|
| `YOUR_SLACK_LEADS_CHANNEL_ID` | Channel for new-lead alerts | Lead Capture Assignment |
| `YOUR_SLACK_INVALID_LEADS_CHANNEL_ID` | Channel for invalid-lead alerts | Lead Capture Assignment |
| `YOUR_SLACK_BILLING_TEAM_CHANNEL_ID` | Billing tickets | Support Ticket System |
| `YOUR_SLACK_TECHNICAL_TEAM_CHANNEL_ID` | Technical tickets | Support Ticket System |
| `YOUR_SLACK_GENERAL_TEAM_CHANNEL_ID` | General tickets + duplicate notices | Support Ticket System |
| `YOUR_SLACK_TRIAGE_CHANNEL_ID` | Manual-triage alerts when AI classification fails | Support Ticket System |
| `YOUR_SLACK_WEEKLY_SALES_SUMMARY_CHANNEL_ID` | Weekly summary channel | Weekly Sales Summary |
| `YOUR_SLACK_CALL_SUMMARY_CHANNEL_ID` | Call summaries channel | Retell Voice Agent |

### n8n Data Tables

| Placeholder | What it is | Used in |
|---|---|---|
| `YOUR_DATA_TABLE_CART_STATE_V2_ID` | Cart state / status table | Abandoned Cart Recovery |
| `YOUR_DATA_TABLE_MOCK_ORDERS_V2_ID` | Paid orders table | Abandoned Cart Recovery |
| `YOUR_DATA_TABLE_MOCK_INVENTORY_V2_ID` | Inventory / stock table | Abandoned Cart Recovery |
| `YOUR_DATA_TABLE_AUDIT_LOG_ID` | Audit trail table | Abandoned Cart Recovery |

### API keys, tokens & account IDs

| Placeholder | What it is | Used in |
|---|---|---|
| `YOUR_APIFY_API_TOKEN` | Apify API token (sent as `Authorization: Bearer …`) | LinkedIn Enrichment (3 tool nodes), Instagram Post Scraper |
| `YOUR_CLOUDFLARE_ACCOUNT_ID` | Cloudflare account ID (Workers AI URL path) | Content Repurposing (×4), Generalized Instagram Refinement (×1) |
| `YOUR_CLOUDFLARE_API_TOKEN` | Cloudflare API token (Workers AI `Authorization` header) | Generalized Instagram Refinement |
| `YOUR_IMGBB_API_KEY` | ImgBB API key (`key` query parameter) | Content Repurposing (×4) |
| `YOUR_TELEGRAM_CHAT_ID` | Telegram chat ID that receives the review alert | Content Repurposing |
| `YOUR_PUSHOVER_USER_KEY` | Pushover **user key** (not the app API token) | Global Error Notifier |
| `YOUR_IG_BUSINESS_ACCOUNT_ID` | Instagram Business Account ID used in Graph API node paths | Instagram Video Publisher (×9 container/publish nodes) |

### Where to find each value quickly

- **Airtable base ID** — open the base; the URL is `airtable.com/appXXXXXXXXXXXXXX/tblYYYYYYYYYYYYYY/…`. Base ID starts with `app`, table ID with `tbl`.
- **Google spreadsheet ID** — the long string between `/d/` and `/edit` in the sheet URL.
- **Google Sheets tab names** — this repo uses `Sheet1`, `Posts`, `emails` and `Refined_Ideas`. Either rename your tabs to match or reselect the tab in each Google Sheets node.
- **Slack channel ID** — open the channel → *About* → scroll to the bottom (or copy the channel link; IDs start with `C`).
- **n8n Data Table ID** — open the data table in n8n and copy the ID from the node's table selector (or its URL).
- **Telegram chat ID** — message a bot such as `@userinfobot`, or read `chat.id` from `getUpdates`.
- **Pushover user key** — Pushover dashboard → your user key. The **Pushover API credential** holds your application token.
- **Cloudflare account ID** — Cloudflare dashboard → Workers & Pages (shown in the overview / URL).
- **Apify API token** — Apify Console → Settings → Integrations → Personal API token.
- **ImgBB API key** — [api.imgbb.com](https://api.imgbb.com/).
- **Instagram Business Account ID** — Graph API Explorer: `GET /me/accounts` → your Page → `instagram_business_account.id`.
- **Airtable table fields** — the nodes map fields by name. Create the fields listed in the per-workflow notes below (or edit the mappings to match your tables).

---

## 📋 Credentials & edits per workflow

### 🎯 Lead Generation

#### 1. AI Lead Outreach Agent

📄 [`workflows/lead-generation/ai-lead-outreach-agent.json`](../workflows/lead-generation/ai-lead-outreach-agent.json)

| Credential to connect (nodes) | Placeholders | Other edits |
|---|---|---|
| **Airtable Personal Access Token** (`Airtable: Get One Ready Lead`, `Airtable: Mark Status Sent`) | `YOUR_AIRTABLE_BASE_ID`, `YOUR_AIRTABLE_LEADS_TABLE_ID` | Open `Set: Owner Profile & Service Pitch` and set `owner_name` (`Your Name`), `owner_bio`, `service_being_pitched`, `how_i_help`, `portfolio_or_proof` (`your-portfolio.example.com`), `required_email_details`, `tone`, `cta`, `sender_email` (`contact@example.com`), `sender_name`, `signature`, `opt_out_line`. |
| **OpenAI** (`OpenAI Chat Model`) | | Leads table fields used: `Status` (`Ready` → `Sent`), `Email`, `Company Name for Emails` (or `Company`), `myResearch`, plus any enrichment fields you want the writer to use (industry, keywords, technologies, SEO description). |
| **SMTP** (`Send Email: Hostinger SMTP`) | | The SMTP *From* comes from `sender_email` — use a sender your SMTP provider allows. Any SMTP provider works; the node name just reflects the original setup. |

#### 2. Lead Capture Assignment

📄 [`workflows/lead-generation/lead-capture-assignment.json`](../workflows/lead-generation/lead-capture-assignment.json)

| Credential to connect (nodes) | Placeholders | Other edits |
|---|---|---|
| **Google Sheets OAuth2** (`Read Existing Valid Leads`, `Save Duplicate Lead`, `Save Valid Lead`, `Save Invalid Lead`) | `YOUR_VALID_LEADS_SHEET_ID`, `YOUR_DUPLICATE_LEADS_SHEET_ID`, `YOUR_INVALID_LEADS_SHEET_ID` | Each spreadsheet uses tab `Sheet1`. Valid & duplicate columns: `Name`, `Email`, `Phone`, `Message`, `Received At`. Invalid adds `Reason`. |
| **Anthropic** (`Claude Model`) | | Duplicate check compares `Email` + `Message` in the Valid leads sheet. |
| **Slack OAuth2** (`Alert Leads Channel`, `Alert Invalid Leads Channel`) | `YOUR_SLACK_LEADS_CHANNEL_ID`, `YOUR_SLACK_INVALID_LEADS_CHANNEL_ID` | Webhook body expected: `{ "name", "email", "phone", "message" }` (`project_details` is also accepted as the message). |

#### 3. LinkedIn Enrichment Agent

📄 [`workflows/lead-generation/linkedin-enrichment-agent.json`](../workflows/lead-generation/linkedin-enrichment-agent.json)

| Credential to connect (nodes) | Placeholders | Other edits |
|---|---|---|
| **Google Sheets OAuth2** (`Append row in sheet`) | `YOUR_SPREADSHEET_ID` | Sheet tab `Sheet1` with columns `Email`, `Hunter Output`, `Phone`, `User Message`, `AI Output`. |
| **Groq** (`Groq Chat Model`) | | **Apify header tokens (no n8n credential):** replace `YOUR_APIFY_API_TOKEN` in the three HTTP tool nodes `Email By name or company Domain`, `Profile lookup by LinkedIn URL` and `Email from a LinkedIn handle`. Keep the leading `=` on the `Profile lookup by LinkedIn URL` Authorization header value — it forces a literal string. Ensure your Apify account can run `pnda~email-finder` and `reapx~linkedin-profile-scraper`. |
| | | **Known quirk:** the `If1` node compares `Input trigger` to the string `true`, so it never matches `webhook` / `chat` and the `Respond to Webhook` branch is not reached. Change the comparison to `webhook` (or adjust to your needs) if you call it over the webhook and expect a synchronous response. |

#### 4. Google Maps Scraper No API

📄 [`workflows/lead-generation/google-maps-scraper-no-api.json`](../workflows/lead-generation/google-maps-scraper-no-api.json)

| Credential to connect (nodes) | Placeholders | Other edits |
|---|---|---|
| **Google Sheets OAuth2** (`Add to Sheet (or whatever you want!)`) — the original export had no credential attached to this node, so select your credential after import. | `YOUR_SPREADSHEET_ID` | Sheet tab `emails` with column `emails`. Edit the `Scrape Google Maps` URL (`https://www.google.com/maps/search/dentists`) to your own search term. `Limit` keeps 10 website URLs per run. No scraping API key is needed. |

### 🎬 Content & Social

#### 5. Content Repurposing Workflow

📄 [`workflows/content-and-social/content-repurposing-workflow.json`](../workflows/content-and-social/content-repurposing-workflow.json)

| Credential to connect (nodes) | Placeholders | Other edits |
|---|---|---|
| **Anthropic** (`Instagram Model`, `Facebook Model`, `X Model`, `LinkedIn Model`) | | In `Read RSS`, replace `https://your-blog.example.com/feed/` with your blog's RSS feed URL. |
| **Airtable OAuth2** (`Instagram Airtable`, `Facebook Airtable`, `X Airtable`, `LinkedIn Airtable`) | `YOUR_AIRTABLE_BASE_ID`, `YOUR_AIRTABLE_INSTAGRAM_TABLE_ID`, `YOUR_AIRTABLE_FACEBOOK_TABLE_ID`, `YOUR_AIRTABLE_X_TABLE_ID`, `YOUR_AIRTABLE_LINKEDIN_TABLE_ID` | Each Airtable table needs fields `Title`, `Post Content`, `Hashtags`, `Image Prompt`, `Image URL`, `Blog URL`. Airtable nodes use OAuth2 authentication. |
| **Cloudflare API** (predefined credential on `Instagram Image`, `Facebook Image`, `X Image`, `LinkedIn Image`) | `YOUR_CLOUDFLARE_ACCOUNT_ID` (×4 image nodes) | Cloudflare Workers AI must be enabled on your account with access to `@cf/bytedance/stable-diffusion-xl-lightning` (Stable Diffusion XL Lightning). |
| **ImgBB** — no n8n credential; API key lives in the query string | `YOUR_IMGBB_API_KEY` (×4 upload nodes: `Instagram Upload`, `Facebook Upload`, `X Upload`, `LinkedIn Upload`) | Images are requested at 1024×768. |
| **Telegram** (`Telegram Alert`) — no credential block existed in the export, so attach your own. | `YOUR_TELEGRAM_CHAT_ID` | One Telegram message is sent per saved Airtable draft. |

#### 6. Generalized Instagram Refinement Agent to Google Sheets

📄 [`workflows/content-and-social/generalized-instagram-refinement-agent.json`](../workflows/content-and-social/generalized-instagram-refinement-agent.json)

| Credential to connect (nodes) | Placeholders | Other edits |
|---|---|---|
| **Google Sheets OAuth2** (`Read Existing Refined Ideas`, `Read Scraped Instagram Posts`, `Upsert Refined Idea`) | `YOUR_SOURCE_SPREADSHEET_ID`, `YOUR_OUTPUT_SPREADSHEET_ID` | Source tab `Posts` (output of the Instagram Post Scraper): needs `id` / `post_id` and `displayUrl` / `display_url` columns. Output tab `Refined_Ideas`: `Content ID ` (note the trailing space in the original mapping), `Idea Title`, `Content Type`, `Platform`, `Target Audience`, `Key Message`, `Keywords`, `Content Pillars`, `Draft Link`, `Assets Link`, `Tags`, `Status`, `Notes`. |
| **OpenAI** (`Analyze image` vision node) | | `Set: Editable Configuration` holds `source_sheet_name` (`Posts`), `output_sheet_name` (`Refined_Ideas`), `batch_limit` (5), `openai_model` (`gpt-4o`), `temperature`, `brand_system_message` (empty), `brand_guidelines` (empty — add yours), `prompt_separator` (`---SLIDE---`). If you rename tabs, update both the config and the three Google Sheets nodes. |
| **Cloudflare FLUX** (HTTP header token, no n8n credential) | `YOUR_CLOUDFLARE_ACCOUNT_ID`, `YOUR_CLOUDFLARE_API_TOKEN` | Update the URL and `Authorization: Bearer …` header in `OpenAI: Refine Instagram Idea from Image` (despite its name, this node calls Cloudflare `@cf/black-forest-labs/flux-1-schnell`). |

> **Dedupe quirk:** `Google Sheets: Read Existing Refined Ideas` in this export is wired to `YOUR_SOURCE_SPREADSHEET_ID` / `Posts`, but `Code: Store Existing Idea IDs` only counts `source_post_id` / `Source Post ID` (and `refined_idea_id` / `Refined Idea ID`) columns — it deliberately ignores generic `id`, and the scraper's `Posts` tab only has `id`. As exported, nothing is ever marked as already refined, so the same posts can be picked up again on later runs. To fix it, point `Read Existing Refined Ideas` at your output sheet and add a `source_post_id` column (or update the code to read `Content ID `, which the upsert writes from `source_post_id`). The upsert itself matches on `Content ID `, so repeated runs overwrite the same row instead of duplicating it.

#### 7. Instagram Post Scraper

📄 [`workflows/content-and-social/instagram-post-scraper.json`](../workflows/content-and-social/instagram-post-scraper.json)

| Credential to connect (nodes) | Placeholders | Other edits |
|---|---|---|
| **Google Sheets OAuth2** (`Append or update row in sheet`) | `YOUR_SPREADSHEET_ID` | Output tab `Posts` with columns `id`, `shortCode`, `caption`, `hashtags`, `url`, `dimensionsHeight`, `dimensionsWidth`, `displayUrl`, `alt`, `timestamp`, `ownerUsername` (matched on `id`). |
| **Apify token** (Authorization header on `Apify Post Scrapper`, no n8n credential) | `YOUR_APIFY_API_TOKEN` | Edit `Edit Fields` → **Page Link** list: replace the `example_profile_1` / `example_profile_2` URLs with the Instagram profiles you want to monitor. |

#### 8. Instagram Video Publisher Workflow

📄 [`workflows/content-and-social/instagram-video-publisher-workflow.json`](../workflows/content-and-social/instagram-video-publisher-workflow.json)

| Credential to connect (nodes) | Placeholders | Other edits |
|---|---|---|
| **Google Sheets OAuth2** (5 nodes) | `YOUR_SPREADSHEET_ID` (×5) | Input tab `Sheet1` with the queue headers listed in the workflow's `Setup Notes` sticky note (Content ID, Idea Title, Content Type, Target Audience, Key Message, Keywords, Content Pillars, Author/Assignee, Reviewer, Draft Link, Assets Link, Due Date, Publish Date, Target Metrics, Campaign, Priority, Tags, Status, Notes). |
| **Facebook Graph API** (13 nodes) | `YOUR_IG_BUSINESS_ACCOUNT_ID` (×9 container/publish nodes) | Use an Instagram **Business/Creator** account linked to a Facebook Page; the public image and video URLs must be reachable by Meta. |
| **OpenAI** (4 `Generate Image` nodes, `gpt-image-1-mini`) | | The image lane runs on the **Manual Test Trigger**, the Schedule Trigger wired to `Get Ready Row` (exported as 07:00), and the Reel lane schedule wired to `Get Ready Video Row` (exported as 08:00). Check the hours in both Schedule Trigger nodes. |
| **Cloudinary** (`Upload…` nodes; verified community node `n8n-nodes-cloudinary`) | | **Status filter quirk:** both `Get Ready Row` and `Get Ready Video Row` filter `Status = Ready` in the export. The sticky note tells you to set `Ready Video` for a Reel row — if you use that convention, update the filter in `Google Sheets: Get Ready Video Row`. |

#### 9. WordPress Blog Writing Agent

📄 [`workflows/content-and-social/wordpress-blog-writing-agent.json`](../workflows/content-and-social/wordpress-blog-writing-agent.json)

| Credential to connect (nodes) | Placeholders | Other edits |
|---|---|---|
| **Google Sheets OAuth2** (`Get row(s) in sheet`, `Update row in sheet`) | `YOUR_SPREADSHEET_ID` | In `HTTP Request` (media) and `HTTP Request1` (post), replace `your-blog.example.com` with your WordPress site domain. |
| **OpenAI** (`OpenAI Chat Model`, `Generate an image`) | | Sheet tab `Sheet1` headers expected: `Topic`, `Primary Keyword`, `Status` (`Ready`), and optionally `Secondary Keywords`, `Search Intent`, `Target Audience`, `Tone / Style`, `Word Count`, `Blog Type`, `Internal Links`, `Publish Date`, `Category`, `SEO Title`, `Meta Description`, `Slug`, `Tags`, `Featured Image Prompt`, `Featured Image ID`. |
| **HTTP Query Auth** (`Serp search`) — query parameter name `api_key`, value = your SerpApi key | | Output columns written back: `Topic`, `Status` (`Done`), `Publish Date`, `Final Content`, `WP Post ID`, `Draft URL`, `Created At`, `Featured Image ID`, `Featured Image Prompt`. |
| **HTTP Basic Auth** (`HTTP Request`, `HTTP Request1`) — WordPress username + **Application Password** (Users → Profile → Application Passwords) | | Sample copy to review: media `Content-Disposition` filename `new-ai-models-october-2026.png` and the fixed excerpt `"Every major AI model released in October 2026 in one place."` in `HTTP Request1`. |
| **Pushover** (`Push a message`, `Push a message1`, `Push a message2`) — no credential block existed in the export, so attach your own **and configure the message/title fields** (they are empty in this export). | | The workflow uses `gpt-4o` for writing and `gpt-image-1-mini` for the featured image. |

#### 10. Script Generation Agent

📄 [`workflows/content-and-social/script-generation-agent.json`](../workflows/content-and-social/script-generation-agent.json)

| Credential to connect (nodes) | Placeholders | Other edits |
|---|---|---|
| **Google Sheets OAuth2** (`Get row(s) in sheet`, `Update row in sheet`) | `YOUR_SPREADSHEET_ID` | Sheet tab `Sheet1` headers: `Title`, `Word`, `Status` (`Ready`), `Script Link ` (the mapping key includes a trailing space). Output updated: `Status = Done`, `Script Link`. |
| **Google Docs OAuth2** (`Create a document`, `Update a document`) | | `Create a document` uses `folderId: "default"` — change it if you want scripts in a specific Drive folder. |
| **OpenAI** (`OpenAI Chat Model`, `gpt-5-mini`) | | |
| **Pushover** (`Push a message`) | | |

### ⚙️ Customer Operations

#### 11. Abandoned Cart Recovery

📄 [`workflows/customer-operations/abandoned-cart-recovery.json`](../workflows/customer-operations/abandoned-cart-recovery.json)

| Credential to connect (nodes) | Placeholders | Other edits |
|---|---|---|
| **Gmail OAuth2** (`Send Follow-up Email`, `Send 4-Hour Value-Add Email`, `Send 24-Hour Discount Email`, `Email Owner - Out of Stock`) | | Replace `owner@example.com` (out-of-stock alert recipient) with your real address. Gmail nodes retry failed customer sends (3 tries) before the SMTP fallback branch is used. |
| **SMTP** (`SMTP Fallback - 1-Hour Email`, `SMTP Fallback - 4-Hour Email`, `SMTP Fallback - 24-Hour Discount`) | | Replace `you@example.com` (SMTP *From*) with your sender. Replace the `Example Store` copy and the `SAVE10` discount code if needed; make sure `SAVE10` exists as a coupon in your store. |
| **n8n Data Tables** (32 data-table nodes; no credentials) | `YOUR_DATA_TABLE_CART_STATE_V2_ID`, `YOUR_DATA_TABLE_MOCK_ORDERS_V2_ID`, `YOUR_DATA_TABLE_MOCK_INVENTORY_V2_ID`, `YOUR_DATA_TABLE_AUDIT_LOG_ID` | **Test timings:** `Wait Until 4-Hour Follow-up` = 2 minutes and `Wait Until 24-Hour Offer` = 3 minutes in this export. For production 1 h → 4 h → 24 h timings, set them to **3 hours** and **20 hours**. The first wait uses `wait_minutes` from the payload (default 60; `test_wait_minutes` between 1 and 60 shortens it for testing). |

**Data tables to create in n8n** (names are suggestions — the IDs matter):

| Table | Columns needed |
|---|---|
| `cart_state_v2` | `cart_id`, `visitor_id`, `customer_id`, `email`, `product_sku`, `product_name`, `price`, `currency`, `viewed_at`, `status`, `follow_up_sent`, `follow_up_sent_at`, `created_at`, `updated_at`, `event_id`, `next_stage`, `next_due_at` |
| `mock_orders_v2` | `order_id`, `email`, `product_sku`, `sku`, `amount`, `status`, `paid_at` |
| `mock_inventory_v2` | `sku`, `stock` (plus any descriptive columns you like) |
| `audit_log` | `timestamp`, `execution_id`, `event_id`, `view_id`, `workflow_name`, `stage`, `action`, `outcome`, `severity`, `customer_email`, `product_sku`, `product_name`, `reason`, `stock_qty`, `amount`, `currency`, `email_to`, `message_id`, `details_json` |

#### 12. Support Ticket System

📄 [`workflows/customer-operations/support-ticket-system.json`](../workflows/customer-operations/support-ticket-system.json)

| Credential to connect (nodes) | Placeholders | Other edits |
|---|---|---|
| **Airtable OAuth2** (6 nodes) | `YOUR_AIRTABLE_BASE_ID`, `YOUR_AIRTABLE_TICKETS_TABLE_ID`, `YOUR_AIRTABLE_AUDIT_LOG_TABLE_ID`, `YOUR_AIRTABLE_DEAD_LETTER_TABLE_ID` | Tickets table fields: `ticket_id`, `from`, `subject`, `dedup_hash`, `body_signature`, `status`, `category`, `urgency`, `confidence`, `sentiment`, `order_id`, `error_code`, `affected_product`, `customer_tier`, `created_at`. |
| **HubSpot OAuth2** (`Find Customer`) | | Audit log fields: `ticket_id`, `event`, `category`, `urgency`, `confidence`, `sentiment`, `model_used`, `latency_ms`, `input_tokens`, `output_tokens`, `pii_found`, `logged_at`, `token_cost` (plus `duplicate_of` for duplicate events). Dead-letter fields: `ticket_id`, `from`, `subject`, `body`, `error_message`, `failed_model`, `retry_count`, `status`, `failed_at`, `event`, `pii_found`, `logged_at`. HubSpot properties requested: `email`, `customer_tier`, `account_history`, `lifecyclestage` — adjust in `Find Customer` if your portal uses different names. |
| **OpenAI** (`OpenAI Chat Model`, `gpt-4o-mini`) | | Update the cost table in `Build Ticket` (`PRICE = { in: 0.15, out: 0.60 }` USD per 1M tokens) to current pricing. |
| **Google Gemini (PaLM) API** (`Google Gemini Chat Model`, `models/gemini-2.5-flash`, fallback when `gpt-4o-mini` fails) | | `Redact` has two switches at the top: `REDACT_EMAILS_IN_BODY`, `REDACT_NAMES`. |
| **Slack OAuth2** (5 nodes) | `YOUR_SLACK_BILLING_TEAM_CHANNEL_ID`, `YOUR_SLACK_TECHNICAL_TEAM_CHANNEL_ID`, `YOUR_SLACK_GENERAL_TEAM_CHANNEL_ID`, `YOUR_SLACK_TRIAGE_CHANNEL_ID` | Webhook: `POST /support-ticket-system`; accepts `{ from, subject, body }` (plus optional `from_name`). The General channel placeholder is used for both General tickets and duplicate notices. |

#### 13. Monthly Billing — Supabase to PDF Invoice via Gotenberg

📄 [`workflows/customer-operations/monthly-billing-invoice-automation.json`](../workflows/customer-operations/monthly-billing-invoice-automation.json)

| Credential to connect (nodes) | Placeholders | Other edits |
|---|---|---|
| **Postgres** (5 nodes — point it at Supabase; SSL enabled) | *(none)* | Replace `https://gotenberg.example.com/forms/chromium/convert/html` in `HTML to PDF (Gotenberg)` with your Gotenberg URL. |
| **Google Drive OAuth2** (5 nodes) | | In `Send Invoice via Gmail`, replace `owner@example.com` with the recipient of your choice — the original export had a fixed recipient here, so consider an expression from your client/billing record. |
| **HTTP Basic Auth** (`HTML to PDF (Gotenberg)`) — preconfigured on the node; select a credential if your server requires auth, or switch Authentication to None if it doesn't. | | `Workflow Config` → `invoicesRootFolderId: root` keeps Year/Month folders directly under **My Drive**; change it if you want a parent folder. |
| **Gmail OAuth2** (`Send Invoice via Gmail`) | | **Attachment gap:** the email body says *"is attached"* but no attachment is configured in the exported Gmail node. Add the PDF binary field `data` under Attachments if you want the PDF attached; otherwise the email links to Drive only. Database expectations: tables `public.clients` (`client_id`, `client_name`, `company_name`, `billing_email`, `currency`, `tax_percentage`), `public.billing_records` (`id`, `client_id`, `billing_month`, `invoice_status`, `processing_started_at`, `invoice_number`, `invoice_total`, `sent_date`, `drive_file_id`, `drive_file_url`) and `public.billing_line_items` (`id`, `billing_record_id`, `description`, `quantity`, `unit_price`). |

#### 14. Weekly Sales Summary

📄 [`workflows/customer-operations/weekly-sales-summary.json`](../workflows/customer-operations/weekly-sales-summary.json)

| Credential to connect (nodes) | Placeholders | Other edits |
|---|---|---|
| **Google Sheets OAuth2** (`Read Orders`) | `YOUR_SPREADSHEET_ID` | Sheet tab `Sheet1` with columns `Order ID`, `Order Date`, `Product`, `Quantity`, `Amount`. `Order Date` must be parseable (ISO 8601 recommended). |
| **Anthropic** (`Claude Model`, `claude-sonnet-5` selector — pick a model available to your key) | | Runs every Monday at 08:00 (instance timezone); change the hour in `Every Monday 8:00 AM`. |
| **Slack OAuth2** (`Post to Slack`) | `YOUR_SLACK_WEEKLY_SALES_SUMMARY_CHANNEL_ID` | |

### 🤖 AI Assistants

#### 15. Perplexity Agent

📄 [`workflows/ai-assistants/perplexity-agent.json`](../workflows/ai-assistants/perplexity-agent.json)

| Credential to connect (nodes) | Placeholders | Other edits |
|---|---|---|
| **Anthropic** (`Anthropic Chat Model`, `claude-sonnet-5` selector — pick a model available to your key) | *(none)* | Webhook path is `perplexity-agent` (`POST`). Request JSON: `{ "question": "…", "user_id": "abc", "type": "Brief" }` (`questionn` is also accepted). Response styles: `Brief`, `Detailed`, `Bullet`, `Simple` / `ELI5`. |
| **SerpApi** (`SerpApi`, `Google_news` tool nodes) | | A missing/empty question returns HTTP 400 `Please enter a question to continue.` |

#### 16. Retell Voice Agent

📄 [`workflows/ai-assistants/retell-voice-agent.json`](../workflows/ai-assistants/retell-voice-agent.json)

| Credential to connect (nodes) | Placeholders | Other edits |
|---|---|---|
| **OpenAI** (`OpenAI Chat Model`, `gpt-5-mini`) | | Webhook `POST /retell-agent` expects a Retell post-call payload containing `body.call.transcript`. Add the production webhook URL in Retell's agent webhook settings. |
| **Google Sheets OAuth2** (`Append or update row in sheet`) | `YOUR_SPREADSHEET_ID` | Sheet tab `Sheet1` with columns `Name` and `Call Summary` (upsert matches on `Name`). |
| **Slack API** (`Send a message` — bot token credential; exported as `slackApi`) | `YOUR_SLACK_CALL_SUMMARY_CHANNEL_ID` | |

### 🛡️ Reliability

#### 17. Global Error Notifier — Pushover

📄 [`workflows/reliability/global-error-notifier-pushover.json`](../workflows/reliability/global-error-notifier-pushover.json)

| Credential to connect (nodes) | Placeholders | Other edits |
|---|---|---|
| **Pushover API** (`Pushover: Send Alert`) | `YOUR_PUSHOVER_USER_KEY` | In `Format Notification`, replace `https://your-n8n.example.com` with your n8n base URL (used only when n8n does not supply an execution URL). |
| | | Make this workflow your n8n **Error Workflow** (Settings → Workflows → Error Workflow, or the equivalent in your n8n version). |
| | | The Pushover node is exported with priority `2` (Emergency) while the formatter's `priority: 1` is not wired to the node. Lower it to `1` (High) or `0` if you don't want emergency retries. |

---

## ✅ Final pre-flight checklist

- [ ] Every integration node shows a selected credential (no red "Credential not set" warnings).
- [ ] Searching the workflow JSON or editor for `YOUR_` returns nothing.
- [ ] `example.com` / `example.org` / `your-*.example.com` values have been replaced where they are config (emails, domains, RSS URL, Gotenberg URL, n8n URL).
- [ ] Google Sheets tab names match (`Sheet1`, `Posts`, `emails`, `Refined_Ideas`) or the nodes have been updated.
- [ ] Airtable / Data Table columns match the mappings.
- [ ] The workflow has been run once manually and the output looks right.
- [ ] Only then is the workflow toggled **Active**.

Back to the [setup guide](setup-guide.md) · [README](../README.md)
