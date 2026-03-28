# PublicVoice

**Stop self-censoring. Start contributing.**

A skill for [Claude Code](https://claude.ai/code) that helps professionals in regulated, sensitive, or high-visibility roles share their perspective publicly — without crossing lines they've agreed to respect.

---

> *The voices with the most ground truth are the ones most likely to self-censor.*

You work in government, military, healthcare, finance, education, or critical infrastructure. You have hard-won insight that people in other industries would benefit from hearing. But every time you start typing a LinkedIn post or drafting talking points for a panel, the same thing happens: you freeze. Not because you don't have something to say — but because the cognitive load of boundary-checking every sentence in real time kills the thought before it lands.

PublicVoice fixes this by separating **composition** from **compliance**. Get the thought out first. Check it second. Keep your voice the whole time.

## How It Works

| You say... | PublicVoice runs... | You get... |
|---|---|---|
| *Raw stream of consciousness brain dump* | **Voice** workflow | Structured post that sounds like you, not a PR team |
| *"Is this safe to post?"* | **Review** workflow | Line-by-line boundary check with voice-matched reframes |
| *"Turn this experience into something shareable"* | **Story** workflow | Pattern-level anecdote — real insight, no fingerprints |
| *"Someone asked me about X"* | **Respond** workflow | Boundary-safe response with deflection options |
| *"Prep me for this conversation"* | **Prep** workflow | Talking points anchored in your thesis positions |
| *"Refine my arguments"* | **Thesis** workflow | Pressure-tested, press-ready positions |

Every workflow ends with an automatic **Evolve** pass that updates your voice profile, boundary calibrations, and thesis deck. The skill gets sharper every time you use it.

## The Core Idea

**Share the pattern, not the project. Talk about the problem space, not the solution details.**

Your constraints create a unique and valuable perspective. Hard environments produce hard-won insight. PublicVoice helps you extract that insight and share it at the structural level — where it's both safe and most useful to others.

```
BEFORE POSTING — CHECK:

1. Am I speaking structurally (about this TYPE of org)
   or institutionally (about MY org)?                    -> Structural only

2. Could someone identify my specific employer
   from this?                                            -> If yes, abstract further

3. Am I signaling anything about vendors,
   procurement, or internal decisions?                   -> If yes, stop

4. Would I be comfortable seeing this quoted
   in a news article with my name and title?             -> If no, reframe

5. Am I criticizing my employer specifically,
   or describing a systemic challenge?                   -> Systemic only

IF IN DOUBT: Ask a question instead of making a statement.
```

## What's In The Box

```
OBLIGATIONS.md               <- Your constraint layers (the canonical source of truth)
SKILL.md                     <- Entry point — routing, voice principles, activation model
VoiceProfile.md              <- Your writing voice characteristics (learns over time)
BoundaryMap.md               <- Green/Yellow/Red zones (derived from your obligations)
ThesisDeck.md                <- Your 3-5 core arguments
DeflectionPhrases.md         <- Pre-loaded redirects for tricky questions
PublicReferences.md          <- Citable sources (say "the research shows" instead of "at my org")
Framework.md                 <- Standalone reference — the full framework without the skill engine

Workflows/
  Voice.md                   <- Stream of consciousness -> structured post
  Review.md                  <- Draft boundary review
  Story.md                   <- Experience sanitization
  Respond.md                 <- Boundary-safe responses
  Prep.md                    <- Talking point generation
  Thesis.md                  <- Thesis refinement
  Evolve.md                  <- Self-improvement (runs automatically after every workflow)
```

## Quick Start

1. Clone this repo into your Claude Code skills directory
2. Fill in `OBLIGATIONS.md` — your actual constraint layers (employment, service, contracts, ethics)
3. Fill in `VoiceProfile.md` — or just start using the skill and let Evolve learn your voice
4. Fill in `ThesisDeck.md` — what are the 3-5 arguments you keep coming back to?
5. Customize `BoundaryMap.md`, `DeflectionPhrases.md`, and `PublicReferences.md` for your sector

Everything marked with `{{PLACEHOLDER}}` needs your input. Your initial setup doesn't need to be perfect — the Evolve workflow refines it with every use.

## Design Principles

**Voice preservation is the prime directive.** If the output doesn't sound like you, you won't post it. Then the skill failed. PublicVoice preserves your sentence rhythm, vocabulary, emotional register, and rhetorical patterns. It structures and boundary-checks — it does not rewrite.

**Explicit invocation only.** Your private environment is your safe space. PublicVoice activates only when you decide to take something from private to public. That transition is always deliberate.

**Constraints are evidence-based.** Every Red/Yellow zone item traces back to a specific obligation you've actually agreed to — not generic "best practice" or anxiety.

**Stream of consciousness is the input format.** Not a problem to fix. A feature to work with. The skill is designed for raw, unstructured, emotional input.

## Who This Is For

Anyone whose professional perspective carries institutional weight — even when speaking as an individual. If you've ever thought *"I have something valuable to say but I'm not sure where the line is"* — this is for you.

The standalone [Framework.md](Framework.md) works without Claude Code as a fill-in-the-blanks reference. The full skill package with workflows requires [Claude Code](https://claude.ai/code) (CLI, desktop, or IDE extension). Opus recommended for voice fidelity.

## License

[MIT](LICENSE) — use it, fork it, adapt it, share it.

Built for practitioners in hard environments who have something valuable to say.
