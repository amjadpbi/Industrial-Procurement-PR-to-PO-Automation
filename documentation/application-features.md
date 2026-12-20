# Application features

This document summarizes what is visible in the supplied application screenshots. It does not treat the HTML wireframe's simulated behavior as verified implementation.

| Screen or capability | What the supplied materials show | Validation status |
|---|---|---|
| Home | Navigation for Create PR, View Requests, View Status, Admin panel, Manage Access, and Report | Screen captured; navigation behavior not independently tested |
| Create PR | Material and project fields, quantity/value fields, rental/non-rental choice, approver information, attachment area, draft-line table, and selected-line submission | Screen captured; persistence and validation rules not established |
| Multiple request lines | Draft lines can be selected in a table and submitted together in the screen design | UI shown; end-to-end multi-line submission not established |
| Material and project selection | Material code and project fields are present; related descriptions appear in the screen | UI shown; source data and lookup behavior require confirmation |
| Attachments | Attachment control is present on the creation screen; line details display an attachment | UI shown; file limits, mandatory status, and storage behavior require confirmation |
| Approver assignment | Approver information is displayed on the request screen; workflow screenshot includes a GetApprover action | Assignment is visible; routing rules and dynamic onboarding are not established |
| Approval and rejection | View Requests screen shows approval/rejection actions; status examples include Pending Approval, Approved, and Rejected | Screen/state examples shown; transaction behavior and comment rules require confirmation |
| Request status | Status view includes request lines and status information; details include PR and PO number fields | UI shown; status lifecycle and number-generation rules require confirmation |
| PO number handling | A line-details screenshot shows a PO number field and Save PO number control | UI shown; authorization and update behavior require confirmation |
| User access requests | A form requests user details and states an administrator will review the request | Screen captured; approval and provisioning behavior require confirmation |
| Admin and Approver permissions | Manage users screen displays Admin, Approver, and Active controls | UI shown; enforcement and role-management behavior require confirmation |
| Reporting | Report screen shows date/status filters, summary counts, a table, and Download Excel | UI shown; successful export and report scope are not established |

## Wireframe-only details

The HTML wireframe demonstrates proposed interactions and includes hidden build notes. It specifies example SharePoint lists, required attachments, file types and size, rental vendor/date rules, approval thresholds, rejection comments, and report behavior. Its JavaScript simulates the application in the browser; it is not evidence that these exact rules exist in the delivered Power Apps solution.
