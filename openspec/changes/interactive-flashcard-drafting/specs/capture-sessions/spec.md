## ADDED Requirements

### Requirement: User can create a source session from a page selection
The system SHALL allow a user to invoke flashcard drafting from an existing browser selection entry point and SHALL create a source session containing the captured selection, page URL, page title, and capture timestamp.

#### Scenario: Capture from an existing entry point
- **WHEN** the user triggers flashcard creation from a supported selection action
- **THEN** the system creates or updates a source session with the selected content and provenance metadata
- **THEN** the system opens the drafting workspace for that source session

### Requirement: Source content remains editable before generation
The system SHALL display the captured source content inside the drafting workspace and SHALL allow the user to edit that source content before requesting AI generation or refinement.

#### Scenario: User trims or rewrites the captured source
- **WHEN** the user edits the source content before asking for AI help
- **THEN** the session stores the edited source content
- **THEN** subsequent AI requests for that session use the edited source content rather than the original raw capture

### Requirement: AI transmission requires explicit user action
The system SHALL NOT send captured page content to an AI provider until the user explicitly initiates a generation or refinement action for the active session.

#### Scenario: User only reviews the captured source
- **WHEN** a source session is opened and the user does not request generation or refinement
- **THEN** the system keeps the session local
- **THEN** the system does not transmit the captured content to an AI provider

### Requirement: In-progress sessions persist locally
The system SHALL persist unfinished source sessions, related drafts, and chat history locally until the user discards them or completes export.

#### Scenario: Recover after panel close or tab refresh
- **WHEN** the user reopens the workspace for an unfinished session after closing the panel or refreshing the tab
- **THEN** the system restores the prior source content, draft state, and chat history for that session
