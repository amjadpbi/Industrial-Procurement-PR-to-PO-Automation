# Workflow automation

## Purchase Requisition submission

The requester can prepare multiple Purchase Requisition lines and submit selected lines together. Each line is managed as an individual SharePoint item with its own status:

- Draft
- Pending Approval
- Approved
- Rejected

When lines are submitted, the assigned approver receives one grouped email containing the submitted line details and a link to the application. The lines remain individually reviewable and approvable.

## Approver assignment and review

The requester assigns an approver using the approver's name and email address. Registered approvers can be selected through suggestions. The approver reviews pending request lines in the application and can approve or reject each line, with a comment.

The exact client approval thresholds and routing tiers are not documented here. Approval-tier examples in the HTML wireframe are assumptions and must not be interpreted as the client's authoritative approval rules.

## Approval and rejection notifications

Power Automate sends status-based notifications:

| Status or event | Recipient | Notification |
|---|---|---|
| PR submitted | Assigned approver | Grouped email containing request-line details and an application link |
| Approved | Requester | Approval confirmation, PR number, and PO follow-up instructions |
| Rejected | Requester | Rejection details and approver comment |

A duplicate-notification guard was implemented to prevent repeated emails when the flow updates the SharePoint item that triggered it.

## PR and PO number handling

After approval, a PR number is generated for each request line and can be edited by the requester. The requester enters the PO number after approval. A rejected request line can be copied into a new request.

## Dynamic approver onboarding

The solution includes an onboarding path for an approver who is not yet registered in the application:

1. The requester enters the approver's email address on the request.
2. The approver receives the grouped request notification and application link.
3. If the approver is not registered, they open the application link and submit an access request.
4. The access request checks whether the sign-in email matches an approver email associated with a pending request.
5. If the email matches, the access request is automatically approved and the user is added to the user list as an active approver.
6. Other access requests are routed to Admin users for review.

**Validation boundary:** This automatic approval path was implemented, but it had not yet been tested end-to-end with a second real user. It should not be described as fully validated for all users.

## Access request notifications

When a new access request is submitted, Admin users receive a notification. The applicant receives an email after an access request decision.

Application access and SharePoint site access are separate. Each user must also receive the required SharePoint site membership and permissions from the client.

## Report delivery

The report workflow sends the filtered CSV report to the logged-in user by email. The file is delivered as CSV, not as a native XLSX workbook.

## Client-side configuration dependencies

- SharePoint site membership and appropriate permissions for intended users.
- Shared mailbox configuration, if the client requires notifications to be sent from a shared mailbox.
- Final Power Automate flow ownership and co-owner arrangements.
- Confirmation that the flows are aligned with the intended client environment.