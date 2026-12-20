# Solution architecture

The diagram below presents a high-level view of the Industrial Procurement Automation solution. It shows the relationship between the Power Apps application, SharePoint process data, Power Automate workflows, and Outlook notifications.

~~~mermaid
flowchart LR
    Requester[Requester] --> App[Power Apps Canvas App]
    Approver[Approver] --> App
    Admin[Admin] --> App

    App <--> SP[SharePoint]

    SP --> Flow[Power Automate]
    Flow --> SP
    Flow --> Outlook[Outlook notifications]

    Flow --> Report[CSV report generation]
    Report --> Outlook
~~~

## Component responsibilities

| Component | Responsibility |
|---|---|
| Power Apps Canvas App | PR creation, approver review, request status, user access management, and reporting interface |
| SharePoint | Stores the application data used by request and user-management workflows |
| Power Automate | Handles status-based notifications, access-request notifications, and report delivery |
| Outlook | Delivers grouped PR submission emails, approval/rejection notifications, access notifications, and CSV reports |

## Process notes

- Multiple PR lines can be submitted together.
- Each request line has its own approval status.
- A grouped email can notify the assigned approver about submitted lines.
- Power Automate sends notifications based on request status and access-request events.
- The report workflow emails the filtered CSV report to the logged-in user.

This is a portfolio-level architecture view. It intentionally excludes client-specific list names, internal URLs, credentials, environment identifiers, and detailed permission configuration.