# Workflow: Schedule & Absence Management

Managing time and attendance for clinical sessions.

### Involved Pages:
- `/calendar`: FullCalendar integration for staff.
- `/clients/appointment-schedule-requests`: Inbox for client requests.

### Description:
1. Clinician reviews the "Schedule Requests" queue to approve or deny client-initiated changes.
2. Clinician records client absences.
3. Any sensitive change (like a backfilled absence) requires a `ChangeAudit` justification.