The primary interface for Clinicians to manage the individuals under their care.

### Overview
Clinicians are restricted to viewing only the clients assigned to them. This "Caseload" scoping is enforced at the API level.

### Pages Involved
* `/clients`: The Roster/List view.
* `/clients/[id]`: The detailed client profile.

### Process
1. **Roster Review**: Clinician logs in and sees their active caseload and counts.
2. **Profile Review**: Clinician clicks a client to see their form history, contact info, and current status.
3. **Security**: Any attempt to access a client ID not in the clinician's caseload results in a `403 Forbidden` error via `assertStaffCanAccessClient`.