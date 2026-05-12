# Third Party: Email and OTP Service

### Service Used
Generic SMTP / Email Provider (configured via environment variables).

### How it is used
* **Authentication**: Sends One-Time Passwords (OTP) to users in `server/api/auth`.
* **Reminders**: Sends automated "Form Link" emails to clients who have pending tasks.

### Why it is used
To eliminate the need for vulnerable passwords and ensure that clients are notified of clinical requirements in real-time.