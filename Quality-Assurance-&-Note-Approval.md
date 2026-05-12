The administrative workflow for final clinical oversight.

### Overview
To ensure compliance, all session notes must be reviewed and approved by an Administrator.

### Pages Involved
* `/clients/session-notes-approvals`: The global queue of signed notes.
* `/audits`: System-wide audit log.

### Process
1. **Review**: Admin opens the pending approvals queue.
2. **Approval**: Admin reviews the clinician's note and clicks "Approve." This marks the note as final in the database.
3. **Compliance Audit**: Admins use the `/audits` page to see who accessed which record and when.