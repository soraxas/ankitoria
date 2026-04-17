## ADDED Requirements

### Requirement: Workspace exposes structured card drafts
The system SHALL represent generated cards as structured drafts with explicit editable fields instead of a single generated text string.

#### Scenario: Initial generation creates multiple drafts
- **WHEN** the user requests flashcard generation for a source session
- **THEN** the system may create one or more card drafts
- **THEN** each draft is shown with explicit editable fields for front, back, note/card type, deck, and tags

### Requirement: User can refine drafts through session-scoped chat
The system SHALL maintain a chat history for each source session and SHALL allow chat turns to create, rewrite, split, or regenerate draft cards.

#### Scenario: User requests a targeted rewrite
- **WHEN** the user submits an instruction to shorten, rewrite, split, or regenerate an existing draft
- **THEN** the system applies the requested structured draft changes to the active session
- **THEN** the system preserves unaffected drafts and prior chat history

### Requirement: User can manually manage draft cards
The system SHALL allow the user to manually edit draft fields and SHALL support approving, deleting, and duplicating individual drafts before export.

#### Scenario: User edits and approves a draft
- **WHEN** the user changes draft fields and marks the draft approved
- **THEN** the system stores the edited field values
- **THEN** the draft becomes eligible for export

#### Scenario: User duplicates a draft
- **WHEN** the user duplicates an existing draft
- **THEN** the system creates a new draft with copied field values and a distinct identity

### Requirement: Drafts must be validated before approval or export
The system SHALL block approval or export for drafts that do not satisfy the required fields of their selected note/card type and SHALL show actionable validation feedback.

#### Scenario: Required field is missing
- **WHEN** the user attempts to approve or export a draft that is missing a required field
- **THEN** the system prevents the action
- **THEN** the system identifies which required field must be completed
