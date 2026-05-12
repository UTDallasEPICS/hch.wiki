# Integration: Video Conferencing Service

This page describes the implementation and utility of the video conferencing integration within the Hope Cope Heal portal.

---

## Service Overview
* **Provider Logic:** The application is designed with a provider-agnostic utility (`video-conference.ts`) that currently supports and normalizes session join links.
* **Primary Use:** Facilitating secure, HIPAA-compliant telehealth sessions between Clinicians and Clients.

---

## How It Works

### 1. Room Generation & Storage
When an appointment is created or updated in the `appointments.prisma` table, the system associates a `videoJoinUrl` with the record. The server-side utility ensures that these URLs are stored securely and only exposed to the specific participants of the session.

### 2. The User Workflow
* **Clinician:** Sees a "Join Session" button on their calendar or dashboard for the specific appointment time.
* **Client:** The home dashboard (`ClientDashboardHero.vue`) dynamically fetches the next upcoming appointment. If the session is active, the join link is presented.
* **Redirection:** The utility normalizes the URL to ensure it opens correctly across different browsers and devices.

### 3. Connection Logic
The frontend uses the `useVideoConference` composable to:
- Check if a session is currently valid based on the appointment start/end time.
- Launch the provider's interface (e.g., Daily.co or Zoom) in a secure window.

---

## Why This Service is Used
* **HIPAA Compliance:** By managing join links through the portal rather than external email invites, the app maintains a tighter "Chain of Custody" for session access.
* **Centralized Care:** Clients do not need to manage multiple apps or links; all care happens within the HCH portal.
* **Auditability:** The system can log when a join link was accessed, providing a data point for session attendance and billing verification.

---

## Related Files
- **Backend Utility:** `server/utils/video-conference.ts`
- **Frontend Utility:** `app/utils/video-conference.ts`
- **Database Model:** `prisma/schema/appointments.prisma` (see `videoJoinUrl` and `VideoConferenceProvider` fields).