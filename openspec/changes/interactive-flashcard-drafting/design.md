## Context

Today the extension behaves like this:

```text
selection -> background worker -> optional GPT front generation -> save to Anki
                                                |
                                                +-> manual overlay fallback
                                                +-> local offline queue
```

That flow is effective for quick capture, and it already has useful primitives: selection capture, page provenance, OpenAI access, AnkiConnect access, and local persistence for pending work. What it does not have is a durable editing workspace. Once the action fires, the user either accepts a generated front or manually fills one in; there is no session model, no card draft object model, and no place for multi-turn refinement.

The proposed change adds a workspace layer over that baseline:

```text
selection
   |
   v
capture session ----> side panel workspace
                          |        |        |
                          |        |        +-> export approved drafts
                          |        +-> structured card drafts
                          +-> chat / AI refinement
```

## Goals / Non-Goals

**Goals:**
- Keep the current selection-based entry points but route them into a richer drafting workflow.
- Introduce persistent local session state for source content, chat turns, and card drafts.
- Require AI interactions to operate on structured card data rather than a single generated string.
- Let users review and edit cards before export.
- Support AnkiConnect as the primary export target with a non-Anki fallback for MVP.

**Non-Goals:**
- Full-page readability extraction or DOM element picking in MVP.
- Arbitrary custom field mapping for every Anki note type.
- Replacing Anki as an editor or study environment.
- Domain-specific prompt packs, image workflows, or quality scoring in this change.

## Decisions

### 1. Use a side panel as the primary drafting workspace

The current popup is configuration-oriented and the injected overlay is good only for quick confirmation. A multi-step flow needs a persistent surface that survives text review, chat turns, and editing without blocking the page.

**Chosen:** side panel workspace, with current context menu and shortcut retained as launchers.

**Alternatives considered:**
- Injected modal overlay: simpler to reuse from the current manual prompt, but too cramped and fragile for multi-turn work.
- Popup-only workflow: too small and easy to dismiss; poor fit for source + chat + draft triage.

### 2. Store session state locally and model it explicitly

The draft design's value depends on preserving source material, conversations, and draft cards together. The existing queue already shows the extension benefits from local-first durability.

**Chosen:** persist `SourceCapture`, `ChatSession`, and `CardDraft` style records in `chrome.storage.local`.

**Alternatives considered:**
- `chrome.storage.sync`: quota is too small for captured HTML, draft bodies, and chat history.
- Remote backend: adds privacy and operational complexity before the product shape is proven.

### 3. AI must return structured cards and draft mutations

The current `generateFront()` API returns one string. That is insufficient for multi-card workflows or conversational edits like "split this card" or "shorten the back."

**Chosen:** define an AI contract that returns structured draft objects and targeted draft updates.

**Alternatives considered:**
- Continue using plain-text chat completions: hard to validate and hard to merge into draft state safely.
- Let the model rewrite the whole workspace each turn: simpler prompt shape, but brittle and likely to destroy user edits.

### 4. Limit MVP capture to explicit user-selected content

The design draft includes article extraction, DOM picking, and smart section selection. Those are useful, but they are orthogonal to the main product bet, which is structured drafting after capture.

**Chosen:** MVP only requires explicit user-invoked selection capture plus provenance metadata.

**Alternatives considered:**
- Ship auto-article extraction in the same change: attractive demo value, but high extraction complexity and noisy failure modes.
- Require manual copy/paste into the panel: avoids capture work, but regresses from the current extension baseline.

### 5. Export to AnkiConnect first, JSON second

Direct Anki export is already part of the baseline and is central to the product. The fallback format should preserve structured drafts and provenance without forcing premature commitment to lossy flat-file mappings.

**Chosen:** batch export via AnkiConnect; JSON fallback export for MVP.

**Alternatives considered:**
- CSV/TSV fallback: familiar, but poor fit for rich HTML and future multi-field note types.
- Full custom field mapping in MVP: powerful, but expands scope beyond the current front/back baseline.

## Risks / Trade-offs

- **Malformed AI output** -> Validate structured responses strictly and keep the prior draft state intact when a turn fails.
- **Users expect the current one-shot flow to remain fast** -> Keep existing launchers and preserve a quick path during migration.
- **Side panel state can drift from tab selection state** -> Make the background worker the source of truth for session lifecycle and messaging.
- **Large selections may exceed model-friendly size** -> Allow source editing before generation and constrain MVP to explicit selections.
- **Anki note models vary widely** -> Export only to note types the draft representation can satisfy and block incompatible selections.

## Migration Plan

1. Introduce session storage and the side-panel shell without removing existing capture entry points.
2. Route selection actions into the workspace while preserving the legacy manual overlay as a fallback during development.
3. Replace single-string front generation with structured draft generation and refinement.
4. Expand export from single-note save to approved-draft batch export.
5. Remove or demote the legacy overlay only after the workspace reaches parity for the supported MVP flow.

## Open Questions

- Should MVP support only Basic-style front/back notes, or include Cloze in the first cut?
- Should deck and tags be session-level defaults, per-draft values, or both?
- Should reopening an existing session be tab-scoped only, or also available from a recent-sessions list?
