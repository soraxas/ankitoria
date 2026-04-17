## ADDED Requirements

### Requirement: Approved drafts can be exported to AnkiConnect
The system SHALL query available decks and supported note types when AnkiConnect is reachable and SHALL export approved drafts through a single user-triggered export action.

#### Scenario: Batch export succeeds through AnkiConnect
- **WHEN** the user exports approved drafts while AnkiConnect is reachable
- **THEN** the system submits each approved draft to the selected compatible deck and note type
- **THEN** the system reports success or failure for each submitted draft

### Requirement: The system provides a non-Anki fallback export
The system SHALL allow the user to export approved drafts as a JSON file when AnkiConnect is unavailable or when the user explicitly chooses file export.

#### Scenario: Fallback export while AnkiConnect is unavailable
- **WHEN** the user chooses export and AnkiConnect cannot be reached
- **THEN** the system offers a JSON export containing the approved drafts and their source provenance

### Requirement: Exported drafts preserve source provenance
The system SHALL attach source URL, page title, and capture timestamp to exported drafts in a form that remains accessible after export.

#### Scenario: Provenance is included in exported output
- **WHEN** a draft is exported to AnkiConnect or JSON
- **THEN** the exported representation includes the source URL, page title, and capture timestamp associated with that draft

### Requirement: Incompatible note types are blocked
The system SHALL prevent export to note types whose required fields cannot be satisfied by the current draft representation.

#### Scenario: User selects an unsupported note type
- **WHEN** the user selects a note type that requires fields not provided by the draft model
- **THEN** the system marks the note type as incompatible for export
- **THEN** the system prevents export until the user selects a compatible note type
