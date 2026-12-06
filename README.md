# AI-Powered Real Estate Lead Intelligence & Sales Automation

An end-to-end AI automation system built with **n8n, Google Gemini, Google Sheets, and Slack** to automate real estate lead validation, qualification, prioritization, CRM management, and follow-up reminders.

## Overview

Real estate businesses receive enquiries from multiple marketing channels. Manually reviewing leads, identifying serious buyers, updating CRM records, and tracking follow-ups can consume significant time.

This project addresses these challenges through two automated workflows:

1. **AI Lead Intelligence:** Validates incoming leads, detects duplicates, uses AI to assess purchase intent, and routes leads to the appropriate sales channels.
2. **Automated Follow-up Reminders:** Monitors follow-up deadlines, notifies sales teams, and updates reminder statuses.

## Architecture

### Workflow 1 — AI Lead Intelligence

```mermaid
flowchart TD
    A[Incoming Lead Webhook] --> B[Validate Lead Data]
    B --> C{Valid Lead?}
    C -->|No| D[Invalid Lead Review]
    C -->|Yes| E[Normalize Lead Identity]
    E --> F{Duplicate Check}
    F -->|Duplicate| G[Stop Processing]
    F -->|New Lead| H[Insert into Data Table]
    H --> I[Prepare Lead for AI]
    I --> J[Google Gemini AI]
    J --> K[Structured Output Parser]
    K --> L[Merge Lead and AI Results]
    L --> M[Format Qualified Lead]
    M --> N{Lead Temperature}
    N -->|HOT| O[HOT Leads Google Sheet]
    N -->|WARM| P[WARM Leads Google Sheet]
    N -->|COLD| Q[COLD Leads Google Sheet]
    O --> R[Slack HOT Notification]
    P --> S[Slack WARM Notification]
    Q --> T[Slack COLD Notification]
```

### Workflow 2 — Automated Follow-up Reminders

```mermaid
flowchart TD
    A[Schedule Trigger - Every 15 Minutes] --> B[Retrieve Pending Leads]
    B --> C[Check Follow-up Deadline]
    C --> D{Deadline Reached?}
    D -->|No| E[Wait for Next Check]
    D -->|Yes| F[Send Slack Reminder]
    F --> G[Update Google Sheets]
    G --> H[Set Status to REMINDER_SENT]
```

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n Cloud | Workflow automation and orchestration |
| JavaScript | Validation, normalization, and data transformation |
| Google Gemini | AI-powered lead qualification |
| Google Sheets | CRM and lead tracking |
| Slack | Sales notifications |
| Webhooks | Lead data ingestion |
| n8n Data Tables | Duplicate lead detection |

## Key Features

### 1. Lead Validation
- Checks mandatory fields.
- Validates email format.
- Validates phone number length.
- Checks minimum and maximum budget consistency.
- Verifies customer contact consent.

### 2. Duplicate Detection
- Normalizes phone numbers.
- Normalizes email addresses.
- Checks existing records using n8n Data Tables.
- Prevents previously identified leads from proceeding through the new-lead processing path.

### 3. AI-Powered Lead Qualification
Google Gemini analyzes lead information and returns structured results:

- Lead temperature: HOT, WARM, or COLD.
- Lead score: 0–100.
- Purchase intent: HIGH, MEDIUM, or LOW.
- Budget suitability.
- Recommended sales action.
- Reasoning behind the classification.

### 4. Automated CRM Management
Qualified leads are automatically stored in separate Google Sheets tabs:

- HOT Leads
- WARM Leads
- COLD Leads

Each record includes customer information, AI analysis, recommendations, and follow-up tracking fields.

### 5. Slack Notifications
Dedicated Slack channels receive notifications based on lead priority:

- `#hot-leads`
- `#warm-leads`
- `#cold-leads`

### 6. Automated Follow-up Management
- Checks pending follow-ups every 15 minutes.
- Compares follow-up deadlines against the current time.
- Sends reminders for due leads.
- Updates successfully processed reminder records to `REMINDER_SENT`.

## Testing and Validation

