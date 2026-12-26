# 🎯 Lead Generation

Four workflows that find, capture, enrich and act on leads — from a form on your website to personalized cold outreach.

[← All workflows](../README.md) · [Setup guide](../../docs/setup-guide.md) · [Credential checklist](../../docs/credential-checklist.md)

## At a glance

| Workflow | Nodes | Trigger | Storage | AI | Placeholders |
|---|---:|---|---|---|---:|
| [AI Lead Outreach Agent](ai-lead-outreach-agent.json) | 9 | Schedule 09:00 / 14:00 / 18:00 + Manual | Airtable | OpenAI `gpt-4o` | 2 |
| [Lead Capture Assignment](lead-capture-assignment.json) | 14 | Webhook `POST /lead-capture` | Google Sheets ×3 | Claude | 5 |
| [LinkedIn Enrichment Agent](linkedin-enrichment-agent.json) | 15 | Webhook `POST /linkedin-enrichment` + Chat | Google Sheets | Groq + Apify actors | 2 |
| [Google Maps Scraper No API](google-maps-scraper-no-api.json) | 15 | Manual | Google Sheets | — (regex scraping) | 1 |

```mermaid
flowchart LR
    F["📝 Website form"] -->|"POST /lead-capture"| LC["Lead Capture Assignment"]
    LC -->|"valid leads"| S[("Google Sheets")]
    LC -->|"AI alerts"| SL["Slack"]
    LI["🔎 LinkedIn URL / handle"] -->|"POST /linkedin-enrichment or chat"| LE["LinkedIn Enrichment Agent"]
    LE -->|"saves enriched rows"| S
    S -->|"Status = Ready"| AO["AI Lead Outreach Agent"]
    AO -->|"personalized email"| IN["📬 Lead inbox"]
    GM["🗺️ Google Maps search"] --> GMS["Google Maps Scraper No API"]
    GMS -->|"emails"| S
```

---

## 1. AI Lead Outreach Agent

📄 [`ai-lead-outreach-agent.json`](ai-lead-outreach-agent.json) · 9 nodes

**What it does:** looks up a `Status = Ready` lead in Airtable, asks an OpenAI agent to write a short, research-grounded B2B cold email in a fixed structure, sends it over SMTP, and marks the lead `Sent`.

```mermaid
flowchart LR
    T["⏰ Schedule: 09:00 / 14:00 / 18:00<br/>or Manual Test Trigger"] --> P["Set: Owner Profile<br/>& Service Pitch"]
    P --> A["Airtable: Get One Ready Lead"]
    A --> AG["AI Agent: Write Outreach Email"]
    O["OpenAI Chat Model<br/>+ Structured Output Parser"] -.-> AG
    AG --> M["Send Email: SMTP"]
    M --> U["Airtable: Mark Status Sent"]
```

- **Trigger:** schedule at 09:00, 14:00 and 18:00 (instance timezone) + manual test trigger.
- **Reads:** Airtable leads where `AND({Status}='Ready', {Email}!='')`. Columns used include `Email`, `Company Name for Emails` (falls back to `Company`), `myResearch` and whatever enrichment you supply.
- **Writes:** the email goes out via SMTP; the lead's `Status` becomes `Sent`.
- **AI contract:** structured JSON `{ subject, email_text }`, `gpt-4o` at temperature 0.35. The system prompt enforces a short 45–80 word structure, forbids invented facts, uses `myResearch` as the top-priority source and falls back to factual Airtable fields when research is blank.
- **No webhooks, no pinned data.**

**Setup checklist**

- [ ] Connect Airtable Personal Access Token, OpenAI and SMTP.
- [ ] Replace `YOUR_AIRTABLE_BASE_ID` and `YOUR_AIRTABLE_LEADS_TABLE_ID`.
- [ ] Edit `Set: Owner Profile & Service Pitch` — `owner_name`, `owner_bio`, `service_being_pitched`, `how_i_help`, `portfolio_or_proof`, `tone`, `cta`, `sender_email` (`contact@example.com`), `sender_name`, `signature`, `opt_out_line`.
- [ ] Add an unsubscribe/opt-out line if your jurisdiction or email provider requires one.
- [ ] Test with one Ready lead using your own email address.

