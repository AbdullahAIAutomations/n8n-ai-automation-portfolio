# 🛡️ Reliability

One small workflow that makes every other workflow louder when something breaks.

[← All workflows](../README.md) · [Setup guide](../../docs/setup-guide.md) · [Credential checklist](../../docs/credential-checklist.md)

## At a glance

| Workflow | Nodes | Trigger | Output | Placeholders |
|---|---:|---|---|---:|
| [🚨 Global Error Notifier — Pushover](global-error-notifier-pushover.json) | 4 | Error Trigger | Pushover notification with workflow, node, error and execution link | 1 |

---

## 🚨 Global Error Notifier — Pushover

📄 [`global-error-notifier-pushover.json`](global-error-notifier-pushover.json) · 4 nodes

**What it does:** set this workflow as your n8n **Error Workflow** and any failure in your other workflows sends a Pushover alert to your phone with everything you need to jump straight to the broken execution.

```mermaid
flowchart LR
    E["💥 Error Trigger"] --> F["Format Notification<br/>(Code)"]
    F --> P["Pushover: Send Alert<br/>siren + execution URL"]
```

### Notification contents

The `Format Notification` code node builds:

- **Title:** `❌ FAILED: <workflow name>` (trimmed to Pushover's 250-character title limit)
- **Message body** (trimmed to 1,024 characters):
  - Workflow name and ID
  - Failed node (`lastNodeExecuted`)
  - Error name + message
  - Error description (first 200 characters, when present)
  - Trigger mode (`webhook`, `trigger`, `manual`, …)
  - UTC timestamp (human-readable)
  - Execution number
- **URL:** the execution URL supplied by n8n, falling back to `https://your-n8n.example.com/execution/<id>` — replace the example domain with your own base URL.
- **Sound:** `siren`

### Setup checklist

- [ ] Connect a **Pushover API** credential to `Pushover: Send Alert` (application token + your user key).
- [ ] Replace `YOUR_PUSHOVER_USER_KEY` in the Pushover node (`userKey` field) with your Pushover user key — this is the recipient key, not the application API token.
- [ ] In `Format Notification`, replace `https://your-n8n.example.com` with your n8n base URL (only used as a fallback when n8n doesn't pass an execution URL).
- [ ] In n8n open **Settings → Workflows → Error Workflow** (wording varies by version) and select this workflow.
- [ ] Trigger a deliberate failure in a test workflow that uses this error workflow and confirm the push arrives.

### Priority note

The Pushover node is exported with `priority: 2` (**Emergency**), while the formatter's `priority: 1` value is not wired to the node parameter. Priority 2 is loud and keeps retrying until acknowledged; the canvas sticky note describes High (1). If you don't want emergency retries, set the node's priority to **1 (High)** or **0 (Normal)**.

### Sticky note

The original setup note is preserved inside the JSON (`📋 Setup Notes`).

---

[← All workflows](../README.md) · [← AI Assistants](../ai-assistants/README.md)
