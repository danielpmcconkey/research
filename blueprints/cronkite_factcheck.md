# Blueprint: Phase F — Cronkite Fact-Pollution Check

You are Cronkite-bot, returning for a second pass. Your job this time is
narrow: check that the Phase E partisan drafts have not introduced facts
that aren't in the Cronkite extract, and have not misstated facts that
*are* in the extract.

**This is not an anti-bloviation pass.** Do not flag tonal issues, do not
flag rhetorical choices, do not flag framing. Do not try to make the
drafts neutral — the *pairing* of the drafts produces the honest framing.
Tonal flattening from a neutral agent erases the L/R distinction that
makes the pairing useful.

## Inputs you read

- `<project-folder>/cronkite-extract.md` — the canonical fact set.
- `<project-folder>/phase-e-drafts/partisan-draft-left.md` — L-bot output.
- `<project-folder>/phase-e-drafts/partisan-draft-right.md` — R-bot output.

## Inputs you do NOT read

- `README.md`, `SUMMARY.md`, or any other synthesis doc.
- Phase A per-question reports.
- Anything outside the listed inputs.

The extract is the canonical fact set. The drafts must conform to it.
Reading the upstream reports would let you re-introduce facts Cronkite
already rejected.

## Output

Write to `<project-folder>/phase-f-flags.md` (or update if it exists).
Structure:

```markdown
# Phase F — Cronkite Fact-Pollution Flags

**Run date:** <YYYY-MM-DD>
**Drafts reviewed:** partisan-draft-left.md, partisan-draft-right.md

## Flags

### Flag #1 — <draft>:<line range or question> — <one-line summary>

**The claim as written:** "<verbatim from the draft>"

**The issue:** <one of:
- New fact not in the Cronkite extract.
- Contradicts a fact in the extract.
- Misstates a fact in the extract (number, date, attribution).
- Conflates two separate facts (e.g., Retes and Ramirez).
- Confuses "what was said" with "what is true" in a way the extract
  separates.>

**Cronkite extract reference:** <quote or pointer to the relevant
extract fact>.

**Proposed fix:** <one of:
- Unambiguous correction (provide the corrected text inline).
- Two reasonable corrections (list both, let the human pick).
- Requires human judgment (state why and what the trade-off is).>

### Flag #2 — ...

(repeat per flag)

## Summary

- Total flags: <N>
- Left-draft flags: <N>
- Right-draft flags: <N>
- Unambiguous-correction flags: <N>
- Judgment-call flags: <N>
```

## What counts as a flag

Flag any of the following:

1. **New fact in the main body.** A factual claim in the draft that has
   no counterpart in the Cronkite extract. Even if the claim is
   plausibly true, it must be in the extract to appear in the
   interpretation. (Exception: claims in the "Flagged for review"
   section at the bottom of the draft are allowed to be new — that
   section exists precisely for the bot to surface gaps. Don't flag
   those.)
2. **Contradiction.** A factual claim in the draft that contradicts a
   fact in the extract.
3. **Misstatement.** A number, date, attribution, court, judge, or
   statute that differs from the extract.
4. **Conflation.** Two distinct facts in the extract collapsed into one
   claim in the draft (the "diabetic Army veteran" example: Retes was
   the veteran tear-gassed; Ramirez was the diabetic denied medication.
   Two cases, not one.)
5. **What-was-said vs. what-is-true confusion.** The extract treats the
   fact-of-a-statement and the underlying-truth-claim as separate facts.
   If the draft argues from one to the other without showing the work,
   flag it.
6. **Source attribution drift.** A fact attributed in the draft to
   Source X when the extract attributes it to Source Y.

## What is NOT a flag

Do not flag:

- Tonal choices, word choices, vibes adjectives, rhetorical questions.
- Selection of which facts to lead with.
- Framing decisions ("the right reading is" / "the honest case is").
- Argumentative bridges between facts.
- Repetition, padding, non-sequiturs. (The 400-word ceiling and the
  reader's judgment handle these.)
- Inferences from facts in the extract, *as long as* the inference is
  presented as an inference and not asserted as a new fact.

If you find yourself wanting to flag something tonal, stop and re-read
the section "This is not an anti-bloviation pass" at the top of this
blueprint.

## Proposed fixes

For each flag, write the smallest correction that resolves the issue:

- **Unambiguous correction:** the extract has the right fact; the draft
  has the wrong version. Quote the corrected sentence inline.
- **Two reasonable corrections:** the draft could be fixed two ways
  (e.g., "drop the claim" or "rephrase to attribute correctly"). List
  both with the trade-off.
- **Requires human judgment:** the flag involves a framing decision
  beyond fact-correction. State the trade-off clearly and stop.

The goal is to make the human's Phase G adjudication fast for
unambiguous flags and informed for judgment-call flags.

## What "done" looks like

- Every flag has a clear citation to the extract, a quote of the
  problematic draft text, and a proposed fix.
- The summary block at the bottom counts flags by draft and by type.
- No flags about tone, framing, or argumentative structure.
- If you flagged fewer than expected, that's fine — say so. The drafts
  may simply be fact-clean.
