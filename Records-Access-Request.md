# Records Access Request

A workflow for clients to legally request access to view their protected health information (PHI).

### Overview
Clients do not see session notes by default. They must submit a signed request for a specific date range.

### Pages Involved
* `/`: Dashboard (triggers the Request Modal).
* `SessionNotesRequestModal.vue`: The signature and date selection interface.

### Process
1. **Request Initiation**: Client clicks "Request Session Notes" on the dashboard.
2. **Signature**: Client uses the digital signature pad to sign a legal declaration.
3. **Submission**: The request is sent to the `session-notes-requests` table.
4. **Staff Notification**: Clinicians and Admins receive a notification to approve or deny the request.