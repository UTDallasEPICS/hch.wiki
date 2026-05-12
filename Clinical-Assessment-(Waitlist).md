Once a client is moved to "Waitlist" status by an admin, the clinical scaling workflow begins.

### Overview
The system uses "Waitlist-Forms" middleware to gate specific clinical routes. Clients must complete baseline assessments to help clinicians determine the level of care required.

### Pages Involved
* `/taskPage`: Updates to show clinical scaling tasks.
* `/forms/ace`: Adverse Childhood Experiences questionnaire.
* `/forms/phq`: Patient Health Questionnaire (Depression).
* `/forms/gad`: Generalized Anxiety Disorder scale.
* `/forms/pcl`: PTSD Checklist.

### Process
1. **Status Change**: Admin moves client to "Waitlist."
2. **Form Unlocking**: The middleware detects the status change and allows access to the clinical slugs.
3. **Scoring**: As the client submits each form, the `server/utils/scoring.ts` logic calculates results and saves them to `form-score-history`.