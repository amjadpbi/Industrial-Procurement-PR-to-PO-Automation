# Solution overview

## Summary

Industrial Procurement Automation is a Microsoft Power Platform solution designed to automate the procurement cycle from Purchase Requisition (PR) to Purchase Order (PO).

The solution combines a Power Apps Canvas App, SharePoint, Power Automate, and Outlook. It supports PR creation, line-level approval, request tracking, user access management, automated notifications, and procurement reporting.

The solution was independently designed and developed in the client's Microsoft environment.

## Solution components

| Component | Responsibility |
|---|---|
| Microsoft Power Apps Canvas App | User interface for PR creation, request review, status tracking, reporting, and access management |
| Microsoft SharePoint | Stores application and process data used by the solution |
| Microsoft Power Automate | Runs status-based workflow automation, notifications, and report delivery |
| Microsoft Outlook | Delivers approval, rejection, access-management, and report emails |

## Application areas

- **Home:** Role-based navigation to the application areas.
- **Create Purchase Request:** Creates rental and non-rental request lines, captures procurement details and attachments, assigns an approver, and submits selected lines.
- **View Requests:** Allows approvers to review pending lines and approve or reject them with comments.
- **View Status:** Allows users to search and filter requests, inspect line details, and manage PO number entry.
- **Report:** Displays request summaries and filtered request details, with CSV report delivery by email.
- **Request Access and Admin Panel:** Supports application access requests and administrator review.
- **Manage Users:** Supports user activation, Admin and Approver roles, and PSL assignment.

## Request and approval model

A Purchase Requisition submission can contain multiple request lines. The lines are stored and managed individually, with their own status. A grouped email can notify the assigned approver about the submitted lines, while approval and rejection decisions are made at line level.

After approval, a PR number is generated for each line and can be edited by the requester. The requester enters the PO number after approval. A rejected line can be copied into a new request.

## Notification and reporting automation

Power Automate supports grouped submission notifications, approval and rejection notifications, access-request notifications, and filtered CSV report delivery. A duplicate-notification guard prevents repeated emails when a flow updates the SharePoint item that triggered it.

## Development approach

The work began with requirements collection and review of the existing workflow concept and available screenshots. An interactive HTML wireframe was created to make the proposed screens and interactions reviewable. The wireframe was refined, a walkthrough was recorded and shared with the client, and client feedback was incorporated before application development.

The HTML wireframe is a design-stage demo. It contains simulated behavior and assumed approval tiers; those assumptions are not authoritative client approval rules and are not a substitute for the delivered Power Apps solution.

## Delivery boundaries and dependencies

Core application and workflow functionality was built and tested. The end-to-end test used one account as both requester and approver. Further validation with a second real user was still required for dynamic approver onboarding.

Each user also needs the appropriate SharePoint site membership and permissions. Shared mailbox configuration, final flow ownership/co-owner arrangements, and flow environment alignment remained client-side dependencies.

The solution should not be described as fully operational for all intended users until those dependencies and remaining validation are complete.