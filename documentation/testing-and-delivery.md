# Testing and delivery

## Delivery approach

The project began with requirements collection and review of the existing workflow concept and available screenshots. An interactive HTML wireframe was developed to show the proposed screens, user interactions, and workflow. It was reviewed and refined, and a Loom walkthrough was shared with the client. Client feedback was incorporated before application development.

The Power Apps Canvas App and supporting Power Automate workflows were independently designed and developed in the client's Microsoft environment.

## End-to-end testing

Core workflows were tested on December 2, 2026, using one account in both requester and approver roles.

The end-to-end test covered:

- Creating rental and non-rental request lines.
- Submitting selected request lines.
- Sending one grouped email containing the submitted lines to the approver.
- Approving and rejecting request lines.
- Sending approval and rejection notifications, including the rejection comment.
- Saving a PO number.
- Viewing report summary cards.
- Sending the filtered CSV report by email.

Earlier application checks also covered role-based behavior, user management, and request status tracking.

## Delivery status

**Project status: Completed delivery.**

The Power Apps procurement solution and supporting Power Automate workflows were built. Core request creation, approval, rejection, notification, PO number, and reporting workflows were demonstrated through end-to-end testing.

The primary end-to-end transaction test used one account as both requester and approver. It did not establish multi-user production validation.

## Remaining client-side dependencies and further validation

The following items remained outside the completed end-to-end test:

1. **Dynamic approver onboarding:** The automatic access approval path was implemented but still required end-to-end testing with a second real user.
2. **SharePoint permissions:** Each intended user needs the required SharePoint site membership and permissions. Application access registration does not grant SharePoint site membership.
3. **Shared mailbox:** Shared mailbox configuration remained a client-side requirement where the client wanted notifications sent from a shared mailbox.
4. **Flow ownership:** Final Power Automate flow ownership and co-owner arrangements needed to be confirmed in the client's environment.
5. **Environment alignment:** The client needed to confirm final flow ownership and environment alignment.

These dependencies should be completed before describing the solution as fully operational for all intended users. This case study does not claim that every user was onboarded or that production operation for all users was independently validated.