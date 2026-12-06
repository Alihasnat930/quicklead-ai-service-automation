# Quicklead AI Service Automation

An n8n-based intake and technician-routing proof of concept for an
appliance-repair service workflow.

This project demonstrates how an inbound customer message can be
normalized, processed with AI, stored in Airtable, and routed to an
eligible technician using configured service-area, appliance-coverage,
availability, and active-status rules.

> **Portfolio note:** This repository should contain only an authorized,
> sanitized version of the project. Do not publish client-identifying
> information, private customer data, credentials, API keys, phone
> numbers, Airtable record IDs, or unapproved client deliverables.
> Replace the demo links below with links that are safe to share.

## Overview

The workflow implements the core path:

**Inbound JSON webhook → payload normalization → AI extraction → JSON
parsing and validation → lead creation → technician matching → job
creation (when eligible) → webhook response**

The AI extraction step is configured to return structured JSON rather
than prose. The extracted information includes:

-   Appliance
-   Brand
-   Problem description
-   Neighborhood
-   Urgency
-   Customer name and phone
-   Confidence
-   Missing fields

The original customer message is preserved in `raw_message`.

## Key capabilities

-   Receives inbound JSON payloads through an n8n webhook.
-   Normalizes the incoming payload, including phone-number conversion
    to E.164 format.
-   Uses AI to extract service-request details into a structured JSON
    response.
-   Parses and validates the AI output.
-   Retries once when the AI returns malformed JSON.
-   Includes fallback handling so malformed AI output does not silently
    fail.
-   Stores records in an Airtable base with three tables: `Leads`,
    `Tecnicos`, and `Jobs`.
-   Routes requests using neighborhood, appliance coverage, technician
    availability, and active status.
-   Handles the workflow statuses `asignado`, `sin_cobertura`, and
    `nuevo`.
-   Creates a `Jobs` record only when a valid technician match is found.
-   Handles a missing neighborhood without causing a workflow error or
    making an incorrect assignment.

## Workflow outcomes

The milestone report documents three test scenarios:

  -----------------------------------------------------------------------
  Scenario                Input condition         Expected workflow
                                                  outcome
  ----------------------- ----------------------- -----------------------
  Successful assignment   Appliance and covered   Lead marked `asignado`;
                          neighborhood supplied   matching technician
                                                  assigned; job record
                                                  created

  No coverage             No active and available Lead marked
                          technician covers the   `sin_cobertura`; no job
                          requested               record created;
                          area/appliance          workflow completes
                                                  without error

  Missing neighborhood    Customer message does   Neighborhood recorded
                          not provide a           as missing; lead marked
                          neighborhood            `nuevo`; no technician
                                                  assignment or job
                                                  record; workflow
                                                  completes without error
  -----------------------------------------------------------------------

These scenarios demonstrate both the successful routing path and the
main exception-handling paths described in the milestone report.

## Airtable data model

The implementation uses three Airtable tables:

-   **Leads** --- inbound requests and extracted customer/service
    information, including the original `raw_message`.
-   **Tecnicos** --- technician information used by the routing rules,
    including coverage, appliance support, availability, and active
    status.
-   **Jobs** --- job records created only for successfully assigned
    leads.

## Repository contents

Repository contents:

``` text
.
├── README.md
├── documentation/
│   └── Maestro_Milestone_1_Report.pdf
├── screenshots/
│   ├── Tech_air_table.png
│   ├── Tecn_air_table.png
│   ├── Tecnicos_after_complete_3_test.png
│   ├── Test_Case_1_sucess.png
│   ├── Test_case_1_result.png
│   ├── result_req_test_1.png
│   ├── result_test_case3.png
│   ├── result_test_case_2.png
│   ├── run_req_test_1.png
│   ├── run_req_test_2.png
│   ├── run_req_test_3.png
│   └── testcase_1_req.png
└── demo/
    └── demo_video_link.md
```

The supplied screenshots and milestone report are included in this private
repository. The n8n workflow export and demo-video URL were not supplied, so
they are not represented by fabricated files or links. Add the sanitized
workflow export under `workflow/` and update `demo/demo_video_link.md` when
those assets are available. Keep client-confidential materials private unless
you have permission to publish them.

## Demo

-   **Screen recording:** Not provided yet; see
    [`demo/demo_video_link.md`](demo/demo_video_link.md).
-   **Workflow export:** Not provided yet.

A useful demo should show the workflow structure, one real execution,
and the resulting output. Make sure the recording does not expose
credentials, private customer data, or client systems that you are not
authorized to share.

## Setup and import

1.  Install or access an n8n instance.
2.  Import the sanitized workflow JSON from the `workflow/` directory.
3.  Configure the required credentials and environment-specific values
    directly in n8n.
4.  Configure the Airtable base and required tables/fields to match the
    workflow.
5.  Configure the AI provider credentials and model settings used by the
    workflow.
6.  Set the webhook URL and send a test JSON payload matching the
    workflow's expected input schema.
7.  Review the execution in n8n and verify the resulting Airtable
    records.

**Important:** The exported workflow may refer to credential names,
Airtable resources, model settings, or environment-specific
configuration from the original instance. Those values must be
configured in your own environment. Never commit credentials or secret
values to GitHub.

## Test evidence

The milestone report records these outcomes:

-   **Test A --- successful assignment:** AI extraction completed, an
    eligible technician was matched, the lead received `asignado`, and a
    job record was created.
-   **Test B --- no coverage:** AI extraction completed, no eligible
    technician was available for the requested area, the lead received
    `sin_cobertura`, and no job record was created.
-   **Test C --- missing neighborhood:** the neighborhood was identified
    as missing, the lead received `nuevo`, no technician assignment was
    attempted, and no job record was created.

The report also documents the populated Airtable tables and evidence of
the three workflow executions.

## Scope and next step

This is the **Milestone 1 intake and routing POC**. The report states
that the implementation is structured so the Meta test number can later
be replaced with the production number through configuration, without
changing the core workflow architecture.

## Technologies

-   **n8n** --- workflow orchestration
-   **AI extraction** --- structured extraction of service-request
    details
-   **Airtable** --- lead, technician, and job data
-   **JSON / Webhooks** --- inbound payload handling and workflow
    responses

## Credits and confidentiality

This project was developed as an intake-and-routing proof of concept for
an appliance-service workflow. Publish client names, branding,
screenshots, reports, and implementation details only where you have
explicit permission.

------------------------------------------------------------------------

*This README summarizes the Milestone 1 report. Update the repository
paths and demo links to match the files you actually publish.*
