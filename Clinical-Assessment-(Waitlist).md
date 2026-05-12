# Workflow: Clinical Assessment (Waitlist)

Once a client is promoted to the Waitlist, they establish a clinical baseline.

### Involved Pages:
- `/taskPage`: Updated task list for clinical forms.
- `/forms/phq`, `/forms/gad`, `/forms/ace`, `/forms/pcl`: Clinical assessment routes.

### Description:
1. User completes standard screeners (PHQ-9 for depression, GAD-7 for anxiety).
2. Scores are calculated server-side using `scoring.ts` and stored in `ClientFormScoreHistory`.
3. Completion of these tasks is required before the client is moved to `ACTIVE` status for session scheduling.