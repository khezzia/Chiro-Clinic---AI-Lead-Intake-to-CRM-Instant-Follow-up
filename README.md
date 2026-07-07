[README.md](https://github.com/user-attachments/files/29751787/README.md)
# Chiro Clinic — AI Lead Intake to CRM + Instant Follow-up

An n8n workflow that turns a website intake form submission into a fully triaged,
CRM-logged lead with an automatic email reply — and a Slack alert to staff when
the lead looks urgent. No lead sits in an inbox waiting for someone to notice it.

## What it does

1. **Captures** every new form submission via webhook.
2. **Normalizes** the raw form payload into clean fields (name, email, phone,
   message, source, patient type, pain severity, SMS consent).
3. **Validates** that the minimum required info is present (name, message, and
   an email or phone) — rejects incomplete submissions with a clear error.
4. **Classifies** the lead with an LLM (GPT-4o-mini) into a category
   (New Patient Inquiry, Existing Patient, Emergency/Pain, Billing/Insurance,
   Price Question, Spam) and an urgency level (High / Medium / Low), plus a
   one-line summary — with a safe fallback if the AI call fails or returns bad JSON.
5. **Filters spam** before it ever touches the CRM.
6. **Upserts the lead into Airtable** (matched on email), so re-submissions
   update the same record instead of creating duplicates.
7. **Routes by urgency**:
   - **High** → sends "call us now" instructions by email, pings staff in
     Slack, and responds to the webhook.
   - **Medium / Low** → sends a standard confirmation email with a booking
     link and responds to the webhook.

## Flow

```mermaid
flowchart LR
    A[New Lead Webhook] --> B[Normalize Lead Data]
    B --> C{Validate Required Fields}
    C -- false --> C1[Respond - Missing Info]
    C -- true --> D[AI Classify Lead]
    D --> E[Parse AI Response]
    E --> F{Is Spam}
    F -- true --> F1[Respond - Spam Ack]
    F -- false --> G[Upsert Lead in CRM]
    G --> H{Route by Urgency}
    H -- High --> I[Send Email - Urgent Care Instructions]
    I --> J[Alert Staff - Urgent]
    J --> K[Respond - Urgent Handled]
    H -- Medium/Low --> L[Send Email - Standard Confirmation]
    L --> M[Respond - Standard Handled]
```

## Nodes

| Node | Type | Purpose |
|---|---|---|
| New Lead Webhook | `webhook` | Receives the POST from the intake form |
| Normalize Lead Data | `set` | Extracts/flattens form fields into a clean schema |
| Validate Required Fields | `if` | Ensures name, message, and email-or-phone are present |
| Respond - Missing Info | `respondToWebhook` | Returns 400 with an error message |
| AI Classify Lead | `openAi` (langchain) | Classifies category, urgency, summary |
| Parse AI Response | `code` | Parses the model's JSON, with safe defaults on failure |
| Is Spam | `if` | Branches spam leads away from the CRM |
| Respond - Spam Ack | `respondToWebhook` | Quiet ack for spam, no downstream action |
| Upsert Lead in CRM | `airtable` | Upserts the lead (matched on email) |
| Route by Urgency | `switch` | Branches on High / Medium / Low |
| Send Email - Urgent Care Instructions | `gmail` | Tells urgent leads to call in immediately |
| Alert Staff - Urgent | `slack` | Notifies staff in Slack for urgent leads |
| Respond - Urgent Handled | `respondToWebhook` | Final response for the urgent path |
| Send Email - Standard Confirmation | `gmail` | Sends confirmation + booking link |
| Respond - Standard Handled | `respondToWebhook` | Final response for the standard path |

## Setup

1. **Import** [`workflows/chiro-lead-intake-to-crm.json`](workflows/chiro-lead-intake-to-crm.json)
   into n8n (Workflows → Import from File).
2. **Connect credentials** for each of the following (the JSON ships with
   placeholder credential references — n8n will prompt you to map real ones
   on import):
   - OpenAI account (for `AI Classify Lead`)
   - Airtable account (for `Upsert Lead in CRM`)
   - Gmail account (for both `Send Email` nodes)
   - Slack account (for `Alert Staff - Urgent`)
3. **Point it at your Airtable base**: open `Upsert Lead in CRM` and select
   your base/table in place of the `YOUR_AIRTABLE_BASE_ID` / `YOUR_AIRTABLE_TABLE_ID`
   placeholders. Expected columns: `Name`, `Email`, `Phone`, `Message`,
   `Source`, `PatientType`, `PainSeverity`, `Category`, `Urgency`, `Summary`,
   `ConsentSMS`, `FollowUpStatus`.
4. **Set your Slack channel** in `Alert Staff - Urgent` in place of
   `YOUR_SLACK_CHANNEL_ID`.
5. **Update the placeholder copy** in the email nodes — clinic name, phone
   number, and booking link (currently a Calendly placeholder) — to match
   your business.
6. **Point your form provider's webhook** (e.g. your website's intake form) at
   the `New Lead Webhook` node's production URL, using path `chiro-new-lead`.
7. **Activate** the workflow.

> The included JSON has credential IDs, base/table/channel IDs, and instance
> metadata replaced with placeholders so it's safe to share/version — you'll
> map your own accounts on import.

## Customization notes

- The AI classification prompt (in `AI Classify Lead`) can be edited to add
  categories or tune urgency rules for your intake questions.
- `Parse AI Response` always falls back to `"Needs Manual Review"` /
  `"Medium"` urgency if the AI call fails, so a lead is never silently
  dropped — route that fallback to a human review queue if you'd like.
- The intake form field-matching in `Normalize Lead Data` looks for fields by
  label (e.g. "full name", "email", "what's going on"/"reason for
  visiting"). Update those label matches if your form uses different wording.

## License

MIT — use and adapt freely.
