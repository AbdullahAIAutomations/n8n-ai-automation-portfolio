# 🎬 Content & Social

Six workflows for content production: repurpose one blog post across four platforms, run an Instagram inspiration → original idea → publishing pipeline, and automate long-form writing.

[← All workflows](../README.md) · [Setup guide](../../docs/setup-guide.md) · [Credential checklist](../../docs/credential-checklist.md)

## At a glance

| Workflow | Nodes | Trigger | Services | Unique placeholders |
|---|---:|---|---|---:|
| [Content Repurposing Workflow](content-repurposing-workflow.json) | 37 | Manual | RSS · Claude · Cloudflare SDXL Lightning · ImgBB · Airtable · Telegram | 8 |
| [Generalized Instagram Refinement Agent](generalized-instagram-refinement-agent.json) | 17 | Daily 10:00 + Manual | Google Sheets · OpenAI vision · Cloudflare FLUX.1 [schnell] | 4 |
| [Instagram Post Scraper](instagram-post-scraper.json) | 9 | Every 2 days 07:00 + Manual | Apify · Google Sheets | 2 |
| [Instagram Video Publisher Workflow](instagram-video-publisher-workflow.json) | 38 | Manual + 2 daily schedule triggers | Google Sheets · OpenAI · Cloudinary · Facebook Graph API | 2 |
| [WordPress Blog Writing Agent](wordpress-blog-writing-agent.json) | 17 | Daily 09:00 | Google Sheets · SerpApi · OpenAI · WordPress REST · Pushover | 1 |
| [Script Generation Agent](script-generation-agent.json) | 9 | Daily 06:00 | Google Sheets · OpenAI · Google Docs · Pushover | 1 |

---

## 📱 The Instagram content engine

Three of these workflows are designed to hand off through Google Sheets:

```mermaid
flowchart LR
    A["📥 Instagram Post Scraper"] -->|"upserts image posts"| S1[("Posts tab<br/>in YOUR_SPREADSHEET_ID")]
    S1 --> B["🧠 Generalized Instagram<br/>Refinement Agent"]
    B -->|"upserts prompts + images"| S2[("Refined_Ideas tab<br/>in YOUR_OUTPUT_SPREADSHEET_ID")]
    S2 -.->|"copy/map rows into the publisher's Sheet1,<br/>set Status = Ready"| C["🚀 Instagram Video<br/>Publisher Workflow"]
    C -->|"single · carousel · Reel"| IG["📸 Instagram"]
```

**How the handoff works**

