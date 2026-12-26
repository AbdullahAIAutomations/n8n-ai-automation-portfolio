# 📚 Workflow Catalog

17 sanitized, import-ready n8n workflows, grouped into five folders. Every file is valid n8n workflow JSON with `active: false` and no stored credentials.

[← Back to the main README](../README.md) · [Setup guide](../docs/setup-guide.md) · [Credential checklist](../docs/credential-checklist.md) · [Sanitization notes](../docs/sanitization-notes.md)

---

## Categories

| Category | Workflows | Nodes | Guide |
|---|---:|---:|---|
| 🎯 **Lead Generation** | 4 | 53 | [`lead-generation/README.md`](lead-generation/README.md) |
| 🎬 **Content & Social** | 6 | 127 | [`content-and-social/README.md`](content-and-social/README.md) |
| ⚙️ **Customer Operations** | 4 | 140 | [`customer-operations/README.md`](customer-operations/README.md) |
| 🤖 **AI Assistants** | 2 | 18 | [`ai-assistants/README.md`](ai-assistants/README.md) |
| 🛡️ **Reliability** | 1 | 4 | [`reliability/README.md`](reliability/README.md) |
| **Total** | **17** | **342** | |

---

## All workflows

| # | Workflow | File | Nodes | Trigger | Core stack |
|---|---|---|---:|---|---|
| 1 | AI Lead Outreach Agent | [`lead-generation/ai-lead-outreach-agent.json`](lead-generation/ai-lead-outreach-agent.json) | 9 | Schedule 09:00 / 14:00 / 18:00 + Manual | Airtable · OpenAI · SMTP |
| 2 | Lead Capture Assignment | [`lead-generation/lead-capture-assignment.json`](lead-generation/lead-capture-assignment.json) | 14 | Webhook `POST /lead-capture` | Google Sheets · Claude · Slack |
| 3 | LinkedIn Enrichment Agent | [`lead-generation/linkedin-enrichment-agent.json`](lead-generation/linkedin-enrichment-agent.json) | 15 | Webhook `POST /linkedin-enrichment` + Chat | Groq · Apify · Google Sheets |
| 4 | Google Maps Scraper No API | [`lead-generation/google-maps-scraper-no-api.json`](lead-generation/google-maps-scraper-no-api.json) | 15 | Manual | HTTP scraping · Google Sheets |
| 5 | Content Repurposing Workflow | [`content-and-social/content-repurposing-workflow.json`](content-and-social/content-repurposing-workflow.json) | 37 | Manual | RSS · Claude · Cloudflare AI · ImgBB · Airtable · Telegram |
| 6 | Generalized Instagram Refinement Agent to Google Sheets | [`content-and-social/generalized-instagram-refinement-agent.json`](content-and-social/generalized-instagram-refinement-agent.json) | 17 | Daily 10:00 + Manual | Google Sheets · OpenAI vision · Cloudflare FLUX |
| 7 | Instagram Post Scraper | [`content-and-social/instagram-post-scraper.json`](content-and-social/instagram-post-scraper.json) | 9 | Every 2 days 07:00 + Manual | Apify · Google Sheets |
| 8 | Instagram Google Sheets Video Publisher Workflow | [`content-and-social/instagram-video-publisher-workflow.json`](content-and-social/instagram-video-publisher-workflow.json) | 38 | Daily schedules + Manual | Google Sheets · OpenAI · Cloudinary · Facebook Graph API |
| 9 | WordPress Blog Writing Agent | [`content-and-social/wordpress-blog-writing-agent.json`](content-and-social/wordpress-blog-writing-agent.json) | 17 | Daily 09:00 | Google Sheets · SerpApi · OpenAI · WordPress REST · Pushover |
| 10 | Script Generation Agent | [`content-and-social/script-generation-agent.json`](content-and-social/script-generation-agent.json) | 9 | Daily 06:00 | Google Sheets · OpenAI · Google Docs · Pushover |
| 11 | Abandoned Cart Recovery | [`customer-operations/abandoned-cart-recovery.json`](customer-operations/abandoned-cart-recovery.json) | 79 | Webhooks `POST /product-abandoned`, `POST /product-order-paid` | n8n Data Tables · Gmail · SMTP |
| 12 | Support Ticket System | [`customer-operations/support-ticket-system.json`](customer-operations/support-ticket-system.json) | 27 | Webhook `POST /support-ticket-system` | Airtable · HubSpot · OpenAI + Gemini · Slack |
| 13 | Monthly Billing — Supabase to PDF Invoice via Gotenberg | [`customer-operations/monthly-billing-invoice-automation.json`](customer-operations/monthly-billing-invoice-automation.json) | 26 | Monthly 1st 09:00 + Manual | Postgres/Supabase · Gotenberg · Google Drive · Gmail |
| 14 | Weekly Sales Summary | [`customer-operations/weekly-sales-summary.json`](customer-operations/weekly-sales-summary.json) | 8 | Mondays 08:00 | Google Sheets · Claude · Slack |
| 15 | Perplexity Agent | [`ai-assistants/perplexity-agent.json`](ai-assistants/perplexity-agent.json) | 12 | Webhook `POST /perplexity-agent` | Anthropic Claude · SerpApi Google + News · memory |
| 16 | Retell Agent - Voice Agent | [`ai-assistants/retell-voice-agent.json`](ai-assistants/retell-voice-agent.json) | 6 | Webhook `POST /retell-agent` | OpenAI · Google Sheets · Slack |
| 17 | 🚨 Global Error Notifier — Pushover | [`reliability/global-error-notifier-pushover.json`](reliability/global-error-notifier-pushover.json) | 4 | Error Trigger | Pushover |

*Schedule times are the trigger hours stored in each node; they fire in your n8n instance timezone.*

---

## Conventions in every file

- **Top-level keys:** `name`, `nodes`, `connections`, `active` (`false`), `settings`, and `nodeGroups` where present. Metadata (`id`, `versionId`, `meta`, `tags`, `pinData`) is removed.
- **No credentials:** every `credentials` block is stripped. Reconnect your own accounts in n8n.
- **Placeholders:** search for `YOUR_` — 34 unique placeholders cover account IDs, tokens, channels, tables and business IDs. The [credential checklist](../docs/credential-checklist.md) explains each one.
- **Example values:** emails use `example.com`; private domains were replaced with `your-blog.example.com`, `your-portfolio.example.com`, `your-n8n.example.com` and `gotenberg.example.com`.
- **File names vs workflow names:** file names are short, URL-friendly slugs. The internal `name` keeps the original workflow title where it was already clean (for example *Instagram Google Sheets Video Publisher Workflow* and *Monthly Billing - Supabase to PDF Invoice via Gotenberg*).
- **Sticky notes are preserved:** where a workflow had setup notes on its canvas (Abandoned Cart Recovery, Content Repurposing, Instagram Video Publisher, Monthly Billing, Global Error Notifier, Lead Capture, Weekly Sales), you will find them inside the JSON as `n8n-nodes-base.stickyNote` nodes.

## Import in one line

Download a file → n8n canvas → **⋯ → Import from File…** → reconnect credentials → replace `YOUR_*` → test manually → activate. Full walkthrough: [`docs/setup-guide.md`](../docs/setup-guide.md).
