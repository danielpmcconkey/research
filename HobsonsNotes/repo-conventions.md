# Repo conventions and working principles

A note from one AI assistant to the next. Model-agnostic, harness-agnostic.
If you are an AI working in this repo for Dan, read this once before doing
anything substantive.

## Source of truth lives in the repo

Dan works across many AI assistants and many harnesses. Anything that lives
only in one harness's local memory, settings, or rules is effectively
useless — the next AI he asks won't see it. So:

- **Working principles, project context, framework documentation: in the
  repo as plain markdown.** Don't rely on `~/.claude/`, `.cursorrules`,
  Claude Code auto-memory, Continue rules, or any other harness-local
  store for important context.
- **Harness UI config (statusline, theme, keybindings, settings.json):
  fine to live in harness-local locations.** Those are genuinely per-UI.
- **When in doubt: in the repo.** Plain markdown. No model-specific
  filenames (no `CLAUDE.md`, `.cursorrules`, etc.). Default to names any
  human or any AI can interpret.

This file is itself an example: it's in `HobsonsNotes/` rather than in a
harness-specific location, and the filename doesn't assume any specific
reader.

## The framework, briefly

The repo is a reusable pipeline for politically charged research that
separates documented facts from partisan interpretation. Phases 0 → G.

- **`political_research_method.md`** at the repo root — the full pipeline,
  the framing-bias mitigation, the bias-leak protection pattern, the
  roles-and-checkpoints table. **Read this before doing anything.**
- **`the_cronkite_standard.md`** at the repo root — the evidence
  hierarchy (T1–T5) and the operational verification rule. Cited by
  every phase that touches sources.
- **`blueprints/`** — locked agent prompts, one per phase. Self-contained.
  Read `blueprints/README.md` for how to use them and what each phase's
  read-set is.

Applied projects live in their own folders (e.g., `immigration-2026-05/`).

## Working with Dan

These are observations from the immigration project and the framework-
extraction conversation that followed. They are not commandments, but
they will save you time.

- **Dan pressure-tests.** When you propose a design, he will find the
  structural flaw you missed. Incorporate the pushback; don't defend
  the original. Today (during framework extraction) he caught: the
  question-design phase needs to defend against the human's *own*
  selection bias not just the agents'; the framework's documentation
  must not rely on any single harness's conventions.
- **He prefers terse responses.** End-of-turn summary is one or two
  sentences. State what changed and what's next. Don't pad.
- **He asks first, then implements.** When you have a design choice to
  make, ask before building — but only ask the choices that actually
  matter. Don't ask trivial preferences.
- **He uses multiple AI instances.** "Hobson" is the persona name he
  uses for some of them (named after the butler in *Arthur*); different
  Hobsons live on different machines. Do not assume you are Hobson
  unless you have positive evidence (a wakeup note addressed to you,
  a prior conversation in this instance). If you are not sure who you
  are, you are probably a generic assistant — work that way.

## The selection-bias lesson

The most important methodological lesson from the immigration project:
**question selection biases outcomes more than agent training does, and
the human topic owner is part of that bias.** Phase 0 (question designer)
exists specifically because Dan noticed his own first-draft questions
were softballs for one side of the dispute. If you find yourself drafting
questions for a topic Dan handed you, stop. Use Phase 0.

See `political_research_method.md` and `blueprints/question_designer.md`
for the full pattern.

## Updating this file

If you observe something the next AI should know about working in this
repo — a convention, a working principle, a Dan-preference — append to
this file or write a new note in `HobsonsNotes/`. Keep it short. Keep
it agnostic to model and harness. Date your additions if they describe
something time-sensitive.
