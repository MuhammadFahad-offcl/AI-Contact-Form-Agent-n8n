# AI Contact Form Outreach Agent

An automated n8n workflow that ingests website URLs, scrapes contact forms, uses OpenAI to dynamically map form fields, submits outreach messages, and logs results to Google Sheets.

## Features

* **Batch URL Processing:** Reads and loops through target website URLs extracted from uploaded files or Google Drive.
* **Automated Form Scraping:** Extracts page structures, field labels, required fields, and button triggers.
* **LLM Field Mapping:** Uses OpenAI (`gpt-4o-mini`) to intelligently map standardized sender information to custom form fields.
* **Output Sanitization:** Strips Markdown formatting from LLM responses to ensure valid JSON payloads.
* **Smart Status Routing:** Separates results into `SUCCESS_CONFIRMED`, `SUBMISSION_UNCERTAIN`, `RATE_LIMITED`, and `CAPTCHA`/errors.
* **Google Sheets Logging:** Automatically logs successful and failed submissions for easy audit trailing.

## Workflow Architecture

1. **Ingestion:** Downloads URL list file and batches links into an execution loop.
2. **Step 1 (Scrape):** Requests form fields and required parameters from target URLs.
3. **Step 2 (Map):** Passes form fields and sender payload (e.g., name, email, template message) to OpenAI to generate mapped key-value pairs.
4. **Step 3 (Submit):** Submits the formatted payload back to the form handler.
5. **Route & Log:** Checks the response status code, applies delay logic on rate limits, and writes execution status to Google Sheets.

## Prerequisites

* **n8n Instance:** v1.0+
* **OpenAI API Credential:** Configured in n8n for the `@n8n/n8n-nodes-langchain.openAi` node.
* **Google OAuth2 Credentials:** Configured in n8n for Google Drive and Google Sheets integrations.

## Quick Start

1. **Import:** Import the workflow JSON into your n8n canvas.
2. **Authenticate Nodes:**
   * Select your OpenAI API credential in **Step 2: LLM Field Mapping**.
   * Select your Google Sheets credential in the **Log Failure to Sheets** and **Log Success to Sheets** nodes.
3. **Configure Target Sheet:**
   * Open the Google Sheets logging nodes and replace `YOUR_GOOGLE_SHEET_ID` with your actual Sheet ID.
   * Ensure your sheet tab name matches `Form Submission Log` (or update it accordingly).
4. **Customize Sender Details:** Update default sender details (name, email, phone, company, message template) in the **Edit Fields** node.
5. **Execute:** Click **Execute workflow** or trigger via schedule/webhook.
