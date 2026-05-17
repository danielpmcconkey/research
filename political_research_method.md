# Political Research Method

A reusable pipeline for researching politically charged topics in a way that
separates documented facts from partisan interpretation, surfaces source
disagreements honestly, and produces output a skeptical reader can verify.

## When to use this

Apply when the topic is politically charged, the documented record is
contested, and the audience needs to be able to *verify* claims rather than
trust an outlet. The output is a doc chain that walks a reader from
question → research → fact extraction → partisan interpretation →
editorial review.

Not appropriate for narrow technical questions, single-source factual
lookups, or topics where one party doesn't dispute the facts.

## Pipeline shape

```
Phase 0: Question designer drafts a balanced question set from a topic
   ↓
Phase 0b: Human pressure-tests the draft and locks in `the_questions.md`
   ↓
Phase A: Neutral fact-finding agents (parallel, one per question)
   ↓
Phase B: Human review + corrections + supplement docs if scope drifted
   ↓
Phase C: Cronkite-bot extracts the verifiable facts from all reports
   ↓
Phase D: Human review of the Cronkite extract
   ↓
Phase E: L-bot + R-bot interpret the Cronkite facts (parallel, partisan,
         per-question with a 400-word ceiling)
   ↓
Phase F: Cronkite-bot fact-checks the synthesis (NEW-FACT POLLUTION ONLY —
         not bloviation removal; see below)
   ↓
Phase G: Human review + flag adjudication + README/summary update
```

Pause between every phase. Evaluate session budget, time, quality, and whether
the next phase is worth running.

## Framing-bias acknowledgment

Question selection biases outcomes more than agent training does. A set of
questions that all ask "is the state overreaching?" will produce a report
slanted toward state overreach even when every individual fact is correctly
sourced — because the questions that would surface the opposite story
weren't asked.

**The human is part of the selection-bias problem.** A topic owner who
genuinely cares about a topic almost certainly has a pole they lean
toward, and their first-draft questions will reflect that lean even when
they try to compensate. The immigration project that motivated this
pipeline began with four enforcement-overreach questions; the owner only
noticed the asymmetry after seeing the agent outputs. The structural
defense is to put a Phase 0 (question designer) between the topic and
the first agent run — and to pressure-test its output rather than the
topic owner's first draft.

**Mitigation:** run paired question sets — one with framing aligned to each
political pole. Disclose this in the final deliverable. Pairs do not produce
balanced journalism; they produce *honest framing about the framing*.

**Asymmetric-question failure mode:** when designing the rationale-side
questions, prefer empirical "did this happen?" questions to causal-efficacy
"does X reduce Y?" questions. The literature on causal efficacy is usually
contested and the agents will shrug; the empirical-record questions produce
concrete lists. Asymmetry in the question design propagates to asymmetry
in the output regardless of framing.

**Scope-exclusion sanity check:** for any fiscal or cost question, exclude
enforcement spending (ICE, CBP, detention buildout) from the cost side —
enforcement is a policy choice, not a consequence of the population's
presence. Counting it inside the cost makes the question circular.

## Bias-leak protection

Downstream agents must not read upstream synthesis documents. The pattern:

- Phase A agents read the question, the Cronkite standard, this method
  doc — they do **not** read any README, SUMMARY, or framing doc.
- Phase C (Cronkite extract) reads the Phase A reports — it does **not**
  read README or SUMMARY.
- Phase E (L-bot, R-bot) reads the Cronkite extract and this method doc
  — it does **not** read README, SUMMARY, or the other side's draft.
- Phase F reads the Cronkite extract and the Phase E drafts — it does
  **not** read README or SUMMARY.

The README and SUMMARY are the *output* of the human's framing. Letting
downstream agents read them imports the human's framing biases into
agents whose job is to produce framing-independent material. Lock the
read-set per phase in the blueprint and enforce it at human review.



## The Cronkite standard

See [The Cronkite Standard](./the_cronkite_standard.md)

## Verification logging

Every URL the fact-finders cite must be marked with a verification status:

- **[F]** Fetched and content extracted in this session
- **[S]** Content available via search-result snippet only; cross-corroborated
- **[X]** Unreachable and not corroborated; treat as unverified

The Cronkite extract should not promote any **[X]** claim to fact.

## Handling blocked primary sources

Government PDFs (DHS, CBO, USCIS, GAO, federal court opinions) frequently
return `403 Forbidden` to agent fetchers. Phase A agents will mark these
`[X]` and they will not pass Cronkite review. The remedy is human
intervention:

