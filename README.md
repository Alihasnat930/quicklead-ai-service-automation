# Quicklead AI Service Automation

An n8n proof of concept for appliance-repair intake, AI-assisted lead extraction, and technician routing.

## Workflow

The workflow accepts a JSON message through an n8n webhook, normalizes it, extracts service details with OpenRouter, validates the response (with one retry for invalid JSON), creates a lead in Airtable, and assigns an eligible technician when service area and appliance coverage match. A job record is created only for assigned leads.

Supported appliance values are `lavadora`, `nevera`, and `secadora`; supported neighborhoods are Cedritos, Usaquen, Santa Barbara, Chico, and La Colina. Workflow outcomes include `asignado`, `sin_cobertura`, and `nuevo`.

## Repository contents

- [`workflow/quicklead_n8n_workflow.json`](workflow/quicklead_n8n_workflow.json) — n8n workflow export.
- [`documentation/Maestro_Milestone_1_Report.pdf`](documentation/Maestro_Milestone_1_Report.pdf) — milestone report.
- [`demo/demo_video_link.md`](demo/demo_video_link.md) — location for an approved demo-video URL; no URL was supplied.
- `screenshots/` — existing execution and Airtable evidence screenshots.

The requested additional screenshots (`workflow_overview.png`, `execution_result.png`, and `airtable_output.png`) were not included with the workflow attachment; the existing screenshots have been retained as supplied.

## Import and configuration

1. Import `workflow/quicklead_n8n_workflow.json` into n8n.
2. Configure OpenRouter and Airtable credentials in your own n8n instance.
3. Confirm the Airtable base, tables, and field names match the workflow, then configure the webhook URL and test with a sample payload.

The export references environment-specific credential and Airtable resource identifiers. It contains no credential secret values; configure credentials securely in n8n and do not commit secrets or real customer data. Review all resources and test behavior before activating the workflow.

## Privacy

This repository is private. Keep it private unless you have approval to publish its report, workflow details, and screenshots. Sanitize customer data and client-identifying information before sharing.