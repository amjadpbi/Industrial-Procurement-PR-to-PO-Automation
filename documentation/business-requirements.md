# Business requirements

## Business context

The project goal was to eliminate manual follow-ups, reduce email communication, and automate the procurement cycle from Purchase Requisition (PR) to Purchase Order (PO) for a multinational oil and gas company.

The application was designed to support requesters, approvers, and administrators through PR creation, approval, request tracking, user access management, notifications, and reporting.

## Project objectives

- Automate the procurement cycle from Purchase Requisition (PR) to Purchase Order (PO).
- Reduce manual follow-ups between requesters and approvers.
- Reduce routine email communication through automated notifications.
- Allow requesters to create and track Purchase Requisition lines.
- Allow approvers to review, approve, or reject request lines and provide comments.
- Provide request status visibility and support PR and PO number handling.
- Support user access management and procurement reporting.

## Functional requirements addressed by the solution

### Purchase Requisition creation

- Create multiple request lines and submit selected lines together.
- Support rental and non-rental request lines.
- Capture material, project, equipment, quantity, currency, value, vendor, and rental-period details as applicable.
- Support document attachments.
- Assign an approver to submitted request lines.

### Approval and request tracking

- Send submitted request lines to the assigned approver for review.
- Allow the approver to approve or reject individual lines and provide comments.
- Maintain line-level request statuses: Draft, Pending Approval, Approved, and Rejected.
- Allow requesters to view request status and details.
- Generate a PR number for each approved line, with requester editing available.
- Allow the requester to enter the PO number after approval.
- Support copying a rejected line into a new request.

### Notifications and reporting

- Send a grouped submission email to the assigned approver.
- Notify the requester when a line is approved or rejected.
- Notify administrators of new access requests and applicants of access decisions.
- Provide filtered procurement reporting and email a CSV report to the logged-in user.

### User access management

- Allow users to submit an application access request.
- Allow Admin users to review access requests and manage users.
- Support Admin and Approver permissions and user activation/deactivation.
- Support PSL assignment to users.

## Approval rules and wireframe assumptions

The HTML wireframe contains example approval tiers and simulated interactions. Those thresholds are not treated as confirmed client approval rules in this case study. The exact approval routing criteria should follow the client's authoritative process and configuration, not the wireframe's sample assumptions.

## Access and environment dependencies

Application access does not automatically grant SharePoint site membership. Each intended user requires the appropriate SharePoint site membership and permissions. Shared mailbox configuration, final Power Automate flow ownership/co-owner arrangements, and environment alignment are client-side dependencies.

## Scope boundary

This document records the requirements and capabilities addressed by the delivered solution. It does not claim that every intended user completed onboarding or that the application was fully operational for all users in production.