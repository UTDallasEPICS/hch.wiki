The workflow for capturing session data and maintaining clinical records.

### Overview
Notes go through a lifecycle: Draft -> Signed -> Admin Approved.

### Pages Involved
* `/clients/[id]/notes-editor`: The Rich Text editor for session notes.
* `/[sessionId]/notes`: Specific session documentation view.

### Process
1. **Creation**: Following a session, the clinician opens the editor.
2. **Versioning**: Every save creates an entry in the `SessionNoteEdit` table to maintain an audit trail of changes.
3. **Signing**: The clinician "signs" the note, which locks the content and moves it to the Admin Approval queue.