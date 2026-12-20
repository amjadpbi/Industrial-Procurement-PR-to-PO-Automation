# Application features

This document describes the application functionality delivered for the Industrial Procurement Automation project.

## Home

The Home screen provides role-based navigation to the main application areas, including Create Purchase Request, View Requests, View Status, Report, access management, and administration.

## Create Purchase Request

The Create Purchase Request screen supports the preparation and submission of procurement request lines.

Features include:

- Creating multiple request lines and submitting selected lines together.
- Rental and non-rental request lines.
- Material master lookup and material selection.
- Project and PSL-related selection.
- Equipment details.
- Quantity, currency conversion to USD, and total calculations.
- Vendor and rental-period details where applicable.
- Document attachments.
- Approver assignment by name and email.

Only approver name and email are mandatory for approver assignment. Other request fields can be optional according to the client's workflow refinements.

## View Requests

The approver can review pending request lines, inspect line details, and approve or reject individual lines. The approver can provide a comment with the decision.

Multiple lines can be submitted together and included in one grouped email to the assigned approver. The approval decision remains at the individual line level.

## View Status

The View Status area supports request search, filters, and status tracking. Requesters can inspect line details, comments, and attachments.

The request lifecycle includes:

- Draft
- Pending Approval
- Approved
- Rejected

After approval, a PR number is generated for each line and can be edited by the requester. The requester enters the PO number after approval. A rejected line can be copied into a new request.

## Request Access and Admin Panel

Users who are not registered in the application can submit an access request. Admin users receive a notification and can review and approve or reject access requests.

The dynamic approver onboarding path is described in [Workflow automation](workflow-automation.md). Application access does not grant SharePoint site membership; the user also needs the appropriate SharePoint permissions.

## Manage Users

Admin users can:

- Add users.
- Activate or deactivate users.
- Manage Admin and Approver permissions.
- Assign PSL to users.

## Reporting

The Report screen provides summary cards for Total, Pending, Approved, and Rejected requests. It supports date and status filters and displays request information including PR number, request date, material, equipment, total USD, status, requester, and approver.

Report visibility is role-based. Admin users can view all applicable lines. Other users can view lines where they are the requester or approver. Draft lines are excluded.

The report can be delivered as a filtered CSV file by email to the logged-in user. The delivered export is CSV, not a native XLSX workbook.

## Screenshots

Screenshots for the Home, Create Purchase Request, Request Access, Manage Users, View Status, line details, and Report screens are included in the repository's screenshots/ directory.