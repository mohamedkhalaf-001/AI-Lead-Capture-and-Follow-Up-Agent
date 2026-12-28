# AI Lead Capture & Instant Follow-Up Agent (n8n)

An end-to-end lead intake and follow-up automation built with **n8n**, **Google Sheets**, **Gmail**, and an **LLM**. It captures incoming website enquiries via webhook, deduplicates repeat submissions, qualifies lead urgency, logs everything to a CRM sheet, and creates a personalized **approval-first Gmail draft** so enquiries never sit unanswered.

![n8n Workflow Canvas](./canvas.jpeg)

## Problem
Agencies and service businesses frequently lose warm leads when website contact-form enquiries sit unread in shared inboxes. At the same time, blind AI auto-replies risk embarrassing mistakes or sending duplicate emails if a prospect submits a form twice.

## Architecture
```text
1. Lead Form Webhook (POST)
   └── 2. Check Existing Lead (Google Sheets Lookup)
       └── 3. Is New Lead? (If Node)
           ├── FALSE (Duplicate) ── Stop (No duplicate row or draft)
           └── TRUE (New Lead)
               └── 4. AI Qualify & Draft (LLM)
                   └── 5. Parse AI Output (Code / JS)
                       └── 6. Log Lead to CRM (Google Sheets Append)
                           └── 7. Create Gmail Draft (Human-in-the-Loop)
```

## Key Production Safeguards
* **Deduplication Check:** Queries the `Leads` sheet by `email` before calling the LLM—preventing duplicate CRM rows, wasted API tokens, and double replies on repeat submissions.
* **Human-in-the-Loop Drafts:** Stops at a **Gmail Draft** rather than auto-sending, allowing quick 1-click review while cutting response time to seconds.
* **Safe JSON Parsing:** A JavaScript **Code** node strips accidental markdown fences from the LLM output before mapping fields downstream.
* **Empty-Row Safety:** `Always Output Data` is enabled on the lookup node so brand-new leads don't halt execution when zero rows match.

## Repository Files
* `workflow.json` — Importable n8n workflow export (credentials stripped).
* `sample-payload.json` — Mock website enquiry payload for instant testing.
* `canvas.png` — Screenshot of the complete n8n workflow canvas.
* `README.md` — Project overview and setup instructions.

## Setup Instructions

### 1. Create the Google Sheet
Create a Google Sheet named **`AI Lead CRM`**, rename the first tab to **`Leads`**, and add these column headers in Row 1:

`timestamp` | `name` | `email` | `company` | `message` | `urgency` | `summary` | `status`

### 2. Import the Workflow
1. Open n8n and create a new workflow.
2. Click the menu (`...`) in the top-right corner → **Import from File** → select `workflow.json`.

### 3. Connect Credentials
Update the credentials in the following nodes:
* **Google Sheets** (`2. Check Existing Lead` & `6. Log Lead to CRM`) — Link your Google account and select `AI Lead CRM` → `Leads`.
* **LLM** (`4. AI Qualify & Draft`) — Connect your OpenAI / Gemini / Groq chat model credential.
* **Gmail** (`7. Create Gmail Draft`) — Connect your Gmail account.

### 4. Test the Webhook
1. Open **`1. Lead Form Webhook`**, copy the **Test URL**, and click **Listen for test event**.
2. Send a test `POST` request using `sample-payload.json` (or `curl`):

```bash
curl -X POST "YOUR_N8N_TEST_URL" \
  -H "Content-Type: application/json" \
  -d @sample-payload.json
```

*(On Windows 11 CMD, use `curl.exe --ssl-revoke-best-effort` if you encounter Schannel revocation errors.)*

### 5. Verify Edge Cases
* **First run (New Lead):** Routes down **True**, logs the lead to `Leads` with `urgency` and `summary`, and creates a personalized draft in Gmail **Drafts**.
* **Second run (Same Email):** Routes down **False** and stops cleanly—no duplicate row or draft is created.

## Potential Next Steps (v2)
* Add an **Error Trigger** workflow to log failed executions and alert Slack/Telegram.
* Add a dedicated `Logs` tab keyed on contact email/ID for audit trails and ROI reporting.
* Send a Slack notification with the lead summary and a direct link to the Gmail draft.

## Author
Built by **Mohamed Khalaf** — AI Automation & n8n Workflows
