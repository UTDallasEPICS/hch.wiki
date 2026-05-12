# Client Onboarding & Intake

This workflow describes the initial entry point for a new user into the HCH system.

### Overview
New users are considered "Prospective" clients. Their primary goal is to establish a legal and clinical record so they can be moved into the waitlist or active care.

### Pages Involved
* `/auth`: Authentication via Email + One-Time Password (OTP).
* `/taskPage`: The central hub where onboarding tasks are listed.
* `/forms/application`: The multi-step intake application.

### Process
1. **Authentication**: User enters their email and receives a 6-digit code via the Email Service.
2. **Task Discovery**: Upon first login, the user lands on the Task Page, which directs them to the Application.
3. **Application Completion**: The client fills out personal details, guardian info (if applicable), and therapy history.
4. **Data Persistence**: Data is saved to the `forms-app` table via the `application/submit` API.