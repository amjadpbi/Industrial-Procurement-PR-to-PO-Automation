# Industrial Procurement Automation: Purchase Requisition (PR)-to-Purchase Order (PO) Automation

> **Portfolio case study.** The client is referred to only as “a multinational oil and gas company.” Supplied screenshots are included as provided, retaining any masks already present. Per the project owner, other visible sample values are dummy. The interactive HTML wireframe is included as a design-stage demo, with selected requester, equipment, and project values anonymized; it is not the final application.

## Project overview

Industrial Procurement Automation is a Microsoft business application project designed to automate the procurement cycle from Purchase Requisition (PR) to Purchase Order (PO). The goal was to eliminate manual follow-ups, reduce email communication, and provide a more trackable PR-to-PO process.

The solution was independently designed and developed in the client’s Microsoft environment using Power Apps, SharePoint, Power Automate, and Outlook. The available materials show application screens, a workflow diagram, and an interactive HTML wireframe, but do not include production Power Apps source, test records, or evidence of production deployment. This case study therefore distinguishes visible design evidence from behavior that still requires client-side validation.

## Business challenge

The project brief describes a procurement process that relied on manual follow-ups and email communication. The work focused on a digital Purchase Requisition (PR) experience, approval handling, request status visibility, and PR/PO tracking.

## Project objectives

- Automate the procurement cycle from Purchase Requisition (PR) to Purchase Order (PO).
- Reduce manual follow-ups and email communication.
- Give requesters and approvers a way to submit, review, and track PRs.
- Support access management and reporting needs shown in the supplied materials.

## Solution overview

The application materials show a Power Apps interface for creating PR lines, reviewing requests, viewing status, managing access, and opening a report. A supplied workflow screenshot shows a SharePoint item trigger, status-based branches, approver/requester lookup actions, and email actions.

The diagram is a **conceptual summary of the supplied evidence**, not a verified deployment diagram. Exact SharePoint lists, connectors, permissions, workflow behavior, and environment configuration require client validation. See [Solution overview](documentation/solution-overview.md) and [Solution architecture](diagrams/architecture/solution-architecture.md).

## Technology stack

| Technology | Evidence in the project materials |
|---|---|
| Microsoft Power Apps | Application screens and an interactive HTML wireframe |
| Microsoft SharePoint | SharePoint-triggered flow screenshot; SharePoint-backed data is described in wireframe build notes |
| Microsoft Power Automate | Workflow screenshot with a SharePoint trigger, conditions, status branches, and email actions |
| Microsoft Outlook | Email actions are visible in the workflow screenshot; delivery behavior is not verified |

## Application screens and functions

The supplied screenshots show these screens and controls. A screenshot demonstrates a screen’s appearance, not necessarily that the associated feature is fully implemented or tested.

| Screen | Function shown |
|---|---|
| Home | Navigation to Create PR, View Requests, View Status, Admin panel, Manage Access, and Report |
| Create PR | Material and project selection, request-line fields, attachments, draft lines, and selected-line submission |
| View Requests | Request lines with status/approver information and approval or rejection controls |
| View Status / line details | Request status, PR and PO number fields, comments, attachments, and line details |
| Request access / Manage users | Access request form and user records with Admin, Approver, and Active controls |
| Report | Date and status filters, summary counts, a request table, and a Download Excel control |

More detail and evidence limitations are in [Application features](documentation/application-features.md).

## Purchase Requisition (PR) workflow

The screens show a requester creating one or more request lines, selecting material and project information, attaching files, and submitting selected lines. A View Requests screen shows approver review controls. The status view includes Pending Approval, Approved, and Rejected states, as well as PR and PO number fields.

The supplied HTML is explicitly labeled a demo wireframe. Its detailed validation rules, approval thresholds, sample data, and simulated actions must not be treated as confirmed client business rules. See [Workflow automation](documentation/workflow-automation.md) for what is visible versus what still needs confirmation.

## Approval and notification automation

The workflow screenshot shows a SharePoint item-created-or-modified trigger, a condition, approver/requester lookup steps, a status switch, and email actions in the Pending Approval, Approved, and Rejected branches. The screenshot does not establish that notifications were successfully delivered, that every branch was tested, or which exact business rules trigger each action.

