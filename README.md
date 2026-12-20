# Industrial Procurement Automation: Purchase Requisition (PR)-to-Purchase Order (PO) Automation

> **Portfolio case study** | Delivered for a multinational oil and gas company. The client name and identifying business information are not disclosed.

A Microsoft Power Platform solution designed and developed to automate the procurement cycle from **Purchase Requisition (PR) to Purchase Order (PO)**, with the goal of eliminating manual follow-ups, reducing email communication, and making request approval and tracking easier to manage.

**Project status: Completed delivery.** The Power Apps solution and supporting Power Automate workflows were built and core workflows were tested. A small number of client-side configuration items and further validation steps remained outside the completed delivery.

---

## Project overview

The solution brings Purchase Requisition creation, line-level approval, request tracking, user access management, notifications, and reporting into a single Power Apps application.

I independently designed and developed the solution in the client's Microsoft environment. The work covered the application experience, SharePoint-backed process data, Power Automate workflows, notification logic, and reporting.

The project was approached as a business-process automation assignment, not simply an application build. Before development, I reviewed the requirements and existing workflow concept, created an interactive HTML wireframe to validate the proposed screens and interactions, and shared a walkthrough with the client. Feedback was incorporated before building the application.

## Business challenge and objectives

The procurement process involved manual follow-ups and email communication to move Purchase Requisitions through review and approval.

The project objectives were to:

- Automate the procurement cycle from Purchase Requisition (PR) to Purchase Order (PO).
- Reduce manual follow-ups between requesters and approvers.
- Reduce email communication by using automated, status-based notifications.
- Provide visibility into request status and approval outcomes.
- Support procurement reporting and user access management.

## Solution at a glance

| Area | Implemented solution |
|---|---|
| Application | Microsoft Power Apps Canvas App |
| Process data | Microsoft SharePoint |
| Workflow automation | Microsoft Power Automate |
| Notifications | Microsoft Outlook |
| Request handling | Multi-line Purchase Requisition creation and line-level status management |
| Approval | Approver review, approval/rejection, and comments |
| Tracking | Request status, PR number, and PO number handling |
| Reporting | Filtered report view and CSV report delivery by email |
| Access management | Access requests, Admin and Approver roles, and user activation controls |

## Application screens and capabilities

### Home and role-based navigation

The Home screen provides navigation to the main areas of the application. Access to application functions is controlled by user roles.

![Home screen of the Industrial Procurement Automation application](screenshots/application/home.png)

### Create Purchase Requisition

Requesters can prepare Purchase Requisition lines and submit selected lines for approval. The creation process supports:

- Multiple request lines in one submission.
- Material and project selection.
- Equipment details.
- Rental and non-rental request lines.
- Quantity, currency, conversion, and total calculations.
- Vendor and rental-period details where applicable.
- Document attachments.
- Approver assignment.

![Create Purchase Requisition screen](screenshots/application/create-pr.png)

### View Requests and approval

Approvers can review pending request lines, inspect line details, add comments, and approve or reject requests. A group of submitted lines can be included in one notification email to the assigned approver, while the approval decision is handled at the individual line level.

### View Status and request details

Requesters can track the status of their submitted lines and review request details. The status view supports filtering and search. Request details include PR and PO number information, comments, and attachments.

After approval, a PR number is generated for each line and can be edited by the requester. The requester enters the PO number after approval.

![Request status screen](screenshots/application/request-status.png)

![Purchase Requisition line details](screenshots/application/request-line-details.png)

## Approval and notification automation

Power Automate supports status-based notifications and related process updates.

The implemented notification scenarios include:

| Event | Notification |
|---|---|
| PR submitted | One grouped email to the assigned approver, containing the submitted request lines and an application link |
| PR approved | Confirmation to the requester, including the PR number and PO follow-up instructions |
| PR rejected | Rejection notification to the requester, including the approver's comment |
| New access request | Notification to Admin users |
| Access request decision | Approval or rejection notification to the applicant |
| Report request | Filtered CSV report sent to the logged-in user by email |

A duplicate-notification guard was included to prevent repeated notifications when a flow updates the SharePoint item that triggered it.

## User access management

The application includes an access request process and user management functions.

- Users can submit an application access request.
- Admin users can review access requests.
- Admins can add users, activate or deactivate accounts, and manage Admin and Approver permissions.
- The application supports assigning the relevant PSL to users.

### Dynamic approver onboarding