---

## 2. Lead Capture Assignment

📄 [`lead-capture-assignment.json`](lead-capture-assignment.json) · 14 nodes

**What it does:** receives website form submissions, validates and normalises them, separates invalid, duplicate and new leads across three Google Sheets, and posts an AI-written alert to Slack for every new lead.

```mermaid
flowchart TD
    W["🌐 Webhook: Lead Form Webhook<br/>POST /lead-capture"] --> CV["Clean and Validate Lead"]
    CV --> IV{"Is Lead Valid?"}
    IV -->|"❌ invalid"| SI["Save Invalid Lead"] --> SLI["Slack: Invalid Leads Channel"]
    IV -->|"✅ valid"| RD["Read Existing Valid Leads"]
    RD --> DUP["Check If Duplicate"]
    DUP --> ID{"Is Duplicate?"}
    ID -->|"yes"| SD["Save Duplicate Lead"]
    ID -->|"no"| SV["Save Valid Lead"] --> AG["Slack Message Writer Agent<br/>Claude"]
    AG --> SLA["Slack: Alert Leads Channel"]
```

- **Trigger:** webhook `POST /lead-capture` (production URL `/webhook/lead-capture` once active).
- **Input:** JSON body `{ "name", "email", "phone", "message" }` — `project_details` is also accepted as the message (typical website contact forms).
- **Validation:** name ≥ 2 characters; email matches a standard format; phone contains 7–15 digits. Invalid rows record a `Reason`.
- **Duplicate rule:** a lead is a duplicate **only** when the same email **and** the same normalised message already exist in the valid leads sheet. Same email with a new message, or a new email with the same message, is treated as a new valid lead.
- **Outputs:**
  - Valid leads spreadsheet — `Name`, `Email`, `Phone`, `Message`, `Received At`
  - Duplicate leads spreadsheet — same columns
  - Invalid leads spreadsheet — same columns + `Reason`
  - Slack alert in the leads channel (Claude writes a 3–4 line summary; the email link is appended by the workflow)
  - Slack alert in the invalid-leads channel for rejected submissions

**Setup checklist**

- [ ] Connect Google Sheets OAuth2, Anthropic and Slack OAuth2.
- [ ] Replace `YOUR_VALID_LEADS_SHEET_ID`, `YOUR_DUPLICATE_LEADS_SHEET_ID`, `YOUR_INVALID_LEADS_SHEET_ID`, `YOUR_SLACK_LEADS_CHANNEL_ID`, `YOUR_SLACK_INVALID_LEADS_CHANNEL_ID`.
- [ ] Make sure each spreadsheet has a `Sheet1` tab with the columns above (or reselect the tab).
- [ ] Point your form handler at the production webhook URL and send a test submission.

> The original canvas sticky note is preserved inside the JSON and describes the same seven-step flow.

---

## 3. LinkedIn Enrichment Agent

📄 [`linkedin-enrichment-agent.json`](linkedin-enrichment-agent.json) · 15 nodes

**What it does:** accepts a LinkedIn profile URL, a bare LinkedIn handle, or a name + company domain via webhook or chat, uses three Apify tools to enrich the person, returns a structured reply, and logs the result to Google Sheets when the agent decides it is worth saving.

```mermaid
flowchart LR
    W["Webhook<br/>POST /linkedin-enrichment"] --> EF["Edit Fields"]
    C["💬 Chat Trigger"] --> EF
    EF --> AG["AI Agent<br/>Groq gpt-oss-120b"]
    MEM["Simple Memory<br/>session key"] -.-> AG
    PARSER["Structured Output Parser"] -.-> AG
    T1["Apify: Email by name / domain"] -.-> AG
    T2["Apify: Profile by LinkedIn URL"] -.-> AG
    T3["Apify: Email from LinkedIn handle"] -.-> AG
    AG --> IF{"should_save?"}
    IF -->|"true"| GS["Google Sheets:<br/>Append row"]
    IF --> GS2{"If1"}
    GS --> GS2
    GS2 -->|"true"| RW["Respond to Webhook"]
    GS2 -->|"false"| OUT["Set: output.reply"]
```

