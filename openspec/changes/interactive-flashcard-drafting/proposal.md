## Why

The current extension is optimized for one-shot capture: select text, optionally ask GPT for a front-side question, then save immediately to Anki or a local queue. That baseline is fast, but it does not support the product direction described in the draft design: conversational refinement, multi-card drafting, or explicit review of structured card fields before export.

This change introduces a drafting workflow on top of the existing capture and Anki integration rather than replacing them outright. The goal is to make card creation iterative and reviewable while staying grounded in the extension's current selection-first approach.

## What Changes

- Add a side-panel drafting workspace launched from the existing selection entry points.
- Capture selected page content into a persistent source session with URL, page title, and capture timestamp.
- Replace single-string GPT front generation with structured AI card drafting that can produce and refine one or more card drafts.
- Expose editable draft fields for front, back, note/card type, deck, and tags before export.
- Export approved drafts in batch to AnkiConnect and provide JSON fallback export when direct sync is unavailable.
- Preserve the existing quick-capture path as a compatibility baseline during migration.

## Capabilities

### New Capabilities
- `capture-sessions`: Create persistent source sessions from selected web content with editable source text and provenance.
- `card-drafting-workspace`: Review, refine, and approve structured flashcard drafts in a session-oriented side panel.
- `anki-draft-export`: Export approved drafts to AnkiConnect or JSON while preserving source metadata.

### Modified Capabilities
- None.

## Impact

- Affected code: `background.js`, `contentScript.js`, `chatgptProvider.js`, `ankiProvider.js`, popup/options surfaces, and new side-panel UI/state modules.
- Affected systems: Chrome extension messaging, local storage/session state, OpenAI integration, and AnkiConnect export flow.
- Scope implications: introduces persistent draft/session data models and moves the primary UX from a modal prompt toward a workspace flow.
