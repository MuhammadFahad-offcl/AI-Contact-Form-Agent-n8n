# AI Contact Form Outreach Agent

An n8n workflow that sends outreach through website contact forms. It reads a list of URLs, asks a form service to find each contact form, lets an LLM map your sender details onto that form's fields, submits it, and logs every result to Google Sheets.

> **Read this first:** the workflow does not scrape or submit forms by itself. Steps 1 and 3 call a separate **form service** (an HTTP API) that is **not included in this repo**. See [Prerequisites](#prerequisites) for the contract it must follow.

## How it works

```mermaid
flowchart TD
    Start([Execute workflow]) --> Drive[Download URL list from Google Drive]
    Drive --> Split[Split into one URL per line]
    Split --> Loop{{Loop over URLs}}
    Loop -->|next URL| Wait[Wait] --> Scrape["Step 1: Scrape form<br/>(form service)"]
    Scrape --> Found{Form found?}
    Found -->|no| Fail[(Log failure to Sheets)]
    Found -->|yes| Sender[Edit Fields: sender details]
    Sender --> Map["Step 2: LLM maps<br/>sender data to form fields"]
    Map --> Parse[Parse the LLM's JSON]
    Parse --> Submit["Step 3: Submit form<br/>(form service)"]
    Submit --> Route{Route by status}
    Route -->|SUCCESS_CONFIRMED<br/>SUBMISSION_UNCERTAIN| Ok[(Log to Sheets)]
    Route -->|rate limited| Pause[Wait 5 min]
    Route -->|FORM_NOT_FOUND<br/>BOT_PROTECTION<br/>VALIDATION_FAILED| Fail
    Ok --> Loop
    Fail --> Loop
    Pause --> Loop
```

1. **Ingest:** downloads a text file of URLs (one per line) from Google Drive and turns each line into an item.
2. **Scrape (form service):** asks the form service for the page's form fields and which are required. If no form is found, the URL is logged as a failure.
3. **Map (LLM):** sends the fields and your sender details to OpenAI and asks for a JSON object of field values. A code step strips any Markdown the model wraps around it so the JSON parses.
4. **Submit (form service):** submits the mapped values and returns a status.
5. **Route and log:** confirmed and uncertain submissions go to the success log (so you can review the uncertain ones), failures go to the failure log, and rate-limited sites trigger a pause before the loop continues.

## Result statuses

| Status | What the workflow does |
| --- | --- |
| `SUCCESS_CONFIRMED` | Logs it as sent |
| `SUBMISSION_UNCERTAIN` | Logs it in the same sheet so you can check it by hand |
| rate limited | Waits, then moves on to the next URL |
| `FORM_NOT_FOUND`, `BOT_PROTECTION`, `VALIDATION_FAILED` | Logs a failure. The workflow does not try to get past bot protection or CAPTCHAs |

## Prerequisites

- **n8n** (v1.0 or newer).
- **A form service (not included).** Steps 1 and 3 are HTTP Request nodes that must return JSON:
  - `POST` to Step 1 with `{"url": "<site>", "wait_extra_ms": 0}`. It returns the page's form fields, which are required, and a `status` field. The workflow continues only when `status` is `FORM_DISCOVERED`.
  - `POST` to Step 3 with `url`, `field_mapping` (a JSON string) and `controls` (a JSON string). It submits the form and returns one of the statuses above.
- **OpenAI credential** in n8n, used by the Step 2 node.
- **Google OAuth2 credentials** in n8n for Google Drive (reading the URL list) and Google Sheets (logging).

## Setup

1. **Import** `AI Contact Form Outreach.json` into n8n (Workflows, Import from File).
2. **Point the HTTP nodes at your form service:** set the URL in **Step 1: Scrape Form** and **Step 3: Submit Form**.
3. **Connect credentials:** OpenAI in **Step 2: LLM Field Mapping**, where you also pick the model (it was designed around `gpt-4o-mini`, which only needs a small summary of each form), Google Drive in **Download file**, Google Sheets in both logging nodes.
4. **Choose the files:** select your URL list in **Download file**, and your spreadsheet and a tab (for example `Form Submission Log`) in **Log Success to Sheets** and **Log Failure to Sheets**. Map the columns you want to record.
5. **Set the sender details** (first and last name, email, phone, company, message template) in the **Edit Fields** node.
6. **Set the delays.** The **Wait** node spaces out the sites and **Wait 5 min (Rate Limited)** pauses after a rate limit. Adjust both to suit the sites you contact.
7. **Run** with **Execute workflow**, or add a schedule or webhook trigger.

No credentials or sheet IDs are stored in this repo.

## Limitations

- It depends on a form service you must supply, so it cannot run on its own.
- The LLM writes the field values. Review a batch of results before sending at scale.
- Several nodes retry on failure, but there is no error workflow, so a persistent failure in the form service stops the run. Add one before running unattended.
- Only text contact forms are handled. Sites behind bot protection are logged as failures and skipped.

## Responsible use

Only send outreach where it is allowed. Respect each website's terms, honour opt-out requests, and follow the anti-spam and data-protection rules that apply to you and to the recipient.

## Related

- [WhatsApp Appointment Agent](https://github.com/MuhammadFahad-offcl/WhatsApp-Appointment-Agent-n8n): a customer-facing n8n agent for bookings.
- [n8n Automation Hub](https://github.com/MuhammadFahad-offcl/N8N-Automation-Hub): more importable workflows.

## License

MIT. See [LICENSE.txt](LICENSE.txt).