- **Triggers:** webhook `POST /linkedin-enrichment` (`responseMode: responseNode`) and the Chat Trigger *When chat message received*. Both normalise the input to `Message`, `session_id` and `Input trigger` (`webhook` or `chat`).
- **Tools (Apify actors):**
  - `pnda~email-finder` — first name + last name + company domain → work email.
  - `reapx~linkedin-profile-scraper` — full LinkedIn URL → profile data.
  - `reapx~linkedin-profile-scraper` — bare handle (the part after `/in/`) → profile, then email lookup.
- **Structured output:** `user_message`, `reply`, `should_save`, `email`, `phone_number`, `hunter_details`.
- **Persistence:** when `should_save` is true, appends `Email`, `Hunter Output`, `Phone`, `User Message`, `AI Output` to `Sheet1`.
- **Model:** Groq `openai/gpt-oss-120b` (temperature 0.7), with buffer memory keyed by session ID.

**Setup checklist**

- [ ] Connect Google Sheets OAuth2 and Groq.
- [ ] Replace `YOUR_SPREADSHEET_ID` and `YOUR_APIFY_API_TOKEN` (three tool nodes).
- [ ] Keep the leading `=` on the `Profile lookup by LinkedIn URL` Authorization header value (`=Bearer YOUR_APIFY_API_TOKEN`).
- [ ] Ensure your Apify account can run both actors.
- [ ] Create `Sheet1` columns `Email`, `Hunter Output`, `Phone`, `User Message`, `AI Output`.

**Known quirk**

`If1` compares `Input trigger` to the string `"true"` instead of `"webhook"`. As exported, the `Respond to Webhook` branch is never reached and the flow falls through to `Edit Fields1`. If you call the webhook and expect a synchronous response, change the right-hand value in `If1` to `webhook`. See the [setup guide](../../docs/setup-guide.md).

---

## 4. Google Maps Scraper No API

📄 [`google-maps-scraper-no-api.json`](google-maps-scraper-no-api.json) · 15 nodes

**What it does:** a manual, no-API-key scraper. It fetches a Google Maps search page, extracts external business website URLs, visits each site, pulls out email addresses with a regex, removes duplicates and appends them to Google Sheets.

```mermaid
flowchart LR
    M["▶️ Manual Trigger"] --> GM["Scrape Google Maps<br/>search page"]
    GM --> EU["Extract URLs"]
    EU --> FG["Filter Google URLs"]
    FG --> RD["Remove Duplicates"]
    RD --> L["Limit: 10"]
    L --> LP["Loop Over Items"]
    LP -->|"each URL"| SS["Scrape Site"]
    SS --> WT["Wait 1 s"]
    WT --> EE["Extract Emails"]
    EE --> LP
    LP -->|"done"| FE["Filter Out Empties"]
    FE --> SO["Split Out: emails"]
    SO --> RD2["Remove Duplicates"]
    RD2 --> SH["Google Sheets:<br/>Append to 'emails'"]
```

- **Trigger:** manual only.
- **Search query:** edit the `Scrape Google Maps` URL — it ships with the sample query `https://www.google.com/maps/search/dentists`.
- **How it works:**
  1. Fetches the Maps search HTML and regex-extracts `https://` links.
  2. Removes Google/schema links and duplicates.
  3. Visits up to **10** websites (`Limit`), one per second (`Wait`), without following redirects.
  4. Extracts email addresses from each page (ignores image file extensions), de-duplicates and appends them to the `emails` tab (column `emails`).
- **Credentials:** Google Sheets OAuth2 on the final node (the original export had no credential attached — select yours after import). The two HTTP requests need none.
- **Placeholders:** `YOUR_SPREADSHEET_ID`.

**Good to know**

- No paid scraping API is used; results depend on the HTML Google returns in your region. Consent pages, CAPTCHAs or markup changes can reduce results.
- Use responsibly: scraped contact data is subject to Google's terms and to privacy/anti-spam laws (GDPR, CAN-SPAM, PECR, etc.).

---

[← All workflows](../README.md) · [Content & Social →](../content-and-social/README.md) · [Customer Operations →](../customer-operations/README.md)
