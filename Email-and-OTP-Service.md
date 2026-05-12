# Integration: Email and OTP Service

### Service Used:
Nodemailer (SMTP via Gmail or dedicated relay).

### Implementation:
Handled by `server/utils/mail.ts`.

### Usage:
- **Authentication:** Sends passwordless One-Time Passwords (OTP) to users during login.
- **Form Reminders:** Sends assessment links to clients (PHQ-9/GAD-7).
- **Notifications:** Alerts staff when a note is ready for approval or a request is submitted.