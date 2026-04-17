## 1. Session and workspace foundation

- [ ] 1.1 Define local data models and storage flow for source captures, chat sessions, and card drafts
- [ ] 1.2 Add a side-panel workspace shell and route current selection entry points into it
- [ ] 1.3 Persist and recover in-progress sessions across panel close and tab refresh

## 2. Structured AI drafting

- [ ] 2.1 Replace single-question generation with structured draft generation for one or more cards
- [ ] 2.2 Add session-scoped chat/refinement actions that mutate draft cards without discarding preserved user edits
- [ ] 2.3 Add draft validation and approval state for export readiness

## 3. Export and compatibility

- [ ] 3.1 Extend the Anki connector to export approved drafts in batch with deck/note-type compatibility checks
- [ ] 3.2 Add JSON fallback export that preserves draft fields and source provenance
- [ ] 3.3 Preserve or phase out the legacy quick-capture overlay based on workspace parity for the supported MVP flow
