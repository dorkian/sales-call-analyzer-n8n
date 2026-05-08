# Sales Call Analyzer

![Sales Call Analyzer](cover-image.png)

Automatically transcribe sales calls, extract sentiment and deal stage, and update your CRM with action items—no manual work required.

## Get this template

**Purchase on Gumroad:** https://dorkian.gumroad.com/l/sales-call-analyzer-n8n

Includes: n8n workflows (HubSpot + Pipedrive editions), setup guides, Google Sheets templates, video walkthrough, and 12 months of updates.

## What it does

- **Transcribes recordings** via Otter.ai (free tier: 5 hrs/month; paid: €10–30/month)
- **Analyzes sentiment, deal stage, and next steps** using OpenAI GPT-4o-mini (~€0.05 per call)
- **Auto-updates CRM** (Pipedrive or HubSpot) with deal stage, notes, and 2-day follow-up tasks
- **Logs all results** to Google Sheets for audit trail and performance tracking
- **Sends optional Slack alerts** so your team knows immediately what happened on each call

## Setup

### 1. Choose your CRM

**Pipedrive users:**
1. Go to https://www.pipedrive.com/en/help → Integrations
2. Search for "n8n" and authorize the integration
3. Copy your Pipedrive API token from Settings → Personal Preferences → API

**HubSpot users:**
1. Go to https://app.hubspot.com/l/tools/connected-apps
2. Create a private app with scopes: `crm.objects.contacts.read`, `crm.objects.deals.read`, `crm.objects.deals.write`, `crm.objects.notes.create`, `crm.objects.tasks.create`
3. Copy the private app access token

### 2. Add credentials to n8n

In n8n, click **Credentials** and create:
- **Otter.ai API Key** → https://otter.ai/settings/integrations
- **OpenAI API Key** → https://platform.openai.com/api-keys
- **Pipedrive** (OAuth2) or **HubSpot** (OAuth2) — choose one
- **Google Sheets OAuth2** → https://console.cloud.google.com (create OAuth2 credentials)
- **Slack Webhook URL** (optional) → https://api.slack.com/apps (create app, add incoming webhook)

### 3. Create Google Sheets audit log

1. Create a new Google Sheet named "Call Analyzer Audit"
2. Add headers: `timestamp` | `workflow_name` | `call_id` | `contact_email` | `error_node` | `error_message` | `input_data` | `status`
3. Share the Sheet with the n8n service account email shown in your Google Sheets credential

## How to use

### Trigger the workflow

Send a **POST request** to your workflow's webhook URL with this JSON body:

```json
{
  "call_id": "zoom_12345",
  "recording_url": "https://example.zoom.us/recording/12345.mp4",
  "contact_email": "john.doe@company.com",
  "crm_type": "pipedrive"
}
```

**Field definitions:**
- `call_id`: Unique identifier (e.g., Zoom meeting ID, call timestamp)
- `recording_url`: Public URL to the recording (must be accessible without login)
- `contact_email`: Email of the person on the call (must exist in your CRM)
- `crm_type`: Either `"pipedrive"` or `"hubspot"`

### Expected response (happy path)

```json
{
  "call_id": "zoom_12345",
  "sentiment": "positive",
  "deal_stage": "proposal",
  "action_items": [
    "Send pricing deck by Friday",
    "Schedule follow-up demo",
    "Connect with technical team"
  ],
  "confidence": 92,
  "crm_update_status": "success"
}
```

**Confidence score:**
- **≥ 70%** → Deal stage auto-updated in CRM
- **< 70%** → Action items logged, CRM skipped, flagged for manual review

### Automate with Zapier

If you're using Zoom or Google Meet:
1. Create a new Zap: "Event: Meeting ended" → Webhook POST to n8n workflow URL
2. Map Zoom fields: `recording_download_url` → `recording_url`, `organizer_email` → `contact_email`
3. Set `crm_type: "pipedrive"` (or "hubspot")

## Customization

### Change CRM type

The workflow supports **either Pipedrive or HubSpot**, not both. To switch:

1. In n8n, edit Node 13 (Fetch CRM Contact):
   - **Pipedrive:** Use the Pipedrive node type, search by email
   - **HubSpot:** Use HTTP Request node, call `/crm/v3/objects/contacts/search` endpoint

2. Edit Nodes 14–16 (Update Deal, Add Notes, Create Task) to use the same CRM API

3. Re-test with a valid contact in your chosen CRM

### Make Slack optional

By default, the workflow sends Slack alerts. To disable:

1. Edit Node 17 (Send Slack Notification)
2. Add an IF statement: "Only send if Slack webhook exists"
3. Leave the Slack credential blank to skip alerts

### Adjust transcript timeout

Default: 10 polls × 30 seconds = 5 minutes. To change:

1. Edit Node 5 (Wait node): Set wait time (e.g., 60s instead of 30s)
2. Edit Node 6 (Transcript Ready IF): Change poll count (e.g., 5 polls instead of 10 for 2.5 min timeout)

## Error handling

### "Recording URL inaccessible"

**Cause:** Zoom/Google Meet URL expired or not publicly shared.

**Fix:** In Zoom/Meet settings, ensure recordings are accessible via public link or extend expiration. Re-run the workflow with the new URL.

### "Transcript not ready after 5 minutes"

**Cause:** Otter.ai is slow (rare for short calls, more common for >60 min calls).

**Fix:** Wait 5 more minutes and manually re-run the workflow with the same `call_id`, or check Otter.ai dashboard for processing status.

### "Contact not found in CRM"

**Cause:** The email on the call doesn't exist in your CRM.

**Fix:** Add the contact to your CRM first, then re-run. Or update the `contact_email` field to match an existing contact.

### "OpenAI rate limit"

**Cause:** You've hit OpenAI's API rate limit.

**Fix:** Wait a few minutes and retry. If frequent, consider upgrading your OpenAI plan or batching calls.

### Low confidence sentiment (<70%)

**Cause:** Transcript was vague, short, or unclear.

**Behavior:** Action items are logged, but CRM deal stage is NOT updated. Workflow logs a manual-review flag in Google Sheets.

**Fix:** Review the transcript and action items in Sheets. If they look good, manually update the deal stage in your CRM. Disable the confidence check by editing Node 12.

## Support

All workflow runs are logged to your Google Sheets audit trail. Check the sheet for:
- ✓ Successful runs: sentiment, stage, action items, confidence score
- ❌ Failed runs: error node, error message, timestamp

See a pattern? Check the n8n **Execution History** for detailed error logs.

## Pricing & costs

| Service | Cost | Notes |
|---|---|---|
| Otter.ai | Free (5 hrs/mo) or €10–30/mo | Transcription |
| OpenAI GPT-4o-mini | ~€0.05 per call | 1 call ≈ 100–500 tokens input, ~100 tokens output |
| Google Sheets | Free | Audit log storage (unlimited) |
| Slack | Free | Optional alerts |
| Pipedrive/HubSpot | Your subscription | No extra cost to use in workflow |

**Estimate:** €0.05–0.10 per call (assuming Otter.ai paid tier).

---

**Version:** v1.0.0  
**Last updated:** 2026-05-08
