# Humanizer Protocol (midi-research)

Used by `/ars-humanize` and by the optional humanizing pass in `academic-pipeline`, between Stage 2 and
Stage 2.5. It rewrites stiff, formulaic prose so that it reads naturally and sounds like its author.

## What it is for

It improves the writing. It is not a tool for hiding AI use:

- Do not aim at, test against, or report an AI-detector score, and do not promise that text will pass one.
- Do not add deliberate mistakes, odd characters, or random word swaps.
- Do not invent personal experience, anecdotes, opinions, fieldwork, or data to make text feel human.
- Do not remove or weaken an AI-use statement. Count this pass as AI language editing in the
  disclosure (`disclosure` mode) when the venue or institution asks for one.

If the user asks for any of these, say which part this pass does not do, and offer the rest.

## Voice

Use the first of these that exists:

1. The Style Profile in the Material Passport (`shared/style_calibration_protocol.md`).
2. Samples of the user's own earlier writing. Ask once. Three or more work best.
3. Otherwise, plain academic prose for the discipline. Say that no personal voice was used.

Discipline and venue rules come before personal style. Keep the language and spelling variety of the draft.

## What to change

Work paragraph by paragraph, with `academic-paper/references/writing_quality_check.md` as the checklist:

- inflated or vague words, throat-clearing openers, and sentences that only announce what comes next
- sections that all follow one template, lists of three padded to fit, and repeated "not X but Y" contrasts
- strings of connectives ("Moreover", "Furthermore", "Additionally") that stand in for an argument
- long runs of sentences with the same shape, when they make the passage hard to read
- general statements where the draft already holds the specific detail: use that detail
- closing lines that only repeat the paragraph

Leave a passage alone when it is already clear. A light edit that keeps good sentences beats a full rewrite.

## What must not change

- numbers, units, statistics, dates, equations, table and figure content
- citations, citation markers (`<!--ref:-->`, `<!--anchor:-->`), and which claim each one supports
- direct quotations, titles, names, and defined technical terms
- the strength of each claim, its hedges, and its limits (`shared/references/claim_strength_ladder.md`)
- headings, section order, and required statements (ethics, funding, conflicts, data, AI use)
- the word limit

When a sentence is unclear, and a rewrite would mean guessing the meaning, leave it and ask the author.

## Steps

1. Save the original unchanged. Write the result to a new file, such as `draft_humanized.md`.
2. Edit as above.
3. When Python is available, compare the two files, with the plugin or repository root in front of `scripts/`:

   ```text
   python3 scripts/check_revision_token_conservation.py pair --source <original> --revision <humanized>
   ```

   Restore every number or citation that changed by accident. The script does not see meaning, so a
   clean result is not proof that the meaning held. If it cannot run, compare them by reading, and say so.
4. Reread each changed paragraph against the original for meaning, claim strength, and citation placement.
5. Show the user a short summary of the kinds of edits, three to five before/after examples, any
   passages left for the author, and the script result. Ask whether to use the new version, use
   parts of it, or keep the original.

## In the pipeline

- Offer it at the checkpoint after Stage 2, before Stage 2.5. Also offer it when a user enters the
  pipeline with a finished draft, before Stage 2.5 runs. It is optional: skip it unless the user says yes.
- The orchestrator does not rewrite prose itself. It dispatches `academic-paper`'s `draft_writer_agent`
  with this protocol, the draft, and the Style Profile when one exists.
- The version the user picks becomes the Stage 2 paper that goes to Stage 2.5, which checks it in full.
  Record the choice, and that AI language editing took place, for Stage 6 and the disclosure.
- Do not run it after Stage 2.5. Later stages bind the draft to recorded hashes and review findings, and
  a full-text rewrite would make them stale. Revision rounds follow the Style Profile instead.
