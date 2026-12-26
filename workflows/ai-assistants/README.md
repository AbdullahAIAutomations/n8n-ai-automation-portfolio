# 🤖 AI Assistants

Two webhook-driven assistants: a sourced research agent and a voice-call summarizer.

[← All workflows](../README.md) · [Setup guide](../../docs/setup-guide.md) · [Credential checklist](../../docs/credential-checklist.md)

## At a glance

| Workflow | Nodes | Trigger | AI | Outputs | Placeholders |
|---|---:|---|---|---|---:|
| [Perplexity Agent](perplexity-agent.json) | 12 | Webhook `POST /perplexity-agent` | Claude + SerpApi search/news + Think + Calculator | JSON/text response via Respond to Webhook + memory | 0 |
| [Retell Voice Agent](retell-voice-agent.json) | 6 | Webhook `POST /retell-agent` | OpenAI `gpt-5-mini` + structured parser | Google Sheets row + Slack message | 2 |

---

## 1. Perplexity Agent

📄 [`perplexity-agent.json`](perplexity-agent.json) · 12 nodes

**What it does:** answers a question with up-to-date web research. A Claude agent plans with a Think tool, searches Google News and Google (SerpApi), uses a calculator for maths, keeps conversation memory per `user_id`, and returns an answer in the requested style ending with a **Sources** section.

```mermaid
flowchart LR
    W["Webhook<br/>POST /perplexity-agent"] --> CODE["Code in JavaScript<br/>normalise question, user_id, type"]
    CODE --> IF{"If: question exists?"}
    IF -->|"no"| E400["Respond to Webhook1<br/>HTTP 400 + message"]
    IF -->|"yes"| AG["AI Agent"]
    AG --> R200["Respond to Webhook<br/>HTTP 200"]
    TH["Think"] -.-> AG
    CA["Calculator"] -.-> AG
    SP["SerpApi Google Search"] -.-> AG
    GN["SerpApi Google News"] -.-> AG
    MEM["Simple Memory<br/>window 10, keyed by user_id"] -.-> AG
    CL["Anthropic Chat Model"] -.-> AG
```

### Request

`POST /webhook/perplexity-agent` (production) with JSON:

```json
{
  "question": "What were the biggest AI announcements this week?",
  "user_id": "demo-user",
  "type": "Brief"
}
```

- The code node accepts `question` or `questionn` (typo fallback from the original export), plus `user_id` and `type`.
- **Response styles** (`type`): `Brief` (2–4 sentences or ≤5 bullets), `Detailed` (headings, key points, context), `Bullet` / `Bullets` (bullets only), `Simple` / `ELI5` (plain language). Missing or unknown → `Brief`.
- Missing/empty question → HTTP **400** `Please enter a question to continue.` Otherwise the agent's answer is returned via **Respond to Webhook** with HTTP 200.

### Agent behaviours

- Uses **Google News** for breaking and recent events and **Google Search** for background, definitions, prices and other topics; up to 3 searches per question; cross-checks facts and states disagreements.
- Uses the **Calculator** for any maths, percentages or unit conversions.
- Today's date is injected dynamically; the model is asked to date news and time-sensitive facts and to answer in the question's language.
- Memory keeps the last 10 messages per `user_id`.

### Setup checklist

- [ ] Connect **Anthropic** (`Anthropic Chat Model`) and **SerpApi** (both SerpApi tool nodes).
- [ ] Check the exported model selector (`claude-sonnet-5`) and pick a model available to your Anthropic key if needed.
- [ ] Activate the workflow and call the production webhook URL.
- [ ] No placeholders to replace. The webhook path was cleaned from `Plexity-agent` to `perplexity-agent`.

---

## 2. Retell Voice Agent

📄 [`retell-voice-agent.json`](retell-voice-agent.json) · 6 nodes

**What it does:** receives a completed Retell voice-call transcript, extracts the caller's name (only if stated) and a 2–4 sentence plain-English summary, upserts the result in Google Sheets, and posts the summary to Slack.

```mermaid
flowchart LR
    W["Webhook<br/>POST /retell-agent"] --> AG["AI Agent<br/>summarise completed call"]
    O["OpenAI Chat Model<br/>gpt-5-mini"] -.-> AG
    P["Structured Output Parser<br/>user_name + call_summary"] -.-> AG
    AG --> GS["Google Sheets:<br/>Append or update row"]
    GS --> SL["Slack: Send a message"]
```

### Input

`POST /webhook/retell-agent` with a Retell post-call payload containing `body.call.transcript`:

```json
{
  "event": "call_analyzed",
  "call": {
    "transcript": "Agent: Thanks for calling… Caller: Hi, my name is Sam…"
  }
}
```

### Output contract

| Field | Rule |
|---|---|
| `user_name` | The caller's name **only** if they stated it; empty string otherwise (never "Unknown" or the agent's name). |
| `call_summary` | 2–4 sentences in plain business English covering why they called, what they asked for, what the agent told them, and anything left unresolved. No markdown or bullet points. |

- **Google Sheets:** `Sheet1`, columns `Name` and `Call Summary`, append-or-update matched on `Name`.
- **Slack:** posts the `Call Summary` text to your call-summary channel (no link back to the n8n workflow).
- **No Respond to Webhook node:** n8n's default webhook acknowledgement is returned to Retell.

### Setup checklist

- [ ] Connect **OpenAI**, **Google Sheets OAuth2** and **Slack API** (bot token credential; the original export used `slackApi`).
- [ ] Replace `YOUR_SPREADSHEET_ID` and `YOUR_SLACK_CALL_SUMMARY_CHANNEL_ID`.
- [ ] Create the `Sheet1` columns `Name` and `Call Summary`.
- [ ] Activate the workflow, copy the production webhook URL and add it to your Retell agent's post-call webhook configuration.

---

[← All workflows](../README.md) · [← Content & Social](../content-and-social/README.md) · [Reliability →](../reliability/README.md)