- The human downloads the PDF manually (browser, not agent).
- If text extraction is poor, the human OCRs it (Gemini, Adobe, etc.).
- Resulting text files land in the project's `scanned_sources/` folder.
- Cronkite Phase C is re-run with access to `scanned_sources/`; previously
  unverifiable claims promote from `[X]` to `[F]`.

This is the most reliable way to anchor Tier 1 evidence the agents
cannot reach on their own. Budget for it.

## Partisan interpretation layer — rules

1. **Persona language is load-bearing.** Frame the L-bot and R-bot as
   "an honest researcher behind the scenes, working for an L-leaning /
   R-leaning outlet, presenting the simple version to the grand-standers."
   *Not* "a pundit," *not* "a partisan advocate." This persona is why
   both sides will acknowledge inconvenient facts instead of dodging.
2. **Per-question, not per-fact.** Each bot writes one cohesive
   interpretation per question, taking all Cronkite-approved facts for
   that question as input. Per-fact mini-essays produce ~180 short
   responses across an 8-question set, mostly repetitive.
3. **400-word ceiling per question.** No per-point gating. The ceiling
   plus a thoughtful reader does the editorial work — "the audience will
   notice padding" is the operative discipline, not a checklist of
   bloviation rules.
4. **No new facts in the main body.** L-bot and R-bot interpret
   Cronkite-approved facts; they do not introduce facts the extract
   doesn't already contain.
5. **Flagged-for-review escape valve.** If a bot believes Cronkite
   missed or misrepresented a fact, it appends a "Flagged for review"
   section at the end, citing source and explaining the omission. Human
   triage decides whether to incorporate. The 400-word ceiling applies
   to the interpretation, not to flags.
6. **Self-editorial guidance** (baked into the blueprint, not enforced
   downstream): avoid repetition, non-sequitur, whataboutism without a
   directly-comparable Cronkite fact, vibes adjectives ("vile,"
   "heroic"), rhetorical questions, asserted motive without evidence,
   and adjective stacking. These are guidance for the bot to apply to
   itself — Phase F does not enforce them (see below).

## Phase F is fact-pollution-only

Cronkite-bot's Phase F job is to check that the partisan drafts have
not introduced facts that aren't in the extract, or facts that
contradict the extract. Phase F is **not** an anti-bloviation pass.

The original design called for Phase F to enforce the bloviation rules
above. Practice showed that:

1. A thoughtful reader will notice padding without help.
2. Anti-bloviation pressure from a neutral agent against a partisan
   draft produces tonal flattening that erases the L/R distinction the
   pairing exists to surface.

Phase F therefore checks fact pollution only and emits a short flag list
(per-fact, with a proposed fix when the fix is unambiguous). The human
adjudicates at Phase G.

## Roles and human-in-the-loop checkpoints

| Phase | Who | Output |
|---|---|---|
| 0 | Question-designer agent (single) | `the_questions.draft.md` — paired question set with axes-of-dispute, pairing rationale, and pressure-test prompts |
| 0b | Human (with assistant) | `the_questions.md` — locked-in question set after pressure-testing the draft |
| A | Neutral fact-finder agents (one per question, parallel) | Per-question research docs with `[F]/[S]/[X]` verification labels |
| B | Human (with assistant) | Corrections, supplement docs if scope drifted, scanned primaries for blocked PDFs |
| C | Cronkite-bot (single agent) | `cronkite-extract.md` — facts organized by question with tier labels, rejected claims, conflict adjudications |
| D | Human (with assistant) | Approve / push back on the extract; manually OCR primaries Cronkite flagged as unfetchable |
| E | L-bot + R-bot (parallel, partisan) | Per-question 400-word interpretations + "Flagged for review" section if any |
| F | Cronkite-bot (single agent) | Fact-pollution flag list with proposed fixes (NOT bloviation removal) |
| G | Human (with assistant) | Final review, adjudicate F flags, adjudicate E flags, update README and summary |

The human is the project owner at every checkpoint. The assistant orchestrates,
sanity-checks, and surfaces concerns but does not approve content.

## Final deliverable shape

The doc chain in the project folder should include:

- A README that explains the question set and links to every doc
- Per-question fact-finding reports (Phase A output)
- Supplement docs where Phase A scope drifted (from Phase B)
- A consolidated summary across all questions (kept in sync through Phase G)
- The Cronkite extract (Phase C output, edited at F)
- The partisan interpretations document (Phase E output, edited at F) —
  organized per fact, with L and R responses presented side by side,
  alternating which side appears first
- A flag-triage doc if any partisan flags were accepted or rejected

The reader should be able to follow the chain from question → research →
extracted fact → partisan response, with every claim traceable to a
verification-labeled source.