The system was tested using synthetic real estate lead data.

| Test Scenario | Expected Behaviour |
|---|---|
| Valid lead | Proceeds to AI qualification |
| Missing mandatory fields | Rejected during validation |
| Invalid email | Validation failure |
| Invalid phone number | Validation failure |
| Minimum budget exceeds maximum | Validation failure |
| Contact consent not provided | Validation failure |
| Duplicate phone or email | Stopped by duplicate check |
| HOT lead | Saved to HOT Leads and notified in Slack |
| WARM lead | Saved to WARM Leads and notified in Slack |
| COLD lead | Saved to COLD Leads and notified in Slack |
| Follow-up deadline reached | Slack reminder sent |
| Reminder successfully sent | Status updated to REMINDER_SENT |

Both workflows were executed and tested successfully.

## Project Screenshots

### 1. Main Lead Intelligence Workflow----

![Main Workflow](<Evidence Of workflow/N8N Workflow Evidence/Evidence of AI Real Estate Leads Automate.png>)

### 2. Automated Follow-up Workflow

![Follow-up Workflow](<Evidence Of workflow/N8N Workflow Evidence/Evidence of AI Leads Reminder.png>)

### 3. Data Table — Duplicate Detection

![Data Table](<Evidence Of workflow/N8N Workflow Evidence/Data Table Evidence.png>)

### 4. Google Sheets CRM

**HOT Leads**

![HOT Leads](<Evidence Of workflow/Google Sheet Evidence/Screenshot 2026-12-06 203107.png>)

**WARM Leads**

![WARM Leads](<Evidence Of workflow/Google Sheet Evidence/Screenshot 2026-12-06 203122.png>)

**COLD Leads**

![COLD Leads](<Evidence Of workflow/Google Sheet Evidence/Screenshot 2026-12-06 203141.png>)

### 5. Slack Notifications

![Slack Notifications](<Evidence Of workflow/Slack Notification Evidence/Screenshot 2026-12-06 203215.png>)
![Slack Notifications](<Evidence Of workflow/Slack Notification Evidence/Screenshot 2026-12-06 203223.png>)
![Slack Notifications](<Evidence Of workflow/Slack Notification Evidence/Screenshot 2026-12-06 203234.png>)
![Slack Notifications](<Evidence Of workflow/Slack Notification Evidence/Screenshot 2026-12-06 203331.png>)
![Slack Notifications](<Evidence Of workflow/Slack Notification Evidence/Screenshot 2026-12-06 203350.png>)
![Slack Notifications](<Evidence Of workflow/Slack Notification Evidence/Screenshot 2026-12-06 203405.png>)
![Slack Notifications](<Evidence Of workflow/Slack Notification Evidence/Screenshot 2026-12-06 203424.png>)
### 6. Execution Results

![Main Execution](<Execution Results/Screenshot 2026-12-06 204309.png>)
![Main Execution](<Execution Results/Screenshot 2026-12-06 204342.png>)
![Main Execution](<Execution Results/Screenshot 2026-12-06 213824.png>)
![Main Execution](<Execution Results/Screenshot 2026-12-06 213943.png>)

![Follow-up Execution](<Execution Results/Screenshot 2026-12-06 213838.png>)
![Follow-up Execution](<Execution Results/Screenshot 2026-12-06 214150.png>)


## Skills Demonstrated

- AI workflow automation
- n8n workflow architecture
- JavaScript data processing
- Webhook integration
- Prompt engineering
- Structured AI outputs
- Data validation and normalization
- Duplicate detection
- Google Sheets integration
- Slack integration
- Conditional routing
- Scheduled automation
- Workflow testing and debugging

## Future Enhancements

- AI-generated personalized follow-up messages.
- Automated salesperson assignment.
- Integration with a production CRM.
- Advanced sales analytics and dashboards.
- Retry and error-handling mechanisms.
- Market-price data integration for more accurate budget suitability analysis.

## Project Status

**Completed — Functionally tested.**

Built as a practical demonstration of AI-powered business process automation for the real estate industry.