# Voice Workflow

Transform raw stream-of-consciousness input into structured, boundary-safe output that preserves the user's authentic voice.

This is the default workflow. When someone dumps unstructured thoughts without specifying a workflow, route here.

## Why This Exists

The user's natural mode may be stream of consciousness. In person, it works. Online, the cognitive load of boundary-checking while composing causes paralysis. This workflow separates those two operations: structure first (preserving voice), check second (applying boundaries).

## Input

Raw, unstructured text. May include run-on sentences, missing punctuation, incomplete thoughts, emotional asides, mixed tenses, dashes instead of periods. All of this is signal. None of it is noise.

## Context Intake (MANDATORY)

Before processing, establish context/medium/audience per SKILL.md rules. If any are unclear, ask ONE targeted question. Examples:

- "Is this a reply in a group thread, or a standalone post?"
- "Who's in this group — all practitioners, or mixed with vendors/execs?"
- "LinkedIn post or group thread reply? The boundary tolerance is different."

Do NOT ask all three as a questionnaire. Pick the most uncertain one and infer the rest.

## Steps

### 1. Extract Voice Fingerprint

Before restructuring anything, analyze the raw input and note:

**Rhythm:** Average sentence length, variation pattern, use of fragments
**Register:** Formality level, contraction use, edge language
**Emotional arc:** Trajectory (frustrated -> resolved?), energy peaks, landing
**Signature moves:** Metaphors, rhetorical patterns, self-reference style, characteristic phrases

Cross-reference with `VoiceProfile.md` to confirm alignment.

### 2. Identify the Core Beats

Find the 2-5 distinct points being made. Write them as bare assertions before doing anything else.

### 3. Structure Around the Beats

Rebuild with structure, wearing the voice fingerprint as a constraint:

**What you may change:** Order of ideas. Grammar that obscures meaning. Genuine redundancy. Unclear referents.

**What you may NOT change:** Vocabulary level. Contraction patterns. Sentence length rhythm. Emotional register. Metaphors and images. Starting sentences with "And" or "But." Fragments used for emphasis.

### 4. Calibrate for Medium

- **Public post:** More structured, hook matters, higher boundary sensitivity
- **Group thread reply:** More conversational, shorter, lower blast radius
- **Conference/panel:** More narrative, builds to a moment
- **Email/DM:** Most latitude, but screenshots exist

### 5. Boundary Check

AFTER the voice-faithful version exists, run the full check:

1. Load `BoundaryMap.md`
2. Scan every sentence: GREEN (keep), YELLOW (reframe in user's voice), RED (flag)
3. Apply the Press Test calibrated to the medium

**Yellow zone reframes must match the voice.** If the user says "we" and it needs to become structural, don't write "Large organizations often find..." — match their register.

### 6. Voice Fidelity Check

- [ ] Would the user recognize this as something they'd say?
- [ ] Does it still have the emotional arc of the original?
- [ ] Are their characteristic phrases and rhythms intact?
- [ ] If read aloud, does it sound like a person talking or a document performing?

## Output Format

```
## Voice Output

### Context
[Medium] — [Audience] — [Conversation context]

### Your Voice (ready to post)
[The structured, boundary-safe output in the user's voice]

### What I Kept
- [Voice elements preserved]

### What I Changed
- [Changes and why]

### Boundary Check
- X lines GREEN
- Y lines reframed (YELLOW -> GREEN)

### Press Test: PASS / CALIBRATED PASS
```
