# PublicVoice — Skill Package for Constrained Professionals

A Claude Code skill that helps professionals in regulated, public-sector, or sensitive roles participate in cross-industry conversations without crossing institutional lines.

## The Problem

You work in government, military, healthcare, finance, education, or critical infrastructure. You have hard-won perspective. You want to contribute to professional conversations — LinkedIn groups, peer networks, conferences, panels. But the cognitive load of boundary-checking every sentence in real time causes analysis paralysis.

The voices with the most ground truth are the ones most likely to self-censor.

This skill separates composition from compliance. Get the thought out first. Check it second.

## What It Does

- **Voice workflow** — Takes stream-of-consciousness input, preserves your authentic voice, structures it, then boundary-checks it. Output sounds like you, not a PR team.
- **Review workflow** — Scans a draft against your boundary map. Flags issues. Provides voice-matched reframes (not corporate rewrites).
- **Story workflow** — Sanitizes a real experience into a shareable structural anecdote without losing the emotional truth.
- **Respond workflow** — Crafts boundary-safe responses to tricky questions with deflection options.
- **Prep workflow** — Generates talking points for a conversation topic, anchored in your thesis positions.
- **Evolve workflow** — Runs silently after every use, updating your voice profile, boundary calibrations, and thesis deck.

## Architecture

```
OBLIGATIONS.md               <- Your constraint layers (canonical source of truth)
  |
SKILL.md                     <- Skill entry point, routing, voice principles
  |
  |-- VoiceProfile.md        <- Your writing voice characteristics
  |-- BoundaryMap.md         <- Green/Yellow/Red zones (derived from OBLIGATIONS.md)
  |-- ThesisDeck.md          <- Your 3-5 core arguments
  |-- DeflectionPhrases.md   <- Pre-loaded redirects for tricky questions
  |-- PublicReferences.md    <- Citable public sources
  |
  |-- Workflows/
      |-- Voice.md           <- Stream of consciousness -> structured post
      |-- Review.md          <- Draft boundary review
      |-- Story.md           <- Experience sanitization
      |-- Respond.md         <- Boundary-safe responses
      |-- Prep.md            <- Talking point generation
      |-- Thesis.md          <- Thesis refinement
      |-- Evolve.md          <- Self-improvement (runs automatically)
```

## Setup

1. Copy the skill directory to your Claude Code skills path
2. Fill in `OBLIGATIONS.md` with your actual constraint layers
3. Fill in `VoiceProfile.md` — run the setup prompts or let it learn from your first few uses
4. Fill in `ThesisDeck.md` with your 3-5 core arguments
5. Fill in `BoundaryMap.md` — derive Green/Yellow/Red from your obligations
6. Fill in `PublicReferences.md` with sources relevant to your domain
7. Customize `DeflectionPhrases.md` for your sector

The skill self-improves with use via the Evolve workflow. Your initial setup doesn't need to be perfect.

## Key Design Decisions

- **Voice preservation is the prime directive.** Boundary-safe output that doesn't sound like you won't get posted. Then the skill failed.
- **Explicit invocation only.** This skill does NOT run in the background. Your private environment is unconstrained. PublicVoice activates only when you decide to take something public.
- **Constraints are evidence-based.** Every Red/Yellow zone item traces back to a specific obligation you've actually agreed to — not generic "best practice."
- **Stream of consciousness is the input format.** Not a problem to fix. The skill is designed for raw, unstructured, emotional input.
- **Context/medium/audience is mandatory.** The skill asks if uncertain. A group thread reply has different tolerance than a public LinkedIn post.

## Customization Points

Everything marked with `{{PLACEHOLDER}}` needs your input. The files are structured so you can:

- Replace sector-specific examples with your own
- Add/remove constraint layers (you might have 2 or 5, not 3)
- Customize voice profile as the skill learns your patterns
- Add domain-specific deflection phrases
- Build your own thesis deck and reference library

## Requirements

- Claude Code (CLI, desktop, or IDE extension)
- Works with any Claude model (Opus recommended for voice fidelity)

## License

Free to use, adapt, and share. Attribution appreciated but not required.

Built for practitioners in hard environments who have something valuable to say — and want to say it responsibly.
