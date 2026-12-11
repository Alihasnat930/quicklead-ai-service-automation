# Quicklead AI Service Automation
Client Project | AI-Powered Appliance Repair Intake & Technician Routing

Quicklead is a client (CX) project developed as a proof of concept for an appliance repair service business. The objective was to automate customer inquiry processing, AI-assisted information extraction, lead management, and technician assignment using n8n, OpenRouter, and Airtable.
Project Overview
The workflow receives customer inquiries through an n8n webhook, normalizes incoming data, and uses an LLM through OpenRouter to extract structured service information.

It validates the AI-generated JSON response, retries once if the response is invalid, creates a lead in Airtable, and checks whether the requested appliance and neighborhood match an eligible technician.

When a suitable technician is found, the workflow assigns the lead and creates a corresponding job record.
Key Features
- Webhook Integration: Receives customer inquiries through JSON payloads.
- AI-Powered Extraction: Uses OpenRouter to extract structured information from unstructured customer messages.
- JSON Validation: Validates LLM responses and implements one retry for invalid JSON.
- Lead Management: Automatically creates customer lead records in Airtable.
- Service Area Validation: Checks whether the requested neighborhood is supported.
- Technician Matching: Matches appliance requirements and service coverage.
- Conditional Job Creation: Creates job records only for successfully assigned leads.
- Fallback Handling: Handles unsupported locations and leads without eligible technicians.
# Technology Stack
- n8n – Workflow automation and orchestration.
- OpenRouter – LLM integration and information extraction.
- Airtable – Lead, technician, and job management.
- Webhooks – Incoming request handling.
- JSON – Structured data exchange.
# Supported Business Logic
Appliances:
- lavadora
- nevera
- secadora
Service Areas:
- Cedritos
- Usaquen
- Santa Barbara
- Chico
- La Colina
Workflow Outcomes:
- asignado – Technician successfully assigned.
- sin_cobertura – Location outside supported service coverage.
- nuevo – Lead created but not assigned.
# Workflow Architecture
Customer Inquiry → n8n Webhook → Data Normalization → OpenRouter AI Extraction → JSON Validation → Airtable Lead Creation → Service Coverage Validation → Technician Matching → Assignment → Job Creation.
# Repository Structure
- workflow/quicklead_n8n_workflow.json – Complete n8n workflow export.
- documentation/Maestro_Milestone_1_Report.pdf – Project milestone documentation.
- demo/demo_video_link.md – Demonstration video link.
- screenshots/ – Workflow execution and Airtable evidence.
# Setup Instructions
1. Clone the repository.
2. Import the workflow JSON into your n8n instance.
3. Configure your OpenRouter and Airtable credentials.
4. Verify Airtable base, tables, and field configurations.
5. Configure the webhook endpoint.
6. Test the workflow with sample customer inquiries.
Note: The repository contains no credential secrets. Environment-specific resource identifiers must be configured before execution.
# Engineering Approach
A key design decision was separating AI-based information extraction from deterministic business logic. The LLM interprets customer messages, while validation, service coverage checks, technician matching, and job creation are controlled by workflow logic.

This approach makes the automation more predictable and reduces the risk of acting directly on invalid AI-generated responses.
# Future Improvements
- WhatsApp and email customer notifications.
- Technician availability and scheduling.
- Automated failure alerts and monitoring.
- Expanded appliance and service-area support.
- Production-grade authentication and logging.

# Project Type: Client (CX) Project / Proof of Concept
