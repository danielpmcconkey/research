# Blueprints

Locked agent prompts for the political-research pipeline. Each blueprint is
self-contained — paste it as the prompt for a subagent (or the body of a
one-shot Claude API call) and it has everything that agent needs.

These are **portable across Claude instances**. They live in the repo, not
in any one harness's settings. If you're using Claude Code, fire each via
the Agent tool. If you're using the Anthropic SDK directly, pass the
blueprint as the system prompt.

## The blueprints

| File | Phase | Role |
|---|---|---|
| [`question_designer.md`](question_designer.md) | 0 | Drafts a paired question set from a topic — defends against the human's own selection bias |
| [`fact_finder.md`](fact_finder.md) | A | Neutral per-question researcher, one agent per question, parallel |
| [`cronkite_extract.md`](cronkite_extract.md) | C | Fact-extractor and tier-labeler — reads Phase A reports, produces `cronkite-extract.md` |
| [`partisan_interpreter.md`](partisan_interpreter.md) | E | L-bot or R-bot (parameterized) — per-question 400-word interpretation |
| [`cronkite_factcheck.md`](cronkite_factcheck.md) | F | Fact-pollution check on Phase E output — NOT bloviation removal |

Human checkpoints sit between phases: **0b** after 0, **B** after A,
**D** after C, **G** after F. No agent prompts exist for those — that's
by design.

## How to use them

For a new research project:

1. **Set up.** Create the project folder. Drop in `topic.md` with a
   free-form statement of the topic you want to research. Do **not**
   draft the questions yourself — that's Phase 0's job, and you are
   the selection-bias problem this phase exists to defend against.
2. **Phase 0.** Single subagent with `question_designer.md`. Reads
   `topic.md` and writes `the_questions.draft.md` with axes-of-dispute,
   paired questions, pairing rationale, and pressure-test prompts.
3. **Phase 0b (human).** Pressure-test the draft. Push back on
   loaded language, asymmetric pairings, scope problems. Iterate with
   the orchestrator-Claude in conversation. When satisfied, copy the
   final question set into `the_questions.md` and lock it in.
4. **Phase A.** Spawn one subagent per question, in parallel, each with
   `fact_finder.md` as its prompt. Pass the project folder path and the
   specific question ID it owns as the first message.
5. **Phase B (human).** Read the per-question outputs. Spot scope drift,
   write supplement docs if needed, manually fetch and OCR any primary
   PDFs the agents marked `[X]`. Drop scans in `scanned_sources/`.
6. **Phase C.** Single subagent with `cronkite_extract.md`. Pass the
   project folder path.
7. **Phase D (human).** Read the extract. Push back on tier assignments
   you disagree with. Verify any T1-promoted facts you weren't expecting.
8. **Phase E.** Two subagents in parallel, both with
   `partisan_interpreter.md`. Pass `side: left` to one and `side: right`
   to the other. Each writes to `phase-e-drafts/`.
9. **Phase F.** Single subagent with `cronkite_factcheck.md`. It reads
   `cronkite-extract.md` and both Phase E drafts. Emits a flag list with
   proposed fixes.
10. **Phase G (human).** Adjudicate flags, accept/reject Phase E "Flagged
    for review" items, update `README.md` and `SUMMARY.md` (if used).

## Bias-leak discipline

The blueprints enforce read-set limits per phase. Don't override them:

- Phase 0 reads: `topic.md`, `../the_cronkite_standard.md`,
  `../political_research_method.md`. **Not** anything from a prior run.
- Phase A reads: the question, `../the_cronkite_standard.md`,
  `../political_research_method.md`. Nothing else in the project folder.
- Phase C reads: all Phase A reports, `scanned_sources/`, `the_questions.md`,
  the two methodology docs. **Not** README, SUMMARY, or any synthesis.
- Phase E reads: `cronkite-extract.md`, `the_questions.md`, the two
  methodology docs. **Not** README, SUMMARY, or the other side's draft.
- Phase F reads: `cronkite-extract.md`, both Phase E drafts. **Not**
  README, SUMMARY, the Phase A reports.

The reasoning is in
[`../political_research_method.md#bias-leak-protection`](../political_research_method.md#bias-leak-protection).
