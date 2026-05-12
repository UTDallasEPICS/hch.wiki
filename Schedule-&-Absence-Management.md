Clinician workflow for managing time and attendance.

### Overview
Clinicians track whether clients attended sessions and manage appointment changes.

### Pages Involved
* `/calendar`: The clinician's professional calendar.
* `/clients/appointment-schedule-requests`: The queue of client-requested changes.

### Process
1. **Attendance**: Clinician marks sessions as "Attended," "Late," or "Absent."
2. **Absence Logic**: Marking an absence triggers potential "Backfill" logic for billing or rescheduling.
3. **Request Review**: Clinician reviews requests from clients to reschedule and can either accept or deny them.