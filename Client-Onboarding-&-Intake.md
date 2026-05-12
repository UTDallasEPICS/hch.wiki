# Workflow: Client Onboarding & Intake

This workflow tracks the transition of a new user from authentication to a prospective client status.

### Involved Pages:
- `/auth`: OTP login and user creation.
- `/taskPage`: Centralized task list for the user.
- `/forms/application`: Multi-step intake application.

### Description:
1. User receives an email OTP and logs in.
2. The `ApplicationStepper.vue` component guides the user through profile, therapy history, and treatment goals.
3. User uploads required external PDFs (Physician Statement, ROI).
4. Upon submission, the user status is set to `INCOMPLETE` (Prospective) until documents are verified.