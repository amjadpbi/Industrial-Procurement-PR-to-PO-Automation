# Procurement reporting

## Report overview

The Power Apps Report screen provides a summary and filtered view of Purchase Requisition request lines.

## Summary cards

The report displays:

- Total
- Pending
- Approved
- Rejected

## Filters and report preview

Users can filter the report by date and status. The preview table includes:

- PR number
- Request date
- Material
- Equipment
- Total value in USD
- Status
- Requester
- Approver

## Role-based visibility

- Admin users can view all applicable request lines.
- Other users can view lines where they are the requester or approver.
- Draft lines are excluded from the report.

## CSV report delivery

The Download Excel action initiates report delivery through Power Automate. The workflow generates a filtered CSV file and emails it to the logged-in user. The delivered file is named PR_Report.csv.

The export is CSV format, not a native Excel XLSX workbook.

## Testing

The report summary cards and report email delivery were included in the end-to-end testing. The test confirmed the report workflow could send the CSV report by email. No quantified reporting time savings or other business-impact metrics are claimed in this case study.