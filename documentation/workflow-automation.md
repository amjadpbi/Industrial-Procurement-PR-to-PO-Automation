# Workflow automation

## What is visible

The supplied workflow screenshot shows:

- A SharePoint trigger labeled “When an item is created or modified.”
- A notification-key step and a condition.
- An update-item step and actions labeled GetApprover and GetRequester on one branch.
- A switch with branches labeled Pending Approval, Approved, and Rejected.
- Email actions visible under those status branches.

This is a visual inspection of a workflow designer screenshot. It does not verify the flow's exact configuration, conditions, recipients, error handling, successful execution, or delivery of email.

## Application workflow evidence

The application screenshots show a Create PR screen with request-line fields, attachments, a draft-line table, and a submit-selected control. A View Requests screen shows approval/rejection controls. A status screen includes Pending Approval, Approved, and Rejected examples and PR/PO number fields.

The screenshots do not establish the full state machine, ordering, concurrency behavior, or whether the displayed records are live application data.

## Approval assignment and onboarding

Approver information appears in the application screen, and the workflow screenshot includes a GetApprover action. The Manage users screen exposes an Approver control, and a separate access-request screen indicates administrator review.

The wireframe proposes an amount-based approval matrix and contains an explicit comment that its tiers are assumed and must be replaced with client values. Do not present those thresholds, roles, or multi-level routing as confirmed business rules. No evidence establishes dynamic approver onboarding.

## Clarifications required

- Which approval rules and approver assignment method were deployed?
- Does a request line or a grouped PR drive each workflow run?
- What exact events generate or update PR and PO numbers?
- Which email messages are sent, to whom, and under what tested conditions?
- How are flow failures, resubmissions, and duplicate events handled?
- Is a new access request connected to user provisioning or only reviewed by an administrator?