A dynamic onboarding path was implemented for an approver who is not yet registered in the application:

1. The requester enters the approver's email address when preparing the request.
2. The approver receives an email with request details and an application link.
3. If the approver is not registered, they can open the link and submit an access request.
4. The access request checks whether the sign-in email matches an approver email on a pending request.
5. When it matches, the access request is automatically approved and the user is added as an active approver.
6. Other access requests follow the Admin review process.

**Validation note:** The automatic onboarding path was implemented, but its end-to-end behavior with a second real user remained to be tested.

Application access and SharePoint site access are separate. Each user also needs the required SharePoint site membership and permissions. Submitting the application access form does not itself grant SharePoint site membership.

![Access request screen](screenshots/application/access-request.png)

![Manage users screen](screenshots/application/manage-users.png)

## Procurement reporting

The Report screen provides summary cards for Total, Pending, Approved, and Rejected requests, together with date and status filters and a request preview table.

The report includes fields such as PR number, request date, material, equipment, total value in USD, status, requester, and approver.

Report visibility follows the application role:

- Admin users can view all applicable request lines.
- Other users can view lines where they are the requester or approver.
- Draft lines are excluded.

The report delivery workflow generates a filtered CSV file and emails it to the logged-in user. The delivered export is CSV, not a native XLSX workbook.

![Procurement report screen](screenshots/reporting/request-report.png)

## Solution architecture

The solution uses Power Apps for the application interface, SharePoint for process data, Power Automate for workflow automation, and Outlook for notifications and report delivery.

The diagram below is a high-level representation of the solution components. It is not intended to expose client-specific environment configuration or internal data structures.

See [Solution architecture](diagrams/architecture/solution-architecture.md) for the diagram and its notes.

## Development approach

The work followed these stages:

1. **Requirements review:** Collected the project requirements and reviewed the existing workflow concept and available screenshots.
2. **Wireframe design:** Built an interactive HTML wireframe to make the proposed screens, user interactions, and process flow easier to review.
3. **Client walkthrough:** Recorded and shared a walkthrough of the wireframe. Incorporated client feedback and refinements before development.
4. **Application development:** Independently designed and built the Power Apps Canvas App and supporting Power Automate workflows in the client's Microsoft environment.
5. **Testing and handover:** Tested the core request, approval, notification, PO number, and reporting workflows and completed delivery.

The [HTML wireframe](wireframe/PR%20Approval%20App%20-%20Wireframe%20v3.html) is retained as a design-stage reference. It is not the final application. Any simulated behavior or assumed approval tiers in the wireframe should not be interpreted as confirmed client business rules.

## Testing and delivery status

**Completed delivery:** The application and supporting Power Automate workflows were built, and core workflows were demonstrated through end-to-end testing on December 2, 2026.

The test used one account in both requester and approver roles. The tested scenarios included:

- Creating rental and non-rental request lines.
- Submitting selected request lines.
- Sending a grouped notification email to the approver.
- Approving and rejecting request lines.
- Sending approval and rejection notifications, including the rejection comment.
- Saving a PO number.
- Viewing report summary cards and sending the filtered CSV report by email.

Earlier application checks also covered role-based behavior, user management, and request status tracking.

### Remaining client-side dependencies and validation

The following items remained for client-side configuration or further validation:

- Testing the dynamic approver onboarding path with a second real user.
- Ensuring all intended users have the required SharePoint site membership and permissions.
- Configuring the shared mailbox and confirming final Power Automate flow ownership and co-owner arrangements.
- Confirming the final flow environment alignment and any remaining procurement workflow refinements.

The solution should not be described as fully operational for all users until these client-side items and additional user validation are complete.

## Project materials

- [Application screenshots](screenshots/README.md)
- [Business requirements](documentation/business-requirements.md)
- [Solution overview](documentation/solution-overview.md)
- [Application features](documentation/application-features.md)
- [Workflow automation](documentation/workflow-automation.md)
- [Reporting](documentation/reporting.md)
- [Testing and delivery](documentation/testing-and-delivery.md)
- [Solution architecture](diagrams/architecture/solution-architecture.md)
- [HTML wireframe](wireframe/README.md)

---

## Technologies

**Microsoft Power Apps · Microsoft Power Automate · Microsoft SharePoint · Microsoft Outlook**

*This case study describes the solution delivered for a multinational oil and gas company. Client identity, internal information, and confidential business details are intentionally excluded.*
