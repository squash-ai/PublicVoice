# Evolve Workflow

Update the PublicVoice skill's reference documents based on observed usage patterns. Runs automatically at the END of every other workflow — not invoked directly.

## Why This Exists

The skill's reference documents are living documents. Each time the user composes, reviews, or discusses public communication, the skill learns. This workflow captures that learning.

## Trigger

Runs silently at the end of every Voice, Review, Story, Respond, and Prep workflow.

## Steps

### 1. Voice Pattern Check
Compare the user's input against `VoiceProfile.md`:
- New patterns observed? Append with date annotation.
- Contradictions? Add as "context-dependent variation" — don't overwrite base patterns.
- Confirmations? Reinforces confidence in existing profile.

### 2. Boundary Calibration
- User accepted a reframe? Boundary call was correct. No action.
- User rejected a reframe ("no that's fine to say")? Boundary was too strict. Note calibration in `BoundaryMap.md`.
- User caught something we missed? Add to BoundaryMap.
- New edge case? Add to Edge Cases section.

### 3. Thesis Evolution
- New thesis emerging? Note as "Thesis Draft" at bottom of `ThesisDeck.md`. Don't promote without user confirmation.
- Existing thesis refined? Update the "Safe to say" line.
- Thesis no longer resonates? Flag for review, don't delete.

### 4. Deflection Library
- User improvised a redirect that worked? Add to `DeflectionPhrases.md`.
- Documented deflection felt too stiff? Update to match actual language.

### 5. Reference Updates
- New public source used? Add to `PublicReferences.md`.
- Source outdated? Mark with date note.

### 6. Constraint Layer Sync
Check `OBLIGATIONS.md` against current skill state:
- Constraint changed? Flag for BoundaryMap reconciliation.
- Constraint expiring? Flag for cleanup.
- New constraint added? Derive new BoundaryMap entries.

**Constraint layer changes are always flagged to the user — not silently updated.**

## Output

- **No updates:** Silent.
- **Minor updates:** Silent. Apply changes.
- **Significant updates:** Brief mention of what changed.

## Principles

- Background maintenance, not a user-facing feature
- VoiceProfile updates are additive — don't overwrite, add variations
- BoundaryMap calibrations require actual user feedback, not inference
- Constraint changes require explicit user review
- All updates include a date for staleness assessment
