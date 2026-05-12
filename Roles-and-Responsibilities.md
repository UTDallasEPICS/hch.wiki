# User Workflows: HCH Therapy Portal

This document outlines the high-level workflows for the three primary user groups in the application. Access and functionality are determined by a combination of authentication status, user roles, and client record status.

---

## 1. Global / All Signed-In Users
* **Authentication:** Users authenticate via email + OTP on `/auth`. 
* **Redirection:** A global auth middleware protects all routes except `/auth`. Unauthenticated users are automatically sent to the login page.
* **Landing Logic:** Upon login, the system checks if the user is "Staff" (Clinician/Admin) or a "Client" and directs them to their respective dashboard on the root route (`/`).

---

## 2. Client Workflows
The client experience is dynamic; it evolves based on the client's current `status` (Prospective, Waitlist, Active, or Archived) rather than just a static role.

### Prospective & Waitlist (The Onboarding Phase)
* **Task Management:** Users are directed to `/taskPage`, which serves as a centralized hub for onboarding requirements.
* **Application:** Complete the multi-step intake application (`/forms/application`).
* **Document Uploads:** Upload essential clinical documents like the Physician Statement and Release of Information.
* **Clinical Scaling:** Once moved to "Waitlist" status, the `waitlist-forms` middleware unlocks clinical questionnaires (ACE, GAD-7, PHQ-9, PCL-5) used to establish a treatment baseline.

### Active Client (The Care Phase)
* **Daily Dashboard:** Uses `/` to view upcoming appointments, join video sessions via join links, and track form progress.
* **Ongoing Tasks:** Uses `/taskPage` for recurring clinical forms assigned by the clinician.
* **Record Transparency:** * **Session Notes:** Clients can request access to their notes via a signed request (including date ranges). Once approved by staff, they can view notes directly in the portal.
    * **Treatment Plan:** Visible only if the `canViewPlan` permission is explicitly enabled by an administrator.
* **Scheduling:** Clients use specific APIs to submit requests for new appointments or changes to existing ones.

---

## 3. Clinician Workflows
Clinicians are staff members responsible for direct care. Their access is "caseload-scoped," meaning they can generally only interact with clients assigned to them.

### Caseload & Documentation
* **Client Roster:** Access `/clients` to view a list of assigned clients. High-level metrics are scoped to their specific caseload.
* **Clinical Records:** Manage individual client files (`/clients/[id]`), including the notes editor and treatment plans. Access is enforced by server-side guards (`assertStaffCanAccessClient`).
* **Note Writing:** Draft, edit, and sign session notes. Clinicians can track the version history of their edits.

### Clinical Management
* **Queue Management:** Review and process client-initiated requests, such as schedule changes or session note access requests.
* **Communication:** Send form-link reminders via email and update client absence records.
* **Scheduling:** Manage their personal professional calendar via `/calendar`, with the ability to create/edit appointments for their assigned clients.

---

## 4. Administrator Workflows
Administrators possess "Superuser" access, focusing on clinic-wide governance, compliance, and operational maintenance.

### Clinic Governance
* **Global Oversight:** Access clinic-wide metrics and the full client database, regardless of clinician assignment.
* **Personnel Management:** Assign clinicians to specific clients and override portal permissions (e.g., toggling a client's ability to see their own scores or plans).
* **Resource Management:** Access administrative utilities such as "backfilling" absences.

### Compliance & Quality Control
* **Audit Logs:** Review the `/audits` page and associated audit documents to track every sensitive change made within the system.
* **Note Approval:** Act as the final check in the clinical documentation lifecycle by "approving" notes after a clinician has signed them.
* **Approvals Queue:** Manage a global queue of pending actions (notes and requests) awaiting administrative sign-off.

---

## Quick Reference: Feature Access Matrix

| Area | Client | Clinician | Admin |
| :--- | :---: | :---: | :---: |
| **Onboarding Tasks (`/taskPage`)** | Primary | Redirected | Redirected |
| **Client Detail & Notes Editor** | No | Assigned Only | All Clients |
| **Note Final Approval & Audits** | No | No | Yes |
| **Schedule Request Submission** | Yes | N/A | N/A |
| **Global Metrics & Permissions** | No | No | Yes |