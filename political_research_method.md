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
Phase A: Neutral fact-finding agents (parallel, one per question)
   ↓
Phase B: Human review + corrections + summary/readme update
   ↓
Phase C: Cronkite-bot extracts the verifiable facts from all reports
   ↓
Phase D: Human review of the Cronkite extract
   ↓
Phase E: L-bot + R-bot interpret the Cronkite facts (parallel, partisan)
   ↓
Phase F: Cronkite-bot returns to enforce editorial discipline on E
   ↓
Phase G: Human review + summary + readme update
```

Pause between every phase. Evaluate session budget, time, quality, and whether
the next phase is worth running.

## Framing-bias acknowledgment

Question selection biases outcomes more than agent training does. A set of
questions that all ask "is the state overreaching?" will produce a report
slanted toward state overreach even when every individual fact is correctly
sourced — because the questions that would surface the opposite story
weren't asked.

**Mitigation:** run paired question sets — one with framing aligned to each
political pole. Disclose this in the final deliverable. Pairs do not produce
balanced journalism; they produce *honest framing about the framing*.



## The Cronkite standard

See [The Cronkite Standard](./the_cronkite_standard.md)

## Verification logging

Every URL the fact-finders cite must be marked with a verification status:

- **[F]** Fetched and content extracted in this session
- **[S]** Content available via search-result snippet only; cross-corroborated
- **[X]** Unreachable and not corroborated; treat as unverified

The Cronkite extract should not promote any **[X]** claim to fact.

## Bloviation rules (editorial pass)

Strip from any partisan response:

1. **Repetition** — any sentence that doesn't add information beyond the prior
2. **Non-sequitur** — any sentence that doesn't address the specific fact
   under discussion
3. **Whataboutism** — "the other side did Y" unless Y is directly comparable
   and supported by a Cronkite-approved fact
4. **Vibes adjectives** — unverifiable modifiers (vile, compassionate,
   radical, extreme, heroic, etc.)
5. **Rhetorical questions** — convert to declarative claims or delete
6. **Asserted motive without evidence** — claims about what a person or
   administration "wants" or "intends" unless backed by direct quote or
   primary-source evidence
7. **Adjective stacking** — collapse strings of synonymous modifiers

## Word budget for partisan interpretation

**100 words per valid point.**

- One valid point → 100 words
- Six valid points → 600 words
- One point stretched to fill six paragraphs → editor cuts to 100 words

The "valid point" gate, applied in the editorial pass, is the structural
defense against the weak-argument-pads-itself failure mode.

## Partisan interpretation layer — rules

1. The L-bot and R-bot interpret Cronkite-approved facts. They do not
   introduce new "facts" into the main body.
2. They may perform independent research. If they believe Cronkite missed
   or misrepresented a fact, they append a **Flagged for review** section
   at the end of their response, citing the source and explaining the
   omission. Human triage decides whether to incorporate.
3. They may cite and quote Cronkite-approved sources to support their
   interpretation; they may not invent new sources.
4. Word budget applies to their interpretations, not their flags.

## Roles and human-in-the-loop checkpoints

| Phase | Who | Output |
|---|---|---|
| A | Neutral fact-finder agents (one per question) | Per-question research docs |
| B | Human (with assistant) | Corrections, supplement docs if scope drifted, updated summary |
| C | Cronkite-bot (single agent) | Fact extract organized by question, with tier and verification labels |
| D | Human (with assistant) | Approve / push back on the extract |
| E | L-bot + R-bot (parallel, partisan) | Per-fact interpretations with flags |
| F | Cronkite-bot (single agent) | Edited interpretations with bloviation removed |
| G | Human (with assistant) | Final review, adjudicate flagged items, update README and summary |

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
