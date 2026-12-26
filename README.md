<div align="center">

# ⚡ n8n AI Automation Portfolio

### 17 production-style n8n workflows that turn AI into working business systems

[![n8n](https://img.shields.io/badge/n8n-workflows-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)](https://n8n.io/)
![Workflows](https://img.shields.io/badge/workflows-17-0EA5E9?style=for-the-badge)
![Nodes](https://img.shields.io/badge/nodes-342-8B5CF6?style=for-the-badge)
![Real secrets](https://img.shields.io/badge/real_secrets-0-22C55E?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-F59E0B?style=for-the-badge)

**Lead generation · Content & social engines · Customer operations · AI assistants · Reliability**

[Browse the catalog](#-the-workflow-catalog) · [Quick start](#-quick-start-import-in-5-minutes) · [Credential checklist](docs/credential-checklist.md) · [Sanitization notes](docs/sanitization-notes.md)

</div>

---

## 👋 What is this?

This is a public portfolio of **17 n8n workflows** built around real business problems: finding and qualifying leads, turning one blog post into a week of social content, recovering abandoned carts, triaging support tickets, generating invoices, and making sure failures never happen silently.

Every workflow is:

- 📦 **Importable** — valid n8n workflow JSON with connections, prompts, sticky notes and node positions intact.
- 🧼 **Sanitized** — real credentials, tokens, emails, account IDs, webhook IDs, private domains and test data have been removed or replaced with clear `YOUR_*` placeholders.
- 🧠 **Documented** — setup notes live inside the workflows and in the [setup guide](docs/setup-guide.md).
- 🔌 **Bring-your-own-credentials** — nothing is active after import (`active: false`); you reconnect your own accounts and choose which workflows to switch on.

> **TL;DR:** Browse the catalog below, pick a workflow, import the JSON into n8n, reconnect your credentials, search for `YOUR_`, test manually, then activate.

---

## 📊 Portfolio at a glance

| | |
|---|---|
| **Workflows** | 17, grouped into 5 categories |
| **Nodes** | 342 total, from a 4-node error notifier to a 79-node cart recovery engine |
| **Credential blocks stripped** | 112 |
| **Webhook IDs regenerated** | 37 |
| **Placeholder names to replace** | 34 (`YOUR_*` convention) |
| **Real secrets, tokens or personal emails in this repo** | **0** |

---

## 🗺️ The big picture

```mermaid
flowchart TB
    ROOT["⚡ n8n AI Automation Portfolio<br/>17 workflows · 342 nodes"]

    subgraph LG["🎯 Lead Generation · 4 workflows"]
        direction LR
        LG1["AI Lead Outreach Agent"]
        LG2["Lead Capture Assignment"]
        LG3["LinkedIn Enrichment Agent"]
        LG4["Google Maps Scraper<br/>No API"]
    end

    subgraph CS["🎬 Content & Social · 6 workflows"]
        direction LR
        CS1["Content Repurposing"]
        CS2["Generalized Instagram<br/>Refinement Agent"]
        CS3["Instagram Post Scraper"]
        CS4["Instagram Video<br/>Publisher"]
        CS5["WordPress Blog<br/>Writing Agent"]
        CS6["Script Generation Agent"]
    end

    subgraph CO["⚙️ Customer Operations · 4 workflows"]
        direction LR
        CO1["Abandoned Cart Recovery"]
        CO2["Support Ticket System"]
        CO3["Monthly Billing<br/>Invoice Automation"]
        CO4["Weekly Sales Summary"]
    end

    subgraph AI["🤖 AI Assistants · 2 workflows"]
        direction LR
        AI1["Perplexity Agent"]
        AI2["Retell Voice Agent"]
    end

    subgraph REL["🛡️ Reliability · 1 workflow"]
        REL1["Global Error Notifier<br/>Pushover"]
    end

    ROOT --> LG
    ROOT --> CS
    ROOT --> CO
    ROOT --> AI
    ROOT --> REL
```

---

## ⭐ Featured builds

<table>
<tr>
<td width="33%" valign="top">

### 🛒 Abandoned Cart Recovery
**79 nodes · 2 webhooks · 4 n8n data tables**

A full recovery state machine, not just a reminder email:

- Validates cart payloads, consent and item math
- Blocks duplicates and already-paid carts
- Checks stock before promising anything
- Re-checks payment after **every** wait
- Sends 1h → 4h → 24h (10% off) touches
- Falls back from **Gmail to SMTP** with retries
- Audit-logs validation, duplicate, purchase, stock and email outcomes
- Alerts the owner when stock is unavailable

[Open workflow →](workflows/customer-operations/abandoned-cart-recovery.json)

</td>
<td width="33%" valign="top">

### 🎫 Support Ticket System
**27 nodes · dual-model triage · dead-letter path**

Turns a raw support inbox webhook into routed, measurable tickets:

- Redacts emails, names, phones and card / bank / ID numbers before AI
- Builds a dedupe fingerprint for repeat issues
- Pulls customer tier + history from HubSpot
- Classifies with OpenAI primary + Gemini fallback
- Creates tickets and audit rows in Airtable
- Routes to Billing / Technical / General Slack
- Escapes failures to a dead-letter table + triage alert

[Open workflow →](workflows/customer-operations/support-ticket-system.json)

</td>
<td width="33%" valign="top">

### 🔁 Content Repurposing Workflow
**37 nodes · 4 AI writers · parallel platform lanes**

One new blog post becomes four platform-ready drafts:

- Reads your blog RSS feed and extracts article text
- Claude writers shape Instagram, Facebook, X + LinkedIn posts
- Cloudflare AI creates a custom image per platform
- ImgBB turns each image into a public URL
- Drafts land in four Airtable tables
- Telegram sends a review alert for each saved draft

[Open workflow →](workflows/content-and-social/content-repurposing-workflow.json)

</td>
</tr>
</table>

### 📱 Bonus: the Instagram content engine

Three workflows are designed to hand off to each other through Google Sheets — scrape inspiration, refine it into original ideas, then publish it as images, carousels or Reels.

```mermaid
flowchart LR
    A["📥 Instagram Post Scraper<br/><i>Apify → Google Sheets</i>"] -->|"writes scraped posts"| S1[("📄 Sheet tab: Posts")]
    S1 --> B["🧠 Generalized Instagram<br/>Refinement Agent<br/><i>OpenAI vision + FLUX image</i>"]
    B -->|"upserts original ideas"| S2[("📄 Sheet tab: Refined_Ideas")]
    S2 -.->|"copy mapped rows → set Status = Ready"| C["🚀 Instagram Video<br/>Publisher Workflow<br/><i>OpenAI + Cloudinary + Graph API</i>"]
    C -->|"publishes"| IG["📸 Instagram"]
```

> **How the handoff works:** the scraper writes to the `Posts` tab, and the refiner reads that tab and upserts ideas into `Refined_Ideas` using the publisher's input column names. Fresh ideas are saved as `Ready for Image Generation`; set `Status = Ready` (and keep the `Notes` format described in the publisher's sticky notes) when you want the publisher to pick a row up.
>
> The publisher has two lanes: an **image lane** (single image or 3-slide carousel, with images generated by OpenAI and hosted on Cloudinary) and a **Reel lane** (uses a Cloudinary-hosted video URL from `Assets Link`). Both sheet lookups filter on `Status = Ready`. The sticky notes mention `Status = Ready Video` for the Reel lane — if you use that convention, update the filter on `Google Sheets: Get Ready Video Row` to match.

---

## 📚 The workflow catalog

Each category has its own guide with flow diagrams, inputs, outputs and setup notes.

### 🎯 Lead Generation · [category guide](workflows/lead-generation/README.md)

| Workflow | Nodes | Trigger | What it does |
|---|---:|:---:|---|
| [AI Lead Outreach Agent](workflows/lead-generation/ai-lead-outreach-agent.json) | 9 | Schedule (9:00, 14:00, 18:00) + Manual | Pulls a `Status = Ready` lead from Airtable, has an AI agent write a short personalized email, sends it through SMTP, and marks the lead `Sent`. |
| [Lead Capture Assignment](workflows/lead-generation/lead-capture-assignment.json) | 14 | Webhook `POST /lead-capture` | Cleans and validates form leads, catches duplicates by email + message, writes valid / duplicate / invalid rows to Google Sheets, and posts an AI-written alert to Slack. |
| [LinkedIn Enrichment Agent](workflows/lead-generation/linkedin-enrichment-agent.json) | 15 | Webhook `POST /linkedin-enrichment` + Chat | Takes a LinkedIn URL, handle, or name + company, enriches it with Groq + Apify tools, returns structured JSON, and logs the result to Google Sheets. |
| [Google Maps Scraper No API](workflows/lead-generation/google-maps-scraper-no-api.json) | 15 | Manual | Fetches a Google Maps search page (sample query: `dentists`), extracts business website URLs, visits each site, pulls email addresses, deduplicates them, and appends them to Google Sheets — no paid scraping API. |

### 🎬 Content & Social · [category guide](workflows/content-and-social/README.md)

| Workflow | Nodes | Trigger | What it does |
|---|---:|:---:|---|
| [Content Repurposing Workflow](workflows/content-and-social/content-repurposing-workflow.json) | 37 | Manual | RSS blog post → article extraction → four Claude writers → four Cloudflare images → ImgBB public links → four Airtable tables → Telegram review alert. |
| [Generalized Instagram Refinement Agent](workflows/content-and-social/generalized-instagram-refinement-agent.json) | 17 | Daily 10:00 + Manual | Reads scraped Instagram posts from Google Sheets, analyzes the image with OpenAI vision, generates a fresh prompt + image via Cloudflare FLUX, and upserts a normalized content idea into an output tab. |
| [Instagram Post Scraper](workflows/content-and-social/instagram-post-scraper.json) | 9 | Every 2 days 7:00 + Manual | Sends a list of Instagram profile URLs to Apify, keeps the returned image posts, and upserts normalized rows (ID, shortcode, caption, hashtags, image URL, etc.) into Google Sheets, matched on post ID. |
| [Instagram Video Publisher Workflow](workflows/content-and-social/instagram-video-publisher-workflow.json) | 38 | Daily (2 schedule triggers) + Manual | Reads a content queue from Google Sheets and publishes a single image post, a 3-slide carousel (images generated by OpenAI and hosted on Cloudinary), or a Reel via the Facebook Graph API, then writes status, asset links, publish date (and, for Reels, Graph API IDs and permalink) back to the sheet. |
| [WordPress Blog Writing Agent](workflows/content-and-social/wordpress-blog-writing-agent.json) | 17 | Daily 9:00 | Takes a blog brief from Google Sheets, researches it with SerpApi, writes an SEO article + image prompt with OpenAI, uploads a featured image and draft to WordPress, and updates the sheet. |
| [Script Generation Agent](workflows/content-and-social/script-generation-agent.json) | 9 | Daily 6:00 | Turns a topic from Google Sheets into a short-form POV video script with OpenAI, saves it in a Google Doc, writes the Doc link back to the sheet, and sends a Pushover alert. |

### ⚙️ Customer Operations · [category guide](workflows/customer-operations/README.md)

| Workflow | Nodes | Trigger | What it does |
|---|---:|:---:|---|
| [Abandoned Cart Recovery](workflows/customer-operations/abandoned-cart-recovery.json) | 79 | Webhooks `POST /product-abandoned`, `POST /product-order-paid` | Validates abandoned-cart events, blocks duplicates and paid carts, checks inventory, schedules 1h / 4h / 24h follow-ups with payment re-checks, sends Gmail with SMTP fallback, and records cart state plus an audit trail in n8n data tables. |
| [Support Ticket System](workflows/customer-operations/support-ticket-system.json) | 27 | Webhook `POST /support-ticket-system` | Redacts PII, deduplicates open tickets, enriches from HubSpot, classifies category + urgency + sentiment with OpenAI and Gemini, saves to Airtable, routes to Slack, and captures failures in a dead-letter flow. |
| [Monthly Billing Invoice Automation](workflows/customer-operations/monthly-billing-invoice-automation.json) | 26 | Monthly (1st, 9:00) + Manual | Claims eligible billing records in Postgres/Supabase, builds invoice HTML, renders a PDF with Gotenberg, files it in Google Drive, emails it via Gmail, and marks the record sent. |
| [Weekly Sales Summary](workflows/customer-operations/weekly-sales-summary.json) | 8 | Every Monday 8:00 | Reads order rows from Google Sheets, keeps the last 7 days, aggregates order lines, and asks Claude for a concise sales summary posted to Slack. |

### 🤖 AI Assistants · [category guide](workflows/ai-assistants/README.md)

| Workflow | Nodes | Trigger | What it does |
|---|---:|:---:|---|
| [Perplexity Agent](workflows/ai-assistants/perplexity-agent.json) | 12 | Webhook `POST /perplexity-agent` | A research assistant with Claude, SerpApi Google Search + Google News, a Think tool, a Calculator and conversation memory. Returns a sourced answer in the requested style. |
| [Retell Voice Agent](workflows/ai-assistants/retell-voice-agent.json) | 6 | Webhook `POST /retell-agent` | Receives a completed Retell call transcript, extracts the caller's name and a 2–4 sentence summary with structured output, updates Google Sheets, and posts the summary to Slack. |

### 🛡️ Reliability · [category guide](workflows/reliability/README.md)

| Workflow | Nodes | Trigger | What it does |
|---|---:|:---:|---|
| [Global Error Notifier — Pushover](workflows/reliability/global-error-notifier-pushover.json) | 4 | Error Trigger | Set as your n8n error workflow to send a Pushover alert (siren sound) with the workflow name, failed node, error message, UTC timestamp and a direct link to the failed execution. |

---

## 🚀 Quick start: import in 5 minutes

1. **Download a workflow JSON** from [`workflows/`](workflows/README.md) — use the raw file or save it locally.
2. **Import into n8n** — open your workflow canvas → **⋯ menu → Import from File…** (or copy the JSON and paste it onto an empty canvas).
3. **Reconnect credentials** — every exported credential reference was removed. Open each integration node and pick or create your own credential. The [credential checklist](docs/credential-checklist.md) lists exactly what each workflow needs.
4. **Find and replace `YOUR_*` placeholders** — use the editor's search or open each node marked in the checklist. Examples: `YOUR_SPREADSHEET_ID`, `YOUR_AIRTABLE_BASE_ID`, `YOUR_CLOUDFLARE_API_TOKEN`. Also swap the example domains (`your-blog.example.com`, `gotenberg.example.com`, `your-n8n.example.com`) for your own.
5. **Test before activating** — use the Manual Trigger where present, or run the workflow from the editor / a test webhook URL. Check the output and any error branches, then toggle the workflow **Active**.

> **Good to know:** imported workflows are inactive. Webhook URLs are only live after activation (or while listening for a test execution). Never paste real API keys into workflow JSON you plan to share.

📖 Full walkthrough, per-workflow recipes and troubleshooting: **[docs/setup-guide.md](docs/setup-guide.md)**

---

## 🧼 Sanitization promise

| Removed / replaced | How it appears in this repo |
|---|---|
| n8n credential references (`credentials` blocks, names, IDs) | Removed from all 112 nodes that had them — reconnect your own. |
| API keys, bearer tokens, SMTP passwords | Replaced with `YOUR_*` placeholders or removed with the credential block. |
| Emails, sender addresses, reply-to addresses | Replaced with `you@example.com`, `owner@example.com`, `contact@example.com`, etc. |
| Airtable bases / tables, Google Sheets / Docs IDs, Slack channels, n8n data tables | Replaced with semantic `YOUR_AIRTABLE_*`, `YOUR_*_SPREADSHEET_ID`, `YOUR_SLACK_*_CHANNEL_ID`, `YOUR_DATA_TABLE_*_ID` placeholders. |
| Webhook IDs | Replaced with fresh, unique, deterministic UUIDs. Webhook paths use clean generic names (`/product-abandoned`, `/lead-capture`, etc.). |
| Cloudflare account ID, ImgBB key, Apify tokens, Pushover user key, Telegram chat ID, Instagram business account ID | Replaced with named `YOUR_*` placeholders. |
| Personal / brand details, private domains, sample handles | Replaced with neutral examples: `your-blog.example.com`, `your-portfolio.example.com`, `Example Store`, `example_profile_1`, `Jane Doe`, `SAVE10`. |
| Workflow metadata and pinned test data | `id`, `versionId`, `meta`, `tags` and `pinData` removed. `active` forced to `false`. |

Every file was re-scanned after sanitization for emails, bearer/basic tokens, long hex strings, UUIDs of removed webhooks, credential blocks, cached resource URLs, private domains and brand terms. Details: **[docs/sanitization-notes.md](docs/sanitization-notes.md)**.

---

## 🧰 Tech stack in this portfolio

**Orchestration:** n8n · **AI:** OpenAI, Anthropic Claude, Google Gemini, Groq, Cloudflare Workers AI (FLUX.1 [schnell], Stable Diffusion XL Lightning)  
**Data & docs:** Airtable, Google Sheets, Google Docs, Google Drive, Supabase / Postgres, n8n Data Tables, HubSpot  
**Messaging & alerts:** Slack, Gmail, SMTP, Telegram, Pushover  
**Media & publishing:** Cloudinary, ImgBB, Facebook Graph API (Instagram), WordPress REST API  
**Research & scraping:** SerpApi, Apify, RSS, direct HTTP scraping · **Voice:** Retell (post-call webhook)  
**Documents:** Gotenberg (HTML → PDF)

---

## 🗂️ Repository map

```text
n8n-ai-automation-portfolio/
├── README.md                              ← you are here
├── LICENSE
├── .gitignore                             ← keeps secrets out of git
├── docs/
│   ├── setup-guide.md                     ← import, replace, test, troubleshoot
│   ├── credential-checklist.md            ← every credential + placeholder per workflow
│   └── sanitization-notes.md              ← what was cleaned and how it was verified
└── workflows/
    ├── README.md                          ← catalog index
    ├── lead-generation/                   ← 4 workflows + guide
    ├── content-and-social/                ← 6 workflows + guide
    ├── customer-operations/               ← 4 workflows + guide
    ├── ai-assistants/                     ← 2 workflows + guide
    └── reliability/                       ← 1 workflow + guide
```

---

## 🤝 Using these workflows

These workflows are shared as a portfolio and learning resource under the [MIT License](LICENSE). You are welcome to import, adapt and build on them. You are responsible for your own accounts, API usage costs, third-party terms of service, and ensuring your outbound messages and data handling comply with the laws and consent requirements that apply to you.

If something here saves you time or sparks an idea, a ⭐ on the repo is appreciated.

<div align="center">

**Built with ⚡ n8n by [@AbdullahAIAutomations](https://github.com/AbdullahAIAutomations)**

</div>
