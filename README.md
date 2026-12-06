# AI Content Repurposing Hub (v1.0)

Turn public blog posts and YouTube videos into ready-to-publish **LinkedIn posts**, **X threads**, and **newsletter drafts** directly inside Google Sheets — powered by **n8n** and **Gemini AI**.

👉 **[Get Instant Access on Polar](https://buy.polar.sh/polar_cl_KUTYqwpoluM0avbIinMV6xxHliMMoTky3G36T2ahVN5)**

---

## How the Workflow Works

![AI Content Repurposing Hub Workflow](workflow-graph.png)

The system is split into two clear stages:

### Stage 1: One-Time Setup (~10 Minutes)
1. **Copy the Google Sheet Template:** Open the `/copy` link provided after purchase to create your own private, editable copy in Google Drive (`Content_Hub` queue tab + `Instructions` reference tab).
2. **Import the n8n Workflow:** Import `ai-content-repurposing-v1.json` into n8n.
3. **Connect Credentials & Sheet:** Connect your Google Gemini API key and Google Sheets account, point the Google Sheets nodes to your copied spreadsheet and `Content_Hub` tab, set the `Ready to Run` filter on `Get Ready Rows`, and save before running.

### Stage 2: Everyday Content Workflow (~5 Minutes Per Batch)
1. **Queue Sources in Google Sheets:** Paste public blog post URLs or YouTube links into `Source_URL`, define `Audience` and `Tone`, and set `Status` to `Ready to Run`.
2. **Trigger Batch Processing in n8n:** Click `Manual Trigger` to process queued rows in **batches of 10** with a short cooldown between batches so you stay in control of pacing and API usage.
3. **Automatic Extraction, Drafting & Quality Checks:**
   - Validates source URLs and skips missing or unreadable links cleanly.
   - Extracts article text from public web pages or uses Gemini to analyze public YouTube videos.
   - Generates tailored copy for **LinkedIn**, **X (Twitter)**, and **Newsletters**.
   - Runs a **Quality Gate** to flag common AI clichés and X posts exceeding 280 characters.
   - Writes drafts, timestamps (`Processed_At`), and status/error notes (`Error_Details`) straight back to `Content_Hub`.
4. **Review & Publish:** Inspect `Draft Ready` rows in `Content_Hub`, edit or polish if needed, and publish.

---

## Output Formats & `Content_Hub` Columns

| Column | Purpose | Filled By |
| :--- | :--- | :--- |
| `Row_ID` | Unique identifier used to match and update rows | Sheet / User |
| `Source_URL` | Public blog article or YouTube video URL | User |
| `Audience` | Target reader group (e.g., B2B founders, marketers, engineers) | User |
| `Tone` | Desired writing voice (e.g., direct, practical, analytical) | User |
| `Status` | Current state (`Ready to Run`, `Draft Ready`, `Error: Source Unreadable`) | User → n8n |
| `LinkedIn_Post` | Drafted LinkedIn post (120–220 words) | n8n / Gemini |
| `X_Thread` | Numbered X thread posts formatted for publishing | n8n / Gemini |
| `Newsletter_Subject` | Drafted newsletter subject line (under 50 characters) | n8n / Gemini |
| `Newsletter_Body` | Drafted newsletter body (100–150 words with 3 bullet points) | n8n / Gemini |
| `Processed_At` | Timestamp when the row finished processing | n8n |
| `Error_Details` | Diagnostic error codes or `[QUALITY_NOTE]` warnings | n8n |

---

## Built-In Error & Quality Visibility

Instead of failing silently, the workflow surfaces clear codes in `Error_Details` so you know what happened and how to fix it—such as `[ERROR_EMPTY_URL]`, `[ERROR_YOUTUBE_UNREADABLE]`, `[ERROR_HTTP_FETCH]`, `[ERROR_PAYWALL]`, `[ERROR_LOGIN_WALL]`, `[ERROR_TOO_SHORT]`, `[ERROR_BAD_SOURCE]`, `[ERROR_API_OVERLOADED]`, `[ERROR_API_CONFIG]`, `[ERROR_INVALID_JSON]`, and `[QUALITY_NOTE]`.

---

## What's Included in Your Purchase
- **n8n Batch Workflow (`ai-content-repurposing-v1.json`)**: Sanitized workflow JSON ready to import into n8n.
- **Google Sheets Content Hub Template (`/copy` link)**: Pre-structured `Content_Hub` and `Instructions` tabs with drop-down controls.
- **15-Minute Plain-English Setup Guide & Quick-Start Links (`.docx`)**: Step-by-step setup guide, workflow diagram, node configuration screenshots, and troubleshooting table.

## Requirements
- An active **n8n** instance (n8n Cloud or self-hosted)
- A **Google account** (for Google Sheets)
- A **Google Gemini API key** (from Google AI Studio)

## Support
Questions or setup help: **kouflowautomations@gmail.com**