1. **Scraper → `Posts`** — saves normalized image posts with `id`, `displayUrl`, caption, hashtags, etc.
2. **Refiner reads `Posts` → writes `Refined_Ideas`** — for each new post it analyzes the image with OpenAI vision, generates a fresh image with Cloudflare FLUX, and upserts a row whose `Notes` are already formatted as `Prompts:` / `Alt Texts:` / `Source Caption:` for the publisher.
3. **Publisher reads `Sheet1`** — its lookup nodes point at `Sheet1` in `YOUR_SPREADSHEET_ID` and filter on `Status = Ready`. Before the publisher can pick up refined rows, copy or map `Refined_Ideas` into `Sheet1` (headers in the publisher's sticky notes), keep `Content ID` aligned, and set `Status = Ready`.

> **Why the manual step?** The refiner marks fresh rows `Ready for Image Generation`, and it writes a trailing-space column named `Content ID ` plus `Refined_Ideas` as the target tab. The publisher expects `Sheet1` and `Status = Ready`. That gap is intentional review space: you decide which ideas actually get published. If you want full automation, point the publisher's five Google Sheets nodes at `Refined_Ideas` and change `Ready for Image Generation` → `Ready`.

---

## 1. Content Repurposing Workflow

📄 [`content-repurposing-workflow.json`](content-repurposing-workflow.json) · 37 nodes (including 7 sticky-note guides)

**What it does:** reads your blog's RSS feed, opens the newest article, extracts its text, and fans it out to four parallel platform lanes. Each lane has its own Claude writer, structured formatter, Cloudflare image, ImgBB public link, Airtable draft and a Telegram message.

```mermaid
flowchart LR
    M["▶️ Manual Start"] --> RSS["Read RSS"]
    RSS --> FA["Fetch Article"] --> TX["Extract Text"] --> LP["Latest Post<br/>(Limit 1)"]
    LP --> WR["4 parallel Claude writers<br/>Instagram · Facebook · X · LinkedIn"]
    WR --> IM["4 Cloudflare images<br/>@cf/bytedance/stable-diffusion-xl-lightning"]
    IM --> UP["4 ImgBB uploads<br/>(public image URLs)"]
    UP --> AT["4 Airtable draft tables<br/>(one per platform)"]
    AT --> TG["Telegram Alert<br/>(one message per saved post)"]
```

- **Trigger:** Manual Start.
- **Input:** `Read RSS` — replace the sample feed URL `https://your-blog.example.com/feed/` with your blog's RSS feed.
- **Processing:** `Latest Post` keeps one item; each writer returns a fixed structured format: title, post text, hashtags and an image prompt. Images are generated with Cloudflare Workers AI (`@cf/bytedance/stable-diffusion-xl-lightning`), uploaded to ImgBB, and the public link is added to Airtable.
- **Outputs:** one row per platform in four Airtable tables with fields `Title`, `Post Content`, `Hashtags`, `Image Prompt`, `Image URL`, `Blog URL`; plus a Telegram message for each saved draft.
- **Credentials to connect:** Anthropic (4 model nodes), Airtable OAuth2 (4 nodes), Cloudflare API (predefined credential on the 4 image nodes), Telegram (attach your own — none was attached in the export).
- **Placeholders:** `YOUR_AIRTABLE_BASE_ID`, `YOUR_AIRTABLE_INSTAGRAM_TABLE_ID`, `YOUR_AIRTABLE_FACEBOOK_TABLE_ID`, `YOUR_AIRTABLE_X_TABLE_ID`, `YOUR_AIRTABLE_LINKEDIN_TABLE_ID`, `YOUR_CLOUDFLARE_ACCOUNT_ID` (×4), `YOUR_IMGBB_API_KEY` (×4), `YOUR_TELEGRAM_CHAT_ID`.

---

## 2. Generalized Instagram Refinement Agent to Google Sheets

📄 [`generalized-instagram-refinement-agent.json`](generalized-instagram-refinement-agent.json) · 17 nodes

**What it does:** turns scraped Instagram posts into original, publication-ready content ideas. It downloads each post's image, asks OpenAI vision to study it, generates an original image prompt, renders a new image with Cloudflare FLUX.1 [schnell], and upserts a normalized row for your publishing queue.

```mermaid
flowchart LR
    T["⏰ Daily 10:00<br/>or Manual Test Trigger"] --> CFG["Set: Editable Configuration"]
    CFG --> EX["Read existing IDs +<br/>scraped Posts tab"]
    EX --> SEL["Select unprocessed posts<br/>(batch_limit = 5)"]
    SEL --> LOOP{"Loop: one post"}
    LOOP --> DL["Download display image"]
    DL --> VI["Analyze image<br/>OpenAI vision → original prompt"]
    VI --> FLUX["HTTP: Cloudflare FLUX.1 [schnell]<br/>generates new image"]
    FLUX --> NRM["Normalize refined idea"]
    NRM --> UP["Upsert Refined_Ideas<br/>(match on Content ID)"]
    UP --> W["Wait: rate-limit cushion"] --> LOOP
```

- **Triggers:** daily at 10:00 (instance timezone) + Manual Test Trigger.
- **Source:** `YOUR_SOURCE_SPREADSHEET_ID` → tab `Posts` (compatible with the Instagram Post Scraper output; reads `id` / `post_id` and `displayUrl` / `display_url`).
- **Output:** `YOUR_OUTPUT_SPREADSHEET_ID` → tab `Refined_Ideas`. Columns written: `Content ID ` *(trailing space in the mapping)*, `Idea Title`, `Content Type` (`single_image` or `carousel`), `Platform`, `Target Audience`, `Key Message`, `Keywords`, `Content Pillars`, `Draft Link`, `Assets Link`, `Tags`, `Status`, `Notes`.
- **Status:** `Ready for Image Generation`, or `Needs Review - Missing Prompt` when no usable prompt came back.
- **`Notes` format:** `Prompts:` / `Alt Texts:` / `Source Caption:`, using `---SLIDE---` between slides — ready for the Publisher's parser.
- **Editable config:** `Set: Editable Configuration` holds `source_sheet_name` (`Posts`), `output_sheet_name` (`Refined_Ideas`), `batch_limit` (5), `openai_model` (`gpt-4o`), `temperature` (0.7), blank `brand_*` fields for your voice/guidelines, and `prompt_separator` (`---SLIDE---`).
- **Credentials to connect:** Google Sheets OAuth2 (3 nodes), OpenAI (1 vision node `Analyze image`).

**Good to know**

- The HTTP node named `OpenAI: Refine Instagram Idea from Image` does **not** call OpenAI — it is the Cloudflare FLUX image-generation request (`YOUR_CLOUDFLARE_ACCOUNT_ID` in the URL, `Bearer YOUR_CLOUDFLARE_API_TOKEN` in the header). The OpenAI vision call is the `Analyze image` node.
- **Dedupe quirk:** `Google Sheets: Read Existing Refined Ideas` is wired to `YOUR_SOURCE_SPREADSHEET_ID` / `Posts` in this export, and `Code: Store Existing Idea IDs` only counts `source_post_id` / `Source Post ID` columns. Because the scraper's `Posts` tab only has `id`, nothing is treated as already refined as exported and the same posts can be picked up again on later runs. To fix it, point that node at your output tab and add a `source_post_id` column (or update the code to read `Content ID `, which the upsert writes from `source_post_id`). The upsert itself matches on `Content ID `, so a repeated post updates the same row rather than creating a duplicate.

---

## 3. Instagram Post Scraper

📄 [`instagram-post-scraper.json`](instagram-post-scraper.json) · 9 nodes

**What it does:** runs the Apify Instagram Scraper for a list of profiles and upserts the image posts into a Google Sheets inspiration feed.

```mermaid
flowchart LR
    SCH["⏰ Every 2 days 07:00"] --> EF["Edit Fields<br/>Page Link list"]
    MAN["▶️ Manual trigger"] --> EF
    EF --> SO["Split Out<br/>one profile per item"] --> LP{"Loop Over Items"}
    LP --> AP["Apify Post Scrapper<br/>apify~instagram-scraper"]
    AP --> FLT["Filter<br/>type = Image"]
    FLT --> GS["Google Sheets:<br/>append or update row in Posts"]
    GS --> LP
```

- **Triggers:** every 2 days at 07:00 (instance timezone) + manual.
- **Profiles:** edit `Edit Fields` → `Page Link` array. Replace the sample `https://www.instagram.com/example_profile_1/?hl=en` and `example_profile_2` URLs.
- **Apify call:** `apify~instagram-scraper` run-synchronously with `resultsType: posts` and `resultsLimit: 3` per profile. Token goes in the `Authorization: Bearer YOUR_APIFY_API_TOKEN` header.
- **Filter:** keeps only posts with `type = "Image"`.
- **Sheet:** `YOUR_SPREADSHEET_ID` → tab `Posts`; upserts matched on `id`. Columns: `id`, `shortCode`, `caption`, `hashtags`, `url`, `dimensionsHeight`, `dimensionsWidth`, `displayUrl`, `alt`, `timestamp`, `ownerUsername`.
- **Credentials to connect:** Google Sheets OAuth2 (1 node). Apify uses the header placeholder, not an n8n credential.

---

## 4. Instagram Video Publisher Workflow

📄 [`instagram-video-publisher-workflow.json`](instagram-video-publisher-workflow.json) · 38 nodes

**What it does:** reads a queued row from Google Sheets and publishes to Instagram through the Facebook Graph API. It handles three formats: a single image post, a 3-slide carousel (images generated by OpenAI and hosted on Cloudinary), or a Reel from a video URL already in Cloudinary.

```mermaid
flowchart TB
    M["▶️ Manual Test Trigger"] --> GR["Sheets: Get Ready Row<br/>Status = Ready"]
    S1["⏰ Schedule: image lane"] --> GR
    GR --> PS["Set: Parse Sheet Row"] --> RC{"Route: Carousel?"}

    RC -->|"no · single image"| SI1["OpenAI: Generate Image1<br/>→ Cloudinary upload"]
    SI1 --> IC1["Graph API: create media container"] --> W1["Wait 60 s"] --> P1["Graph API: publish"] --> G1["Get permalink"] --> U1["Sheets: Update Posted Single"]

    RC -->|"yes · 3-slide carousel"| CI["OpenAI: generate 3 images<br/>→ 3 Cloudinary uploads"]
    CI --> CC["Graph API: create 3 child containers"] --> W2["Wait 90 s"] --> CP["Create parent carousel container"] --> W3["Wait 60 s"] --> P2["Publish carousel"] --> G2["Get permalink"] --> U2["Sheets: Update Posted Carousel"]

    S2["⏰ Schedule: Reel lane"] --> GV["Sheets: Get Ready Video Row<br/>Status = Ready"]
    GV --> PV["Set: Parse Video Row"] --> RV["Graph API: create REELS container<br/>Assets Link = public .mp4 URL"]
    RV --> W4["Wait 300 s"] --> CK["Check container status"] --> PR["Publish Reel"] --> G3["Get permalink"] --> U3["Sheets: Update Posted Video"]
```

**Queue sheet**

- `YOUR_SPREADSHEET_ID` → tab `Sheet1`.
- Input headers (detailed in the two sticky notes): `Content ID`, `Idea Title`, `Content Type`, `Target Audience`, `Key Message`, `Keywords`, `Content Pillars`, `Author/Assignee`, `Reviewer`, `Draft Link`, `Assets Link`, `Due Date`, `Publish Date`, `Target Metrics`, `Campaign`, `Priority`, `Tags`, `Status`, `Notes`.
- What the update nodes actually write back (matched on `Content ID`):
  - **Single:** `row_number`, `Status` (`Posted`), `Assets Link` (the generated Cloudinary image URL), `Publish Date`, `Content ID`.
  - **Carousel:** `row_number`, `Status` (`Posted`), `Assets Link` (the three Cloudinary URLs joined with ` - `), `Draft Link` (permalink), `Publish Date`, `Content ID`.
  - **Reel:** `row_number`, `Status` (`Posted`), `Post Format` (`video`), `Caption`, `Hashtags`, `Assets Link` (video URL), `Draft Link`, `IG Creation ID`, `IG Media ID`, `Instagram URL`, `Publish Date`, `Posted At`, `Content ID`.

**Image lane — single or carousel**

- `Set: Parse Sheet Row` picks the **carousel** path when `Content Type` (or `Content ID`) contains `carousel`; otherwise it publishes a single image using prompt 1 only.
- `Notes` holds the prompts and alt texts, separated by `---SLIDE---`:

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
  slide 2 alt text
  ---SLIDE---
  slide 3 alt text

  Source Caption:
  caption text
  ```

- Caption falls back to `Key Message`, then `Idea Title`, when `Source Caption:` is missing. `Tags` / `Keywords` are appended as hashtags.
- Each image is generated with `gpt-image-1-mini` and uploaded to Cloudinary before Graph API containers are created.

**Reel lane**

- Upload your `.mp4` to Cloudinary, paste the public HTTPS URL into `Assets Link`, set `Content Type` to Video/Reel, and follow the status convention below.
- The workflow creates a `REELS` container, waits 300 seconds, checks `status_code`, publishes, fetches the permalink, and updates the row.

**Setup checklist**

- [ ] Connect **Google Sheets OAuth2** (5 nodes), **Facebook Graph API** (13 nodes), **OpenAI** (4 image nodes) and **Cloudinary** (4 nodes).
- [ ] Install the verified community node package **`n8n-nodes-cloudinary`** before importing.
- [ ] Replace `YOUR_SPREADSHEET_ID` (×5) and `YOUR_IG_BUSINESS_ACCOUNT_ID` (×9 Graph API container/publish nodes). The `Get Permalink` nodes intentionally reuse the ID returned by the previous step.
- [ ] Use an Instagram **Business/Creator** account linked to a Facebook Page, and make sure Cloudinary image/video URLs are publicly reachable over HTTPS.

**Quirks to know about**

- **Status filter:** in this export both `Google Sheets: Get Ready Row` and `Google Sheets: Get Ready Video Row` filter `Status = Ready`, even though the Reel sticky note says to set `Status = Ready Video`. Pick one convention; if you use `Ready Video`, update the filter on `Google Sheets: Get Ready Video Row`.
- **Schedule labels vs stored hours:** the nodes are named `Schedule: EveryDay 9 AM` and `Schedule: EveryDay 8 AM`, while the stored trigger hours are 07:00 and 08:00. Check the rule inside each Schedule Trigger and align it with your instance timezone.
- **Output columns differ from the sticky note:** the `Setup Notes` sticky note lists a longer set of output headers (`Post Format`, `Caption`, `Hashtags`, `Image Prompts`, `Alt Texts`, `Generated Image URLs`, `IG Creation ID`, `IG Media ID`, `Instagram URL`, `Posted At`). In the exported workflow only the Reel lane writes the full set; the single lane saves the Cloudinary image URL in `Assets Link` and doesn't store the Graph API media ID/permalink, and the carousel lane writes the three generated URLs to `Assets Link` and the permalink to `Draft Link`. Add the extra columns/expressions if you want them recorded for every format.
- **Old sticky-note title:** `Setup Notes` still starts with the workflow's original name, *Instagram Gemini Post Agent*; the workflow no longer calls Gemini (OpenAI generates images).

---

## 5. WordPress Blog Writing Agent

📄 [`wordpress-blog-writing-agent.json`](wordpress-blog-writing-agent.json) · 17 nodes

**What it does:** takes a `Status = Ready` blog brief from Google Sheets, researches the topic with SerpApi, writes an SEO-structured article with OpenAI, generates a featured image, uploads it to WordPress, creates a draft post, and updates the sheet.

```mermaid
flowchart LR
    T["⏰ Daily 09:00"] --> GS["Google Sheets:<br/>Get rows"]
    GS --> VAL["Validate idea<br/>(Topic · Primary Keyword · Ready)"]
    VAL --> IF{"Idea found?"}
    IF -->|"no"| P0["Pushover: Push a message"]
    IF -->|"yes"| SP["Serp search<br/>SerpApi Google"]
    SP --> RS["Build research brief<br/>(news · top pages · PAA · related)"]
    RS --> AG["AI Agent + Structured Output<br/>OpenAI gpt-4o"]
    AG --> IMG["Generate featured image<br/>gpt-image-1-mini"]
    IMG --> UPM["POST /wp-json/wp/v2/media"]
    UPM --> CRT["POST /wp-json/wp/v2/posts<br/>(status = draft)"]
    CRT --> OK{"status = draft?"}
    OK -->|"yes"| UPD["Google Sheets:<br/>Update row (Status = Done)"]
    UPD --> P2["Pushover: Push a message2"]
    OK -->|"no"| P1["Pushover: Push a message1"]
```

- **Trigger:** daily at 09:00 (instance timezone).
- **Input sheet:** `YOUR_SPREADSHEET_ID` → tab `Sheet1`. Required headers: `Topic`, `Primary Keyword`, `Status` (`Ready`). Optional headers used by the brief/research: `Secondary Keywords`, `Search Intent`, `Target Audience`, `Tone / Style`, `Word Count`, `Blog Type`, `Internal Links`, `Publish Date`, `Category`, `SEO Title`, `Meta Description`, `Slug`, `Tags`, `Featured Image Prompt`, `Featured Image ID`.
- **Research:** SerpApi Google search (`engine=google`, `num=10`) on the primary keyword; the code node summarizes organic results, top stories, People Also Ask and related searches.
- **Writing:** `gpt-4o` agent with a structured parser (title, slug, meta description, final content, image prompt, etc.). The featured image is generated with `gpt-image-1-mini`.
- **WordPress calls:** media upload to `https://your-blog.example.com/wp-json/wp/v2/media` (HTTP Basic Auth with a WordPress Application Password), then draft creation at `https://your-blog.example.com/wp-json/wp/v2/posts`.
- **Sheet update:** matches on `Topic` and writes `Status` (`Done`), `Publish Date`, `Final Content`, `WP Post ID`, `Draft URL`, `Created At`, `Featured Image ID`, `Featured Image Prompt`.
- **Credentials to connect:** Google Sheets OAuth2 (2 nodes), OpenAI (2 nodes), HTTP Query Auth for SerpApi (`Serp search`; query parameter `api_key`), HTTP Basic Auth for WordPress (2 HTTP nodes), Pushover (3 nodes — none were attached in the export).

**Good to know**

- Replace `your-blog.example.com` in `HTTP Request` and `HTTP Request1` with your WordPress domain.
- **Sample copy to edit:** the media upload sends `Content-Disposition: attachment; filename="new-ai-models-october-2026.png"`, and `HTTP Request1` sets the fixed excerpt `"Every major AI model released in October 2026 in one place."` Make both dynamic or update them for your content.
- **Pushover nodes are unwired content-wise:** all three Pushover nodes have empty message/title fields in this export (and no credential). Connect your Pushover credential and configure the notification text you want, or delete the nodes if you don't need alerts.

---

## 6. Script Generation Agent

📄 [`script-generation-agent.json`](script-generation-agent.json) · 9 nodes

**What it does:** reads every `Status = Ready` row from Google Sheets, asks an OpenAI agent to write a POV short-form tech video script at the requested word count, saves it as a Google Doc, writes the Doc link back to the sheet, and sends a Pushover notification.

```mermaid
flowchart LR
    T["⏰ Daily 06:00"] --> GS["Google Sheets:<br/>Get rows where Status = Ready"]
    GS --> L["Limit<br/>(no cap set in export)"]
    L --> AG["AI Agent<br/>OpenAI gpt-5-mini"]
    AG --> DOC["Google Docs:<br/>Create a document"]
    DOC --> TXT["Google Docs:<br/>Insert script text"]
    TXT --> UPD["Google Sheets:<br/>Update row (match Title)"]
    UPD --> PO["Pushover:<br/>priority 1 · script ready"]
```

- **Trigger:** daily at 06:00 (instance timezone).
- **Input sheet:** `YOUR_SPREADSHEET_ID` → tab `Sheet1`, filtered on `Status = Ready`. Columns used: `Title`, `Word` (target spoken word count). The `Limit` node has no maximum configured, so all Ready rows are processed.
- **Writer:** `gpt-5-mini` agent with a detailed system prompt for TikTok / Instagram Reels / YouTube Shorts POV tech scripts. Word count applies to spoken lines/narration and is mandatory in the prompt.
- **Outputs:** a new Google Doc per row (titled with the topic; `folderId: "default"` in the export), script inserted into the Doc, then the sheet row updated — match on `Title`, sets `Status = Done` and `Script Link ` *(trailing space in the column mapping)* to the new Doc URL.
- **Notification:** Pushover priority 1, title `Your Social Media Shorts Script is Ready`, message = the generated script text.
- **Credentials to connect:** Google Sheets OAuth2 (2 nodes), Google Docs OAuth2 (2 nodes), OpenAI (1 model node), Pushover (1 node).
- **Placeholder:** `YOUR_SPREADSHEET_ID`.

---

[← All workflows](../README.md) · [← Lead Generation](../lead-generation/README.md) · [Customer Operations →](../customer-operations/README.md) · [AI Assistants →](../ai-assistants/README.md)