The request-access screen says an administrator will review an access request. The Manage users screen exposes Admin, Approver, and Active controls. Automated or dynamic approver onboarding is **not established** by the available evidence.

## User access management

The supplied screens show a new-user access request form and a Manage users screen with employee details and Admin, Approver, and Active controls. The form indicates that an administrator reviews requests. The underlying identity source, authorization model, access-request workflow, and permission enforcement require validation.

## Reporting capabilities

The Report screenshot shows date and status filters, summary counts, a request table, and a Download Excel control. The wireframe describes a filtered Excel or CSV export through Power Automate, but the interactive demo only simulates the download with a message. The export format, data scope, and actual download behavior require validation. See [Reporting](documentation/reporting.md).

## Screenshots

The images below are copies of the supplied screenshots with any existing masks retained. No additional black-box masks have been applied. Per the project owner, unmasked sample values are dummy. See [screenshot notes](screenshots/README.md).

### Application

| Screen | Screenshot |
|---|---|
| Home | ![PR-to-PO application home screen](screenshots/application/home.png) |
| Create PR | ![Create PR screen](screenshots/application/create-pr.png) |
| Request access | ![Request access screen](screenshots/application/access-request.png) |
| Manage users | ![Manage users screen](screenshots/application/manage-users.png) |
| View Status | ![Request status screen](screenshots/application/request-status.png) |
| Line details | ![Request line details](screenshots/application/request-line-details.png) |

### Reporting

![Report screen](screenshots/reporting/request-report.png)

### Approval and notification workflow

![Power Automate approval and notification workflow screenshot](screenshots/approval-workflow/approval-notification-flow.png)

## Solution architecture

The materials support a high-level view of Power Apps, SharePoint, Power Automate, and Outlook, but do not establish all integration details. The Mermaid diagram in [Solution architecture](diagrams/architecture/solution-architecture.md) marks its evidence boundaries and should not be read as a production deployment specification.

## Testing and delivery status

**Status: implementation and production validation are not established by the supplied evidence.**

- **Visible in supplied screenshots:** application pages and controls; a workflow designer view with status branches and email actions.
- **Demonstrated by supplied HTML:** an interactive, simulated wireframe. Its behaviors and sample values are not proof of the deployed app.
- **Testing evidence supplied:** none. No test cases, execution results, or acceptance records were provided.
- **Deployment evidence supplied:** none. This portfolio does not claim production deployment or operational status.
- **Requires further validation:** data persistence, approval routing and outcomes, email delivery, access enforcement, PR/PO number handling, report export, and end-to-end operation.

The development approach, delivery status, and validation gaps are documented in [Testing and delivery](documentation/testing-and-delivery.md).

## Remaining client-side dependencies and validation

Before describing the solution as fully validated or operational, confirm:

1. Which workflow screenshot corresponds to the delivered flow and whether the displayed branches were tested.
2. The authoritative approval rules, approver assignment behavior, and whether approvals are single- or multi-level.
3. When and how the PR number is assigned, and who enters or updates the PO number.
4. The implemented SharePoint data sources, columns, and retention/access configuration.
5. Access-request review steps and how Admin and Approver permissions are enforced.
6. Whether the report downloads successfully, its supported format (Excel, CSV, or both), and its data scope.
7. Whether client acceptance, deployment, and production operation can be documented.

See [Business requirements](documentation/business-requirements.md) for the evidence-based scope and [Testing and delivery](documentation/testing-and-delivery.md) for the release checklist.

## Development approach

As provided in the project brief, requirements were collected and reviewed, the existing workflow concept was examined, and an interactive HTML wireframe was created, reviewed, and refined. A walkthrough was shared with the client, feedback was incorporated before application development, and the solution was independently designed and developed in the client’s Microsoft environment.

The original wireframe remains unchanged in the source materials. The repository copy uses neutral requester, equipment, and project values; its explicit approval-tier assumptions are not confirmed client rules. See [wireframe notes](wireframe/README.md).
