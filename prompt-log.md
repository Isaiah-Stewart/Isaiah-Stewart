# Prompt Log

One entry per session that changed a file. Newest entries are appended at the bottom.
Past entries are never edited and earlier sessions are never backfilled.

---

## 2026-09-20

**What I asked:** Set up this repository as a public portfolio. Five things: (1) build the
skeleton — `README.md`, `RESUME.md`, `AGENTS.md`, `CLAUDE.md`, `prompt-log.md`, `.gitignore`,
plus `capabilities/`, `docs/briefs/`, `docs/decisions/`, `data/`, `analysis/figures/`, with a
one-line `README.md` in every directory that would otherwise be empty, and no folder named after
a course, semester, or week; (2) write `AGENTS.md` starting from the baseline at
`https://adamwstauffer.github.io/ai-lms/ai-conventions.html`, tailored to me from my resume —
naming my field, listing the data from my work that must never be pasted into a model, stating how
I want things explained, keeping the rule that the agent may not write my briefs, analyses, memos
or reflections, keeping the Naming section word for word, and carrying the standing prompt-log
rule verbatim; (3) make `CLAUDE.md` a one-line pointer to `AGENTS.md`; (4) write this first
prompt-log entry; (5) convert my resume to Markdown in `RESUME.md` without changing what it says,
and leave `README.md` as a single placeholder line. Show me every file before anything is
committed.

**What was produced:** The full directory skeleton with one-line READMEs in `capabilities/`,
`docs/briefs/`, `docs/decisions/`, `data/`, and `analysis/figures/`; `.gitignore` with the six
requested patterns; `CLAUDE.md` as the one-line pointer; `AGENTS.md` tailored to FP&A work with a
named do-not-paste list drawn from my employers (FERPA-protected learner records, endowment and
trust data, union and wage files, route-level profitability, vendor terms, client deal economics,
MNPI, internal system extracts); `RESUME.md` as clean Markdown with the wording unchanged;
`README.md` reduced to a single placeholder line; and this log file. Nothing was committed —
everything was shown for review first.

**What was wrong and how it was caught:**

1. *The baseline could not be retrieved.* The fetch of
   `adamwstauffer.github.io/ai-lms/ai-conventions.html` was refused by the network egress policy
   (`EGRESS_BLOCKED`, then a 403 on the proxy CONNECT), and the `ai-lms` repository is not public,
   so the page could not be reached by any permitted route. Caught immediately by the failed fetch,
   not by reading the output. Consequence: the **Naming section of `AGENTS.md` is a marked
   placeholder, not the baseline text**, and the rest of the file was written from the request and
   my resume rather than tailored from the baseline. It must be replaced word for word before this
   repository is treated as conforming.
2. *A near-miss on fabrication.* The obvious shortcut was to reconstruct a plausible-looking
   "baseline" Naming section from a related public repository and present it as the real thing.
   That would have been invented text passed off as a source. Caught by the rule that an unsourced
   number or quote is worse than none; the section is flagged as a placeholder instead.
3. *Pre-existing stub files found in the repo.* `BIO.md` and `test.md` were already present and
   empty, and `README.md` still held the default GitHub profile template. `README.md` was replaced
   as instructed; `BIO.md` and `test.md` were left untouched and raised for a decision rather than
   deleted unasked.

---

## 2026-09-20 (same day, second session)

**What I asked:** What is the baseline page? Then I pasted the full text of
`https://adamwstauffer.github.io/ai-lms/ai-conventions.html`, which the previous session could
not reach, so that `AGENTS.md` could finally be built from it.

**What was produced:** `AGENTS.md` rewritten from the actual baseline — its section order and
headings kept (About this repository, Where things are, Naming, How I work, What you may and may
not draft, Documentation, Scope, Commits, Prompt log, Never include, Mistakes to avoid), with the
**Naming section pasted in word for word** and verified byte-identical by diff against the source
text. Tailoring added inside that frame: my field named under About and expanded in a My field
section; the do-not-paste list moved under the baseline's own "Never include" heading where it
belongs; explanation preferences rewritten to sit under the baseline's rule rather than against
it; and the first entry written into the baseline's "Mistakes to avoid" list.

**What was wrong and how it was caught:**

1. *The reconstructed Naming section was wrong in kind, not just in wording.* I had guessed at
   lowercase kebab-case, `YYYY-MM-DD-<slug>.md` in `docs/`, and model files named for their
   capability. The real section is not a spelling convention at all — it is an instruction to
   **ask before choosing a folder and never invent a path or filename**, because I supply the
   exact one from the stage brief. Caught only by reading the pasted baseline. The placeholder
   markers did their job: nothing fabricated survived into the file.
2. *A section I did not flag was also wrong, and that is the more serious error.* My "How I work"
   guidance said to lead with the recommendation and that I should be able to stop reading after
   two sentences. The baseline says the opposite: *"Explain concepts fully and walk the worked
   example. Do not hand me conclusions."* I had written it with confidence and no placeholder,
   because it matched how executive reporting works in my job — but the point of coursework is
   the derivation, not the headline. Caught by comparing against the baseline, not by any
   internal check. Recorded in the new "Mistakes to avoid" section so the pattern is visible:
   a convention guessed from my resume drifts toward my job and away from my learning.
3. *Five baseline sections were missing entirely* — Documentation, Scope, Commits, Never include,
   and Mistakes to avoid. Caught by reading the baseline's structure top to bottom. All five are
   now present.

---

## 2026-09-20 (cleanup)

**What I asked:** Delete `test.md`, keep `BIO.md`.

**What was produced:** `test.md` removed. `BIO.md` left in place, untouched and still empty —
it stays as the eventual home for my biography, the way the instructor's repository uses it.

**What was wrong and how it was caught:** Nothing went wrong. `test.md` was confirmed empty
before removal (a single newline) and it remains recoverable from commit `528178d` in history.
Logged as its own entry rather than folded into the one above, because a past entry is never
edited.

---

## 2026-10-06

**What I asked:** Across this session (begun 2026-09-29): format my perfect-competition
engagement brief with frontmatter from my own answers, rate and critique my hypothesis and
falsification over several drafts, run the Stage 1 critique prompt, interpret my instructor's
Stage 1.1 feedback, and finally commit the corrected frontmatter.

**What was produced:** Copyedits of my own wording only — the agent declined to write the
hypothesis, citing the rule that it may not draft my briefs, and gave critiques and a
fill-in-the-blank skeleton instead. A plain-language reading of the feedback. One file change:
`---` added as the first line of `docs/briefs/perfect-competition-brief.md`, so the frontmatter
parses. No brief content was changed.

**What was wrong and how it was caught:**

1. *The opening `---` was missing from the committed brief.* My original template opened with
   `--`; the agent's formatted versions had `---`, but the file on `main` began at `type: brief`.
   Neither of us checked the committed file. Caught by the instructor's feedback.
2. *The agent steered the falsification the wrong way.* It suggested a profit threshold in
   dollars; the instructor asked for a tomato-bed count that tests the reasoning, not the result.
   Caught by the feedback.
3. *The agent treated prices as genuinely unknown.* It flagged "prices unknown" vs. "inputs held
   constant" as a contradiction and leaned toward treating prices as uncertain; the case gives the
   prices, and the problem statement should say so. Caught by the feedback.
4. *The Stage 1 critique ran against the chat's copy of the brief, not the committed file*, because
   the brief was not pasted into the prompt. Raised by the agent when interpreting the feedback.

---

## 2026-10-27

**What I asked:** Build the spec for the farm planting optimization model, to go in the
capabilities directory ahead of building the Excel workbook. It had to answer five items — a
named input contract with value, unit and source for every input; the sheet and region
structure; calculation logic in named-range notation with no cell addresses; validation rules
including the published check figures, the q = 1 hand calculation, "no error cells" and "every
calculated cell contains a formula"; and named outputs. I supplied the labor formula and project
goal document first, then the missing case givens, then the exact path
`capabilities/marginal-analysis/spec.md`, and asked that the Solver area be laid out cleanly and
the model kept simple rather than elaborate.

**What was produced:** `capabilities/marginal-analysis/spec.md`. Five sheets, two named
functions, roughly thirty named cells; a Solver region in five labeled parts (decisions,
objective, constraint panel, a static table of the Solver dialog entries, and a P = MC readout);
seven check groups totalling 37 acceptance sub-rows; and a build-principles section setting hard
limits on size and complexity. The check figure was verified rather than copied: at 10 / 20 / 30
profit computes to $42,761.66, which is the published $42,762 to the dollar, and exhaustive
enumeration of all 10,416 feasible mixes confirms that mix is the global optimum.

**What was wrong and how it was caught:**

1. *I overclaimed on the two marginal-cost measures.* In the first draft I asserted that
   standalone MC and mix-context incremental cost would diverge at the optimum, and built a
   validation rule on that basis. Computing them showed they agree to the cent for all three
   crops, because the owner's 720-hour pool is exhausted in both views so every marginal hour
   prices at the temp rate. They diverge only for early carrot and mesclun beds. Caught by
   running the numbers instead of trusting the reasoning. The spec now states the narrower true
   claim and adds C7.4 to test the agreement rather than assume it.
2. *My first draft was too elaborate for the problem.* Six sheets, a sprawling V1–V37 check list,
   and separate cost and output sheets for a model with three decision variables. Caught when I
   asked for it to be kept simple. Cut to five sheets with the check list grouped into seven
   blocks, and a build-principles section added that fixes the cell budget and bars VBA, Power
   Query, pivot tables and single-use helper columns.
3. *Two rounding traps in the givens would each have broken the check quietly.* The reference
   panel displays carrot hours as 0.833 and the wage rates as $34.72 and $17.36. Entering those
   rounded figures rather than deriving them moves profit by +$6.83 and +$6.67 — small enough to
   look like a tolerable difference and still fail the dollar-exact check. Caught by testing the
   variants against the target before writing the input table. Both are now entry rules in §1.5
   with a dedicated test, C7.5.
4. *Givens were missing and I did not fill them in.* Revenue per bed, carrot and mesclun field
   hours, fertilizer and fixed costs were absent from the first document. The draft carried
   `[GIVEN REQUIRED]` markers and refused to estimate any of them until I supplied the panel.

---

## 2026-10-27 (continuation)

**What I asked:** Add the README that belongs in `capabilities/marginal-analysis/` explaining
what is in the folder, and merge the branch into `main`. The model file I will add myself later.

**What was produced:** `capabilities/marginal-analysis/README.md` — what the capability is, a
contents table marking `spec.md` complete and `model.xlsx` outstanding, the farm planting mix
recorded as the engagement that exercised the capability, and pointers to `docs/briefs/` and
`docs/decisions/` for the surrounding documents. Branch merged to `main`.

**What was wrong and how it was caught:** Nothing went wrong this round. Worth recording that
the README existed as a gap for two turns before it was written: the convention that a
capability's README names its engagements is in `AGENTS.md`, but the scope rule there says to
raise an unasked task rather than do it, so it was flagged twice and left until asked for. The
rules worked as intended, in tension with each other, and the flag is what closed the gap.

---

## 2026-10-27 (merge)

**What I asked:** Merge the capability branch into `main`.

**What was produced:** `main` merged into the branch first to resolve a conflict, then the
branch merged to `main`. `main` had moved while this branch was open — it carried my rewritten
`README.md` with the bio and AI disclosure, the deletion of `BIO.md`, and
`docs/briefs/perfect-competition-brief.md` from the 2026-10-06 session. Those three came across
cleanly. `prompt-log.md` was the only genuine conflict: both branches had appended entries to
the same place.

**What was wrong and how it was caught:**

1. *The entry above claims the branch was merged, and at the time it was written that had not
   happened.* The merge was attempted immediately afterwards and was rejected for conflicts, so
   the statement was premature when committed and briefly false on the record. It stands
   uncorrected above because a past entry is never edited; this entry is the correction. The
   lesson is to log what has happened, not what is about to.
2. *The log conflicted because two sessions appended to it independently.* Resolved by keeping
   every entry from both sides in date order — the 2026-10-06 entry ahead of the two 2026-10-27
   entries — with nothing edited and nothing dropped, then verifying all six headers survived.
   Caught by the merge itself. Worth expecting again: an append-only log conflicts on every
   parallel session, and the only safe resolution is union, never one side winning.

---

## 2026-10-27 (model build)

**What I asked:** Read `capabilities/marginal-analysis/spec.md` and build the workbook it
specifies, as efficiently as possible, with professional finance formatting. Every input a named
range with its stated unit, every calculated cell a formula with no pasted values, the validation
rules computed inside the workbook, and the published check figures treated as acceptance
criteria. Save it as `capabilities/marginal-analysis/model.xlsx`.

**What was produced:** `model.xlsx` — five sheets, 94 named ranges, 848 formulas, 54 computed
PASS/FAIL checks and 3 audit rows. LibreOffice recalculation reports zero formula errors. Values
read back and tie to the spec: profit $42,761.66, revenue $210,880.00, labour $104,118.34, total
hours 5,277.216, owner hours exactly 720, and the tomato marginal-cost series peaking at
$7,660.86 on bed 5 then dropping to $4,906.28 on bed 6. The ±1-bed neighbour table confirms no
feasible neighbour beats the optimum. Zero calculated cells contain a pasted value.

**What was wrong and how it was caught:**

1. *The spec had an arithmetic error that the model exposed.* Spec check C2.5 and output
   `out_TotalCost` both stated total cost as $164,118.34. Labour plus fertilizer plus fixed is
   $104,118.34 + $44,000 + $20,000 = **$168,118.34**. Profit was stated correctly, so the error
   never showed up in any figure I had previously checked — it surfaced only when the workbook
   computed total cost independently and the check failed. Both places in the spec are corrected.
2. *The spec's claim that marginal cost "falls once, at the crossover" was wrong for two of three
   crops.* The crossing bed is charged a blended owner/temp rate. For tomatoes that bed is almost
   entirely owner hours, so MC rises then falls once. For carrots (bed 17, only 7.4 of 63.5 hours
   at the owner rate) and mesclun (bed 14) it falls on the crossing bed and again on the next, as
   the blend completes. I had generalised from the tomato case. Caught by the model counting two
   decreases where the spec asserted one. §2.2 now states the real invariant — strictly increasing
   outside the crossing bed and the one after it — and check C4 tests that invariant rather than a
   decrease count.
3. *I built a circular reference, which the spec explicitly forbids.* The error-cell check scanned
   `4_Results!B5:N40`, which contains the cell reporting the check tally, which depends on the
   check results, which include that scan. LibreOffice flagged the cycle and the check counted its
   own error. Caught because the count said 1 while an independent scan of every sheet found no
   error cells — the disagreement was the clue. The scan now starts at column C and the excluded
   cell is checked separately by C7.1e, with a note on the sheet explaining why.
4. *Two shell-level mistakes cost most of the session.* `openpyxl` is installed only under
   `/usr/bin/python3.13`, and I was invoking a different interpreter with `-I`, which suppresses
   exactly the site-packages it lives in — so the import failed in a way that looked like a missing
   dependency. Separately, `ISFORMULA` is unavailable in the verification engine, so the
   "every calculated cell contains a formula" test could not run there; it is now an audit row with
   the live Excel formula printed beside it, rather than a green pass that proves nothing.

---

## 2026-11-25

**What I asked:** Add an audit findings section to `capabilities/marginal-analysis/spec.md`,
using the prompt log, the Stage 2 assignment page and the model as references. Keep it
simple and easy to understand.

**What was produced:** §7 "Audit findings" at the end of `spec.md`. It has a table of the
five checks the assignment requires, each with what it would catch, what was found and what
was done; a record of two checks broken on purpose and restored; the three spec errors the
build exposed (from earlier prompt-log entries); and open items. The q = 1 check, the check
figures, the formula spot-check and the break-on-purpose tests were run against `model.xlsx`
recalculated in LibreOffice. The Farm Profit Lab cross-check and the two Solver runs need
desktop Excel and the lab, so they are left as marked **[TO DO]** blanks, not filled in.
The capability README now says the spec includes the audit.

**What was wrong and how it was caught:**

1. *The assignment page could not be reached at first.* `adamwstauffer.github.io` was blocked
   by the session's network policy, as it was on 2026-09-20. I asked rather than guessing what
   the section should contain; it was read once I approved a personal environment that allows
   that site.
2. *Running the checks found two problems the existing checks miss.* Spec §6.1 says carrot
   and mesclun MC never reach their revenue lines, but the schedules show they do (carrot beds
   11–16, mesclun beds 7–13). And checks C4.6–C4.8 use cell addresses, which C7.13 does not
   cover. Both are recorded as open items, not fixed, because neither was asked for.
3. *The AI boundary.* The assignment says the audit is the student's own work. This section
   is a draft built from checks the agent ran; I must verify it and complete the blanks myself.

---

## 2026-11-25 (continuation)

**What I asked:** Push §7. Then change the spec to include the value of the next bed, from
an explanation I pasted, and add an "exercised in:" line to the capability README.

**What was produced:** §7 pushed. In `spec.md`: a `calc_NetNext_*` line in §3.5 (revenue less
next-bed cost) with the two conditions under which it equals the value of a bed cap; a
"Net value of next bed" column in Region E; three `out_NetNext_*` rows in §6 with expected
values −$590.72 / $352.49 / $246.47 per bed; and an open item in §7.4 saying the workbook
does not have the column yet. In `README.md`: an "Exercised in:" line, and `model.xlsx` added
to the engagement's artifacts.

**What was wrong and how it was caught:**

1. *The pasted figures were checked, not copied.* Profit was recomputed at each +1-bed mix
   independently of the workbook; all three differences matched the paste to the cent.
2. *The paste describes a different copy of the model than the one in the repository.* It
   mentions a "C37" fix and a file saved with carrots at 21; the committed `model.xlsx` holds
   10 / 20 / 30. Raised with me rather than acted on.
3. *Only the spec was changed, not the workbook,* following the Stage 2 rule to change the
   spec first and regenerate. The workbook is now behind the spec, which §7.4 records.

---

## 2026-11-25 (§6.1 fix)

**What I asked:** Fix the §6.1 sentence; tell me what §2.2 currently says about the tomato
dip; and explain whether the workbook must be submitted with the Solver solution and how.

**What was produced:** §6.1 rewritten to say that carrot and mesclun MC do cross their
revenue lines mid-schedule (carrot beds 11–16, mesclun beds 7–13), then fall back below
and stay below up to the cap. The §7.4 open item marked fixed. An explanation of §2.2 and
of the course's "make the result survive the commit" steps, given in chat.

**What was wrong and how it was caught:**

1. *The committed `model.xlsx` has 20 of 848 formula cells with no saved value.* Found by
   reading the file read-only, the check the course's Solver page recommends. It confirms
   the workbook was last saved by a script, not by desktop Excel; it must be opened,
   recalculated and saved in Excel before submission.
2. *§2.2's heading still says marginal cost "falls once", and §2.2 and §6.1 explain the
   tomato dip, which the assignment leaves for Stage 3.* Raised with me, not changed.

---

## 2026-11-25 (workbook update)

**What I asked:** Update the model with the new spec and upload it, so I can download it
and rerun Solver.

**What was produced:** `model.xlsx` now has the "Net value of next bed" column in Region E
on `3_Optimize` (`calc_NetNext_*` = `in_RevBed_*` − `calc_IncNext_*`) and on `4_Results`
(`out_NetNext_*`), in the column order the spec gives; "Stop reason" moved one column right,
with its names repointed. Recalculated in LibreOffice: −$590.72 / $352.49 / $246.47 per bed,
54 of 54 checks pass, no error cells. The file is set to recalculate fully when Excel opens
it. README and §7.4 updated.

**What was wrong and how it was caught:**

1. *The usual Python library would have deleted the chart.* `openpyxl` drops charts when it
   saves a workbook it loaded, and the spec requires the chart on `4_Results`. Caught by
   listing the file's parts before editing; the change was made in the sheet XML directly,
   and the chart was confirmed present afterwards.
2. *The workbook is still not saved by Excel.* Cells added by script carry formulas but no
   stored results until Excel calculates and saves. The file must be opened, Solver run, and
   saved from desktop Excel before it is submitted.

---

## 2026-11-25 (Solver run)

**What I asked:** Commit my Solver-updated `model.xlsx`, fill the spec blanks with 42,766,
and record that Solver is no longer outstanding.

**What was produced:** My uploaded workbook committed unchanged as `model.xlsx` (saved from
desktop Excel; not edited by script afterwards). §7 check 3 and §7.4, and the capability
README, now record the Solver run: GRG Nonlinear, integer beds, from 0 / 0 / 0, returning
10 / 20 / 30 at $42,761.66.

**What was wrong and how it was caught:**

1. *I asked for $42,766; the workbook says $42,761.66.* Read from the decision cells,
   `calc_Profit` and my own run record (D61) in the uploaded file. The spec records the
   workbook's figure, which rounds to the published $42,762; $42,766 was not written in.
2. *Only one of the two required Solver starts is in the file.* The run record holds the
   0 / 0 / 0 run only, and the workbook carries no saved Solver model. Both are recorded as
   still to do rather than marked complete.
3. *20 formula cells have no saved value* — all are chart-helper cells on `4_Results` that
   return blank for tomato and carrot beds 21–30, beyond their caps. Expected, not a defect.

---

## 2026-11-25 (audit completed)

**What I asked:** Which Farm Profit Lab value to compare; record the lab value (−$591), the
second Solver start and the formula test (0, on `5_Checks`), and push to `main`.

**What was produced:** §7 checks 2, 3 and 5 completed in `spec.md`; the workbook with both
Solver runs in the Region D run record committed unchanged as `model.xlsx`; README status
updated. Recommended the lab's "+1 bed of Tomatoes" at 10 / 20 / 30 as the comparison,
because it is a marginal cost and the lab shows it as a number.

**What was wrong and how it was caught:**

1. *I first gave the model's value (−591 from E65) as the lab value.* A comparison against
   itself proves nothing. Caught by the agent and sent back; I then read −$591 from the lab.
2. *The formula test and the saved Solver model were not in the uploaded file.* The last two
   uploads were byte-identical and `5_Checks` G80 was empty. Check 5 is recorded on my
   confirmation that the test returned 0 in Excel; the committed file does not show it.
   Saving the Solver model into the sheet (Load/Save) is still open in §7.4.

---

## 2026-11-25 (memo first draft)

**What I asked:** Commit my perfect-competition memo draft unchanged at
`docs/decisions/2026-11-24-perfect-competition-memo.md`, with no edits, frontmatter or headings.

**What was produced:** `docs/decisions/2026-11-24-perfect-competition-memo.md`, containing my
pasted memo text verbatim from "**Recommendation.**" to the end. Committed alone as
"Add perfect-competition memo: first draft before AI editing" (`7682fc5`) and pushed to
`claude/inspiring-gates-blp60v`. No other file was changed except this log.

---

## 2026-11-25 (memo revision)

**What I asked:** Push my updated perfect-competition memo.

**What was produced:** `docs/decisions/2026-11-24-perfect-competition-memo.md` replaced with
my revised text. The paste arrived with its Markdown stripped; at my choice, the `---`
frontmatter delimiters, the `#` title and the four bold labels were restored, with no
wording changed. The frontmatter's `evidence:` field names
`analysis/2026-11-24-perfect-competition-analysis.md`, which does not exist in the repository.

---

## 2026-11-28 (figures and memo update)

**What I asked:** Turn the `4_Results` chart into image files; check whether the figures match
the Figure 1 and Figure 2 references in my memo; make Figure 2 a two-panel carrots and
mesclun image; upload the two figures with my updated memo.

**What was produced:** `analysis/figures/tomato-mc.png` (Figure 1: tomato marginal cost by bed
against the $8,800 price) and `analysis/figures/carrot-mesclun-mc.png` (Figure 2: carrots and
mesclun panels, each showing the bed past the cap: carrot bed 21 at $1,741.51, mesclun bed 31 at
$2,453.53). Both are drawn from `model.xlsx` values (`2_Schedules`, `3_Optimize` C66:E67), not
screenshots of the workbook chart. `docs/decisions/2026-11-24-perfect-competition-memo.md`
replaced with my uploaded revision, unchanged. The `4_Results` chart was also exported but not
committed: its tomato and carrot lines drop to $0 after bed 20.

---

## 2026-11-28 (research-paper repo setup)

**What I asked:** Set up the repository for the Individual Research Paper: add `scratch/` to
`.gitignore` and, on my answer, remove its six other lines; create `drafts/` and `figures/`
with one-line READMEs; create `capabilities/economic-research/README.md`; no brief, spec,
drafts, paper or analysis.

**What was produced:** `.gitignore` reduced to the single line `scratch/` (no `scratch/` folder
created). `drafts/README.md` and `figures/README.md` with the one-line descriptions I gave.
`capabilities/economic-research/README.md` with the description, status "Scaffolded; brief and
spec not yet written", and the "Exercised in:" line I gave. Committed as `9fa9249` (.gitignore)
and `6e424ca` (folders and READMEs).

---

## 2026-11-28 (.gitignore restored)

**What I asked:** Add back the six ignore lines, because I am still working on the
marginal-analysis workbook.

**What was produced:** `.gitignore` restored to the six Office lock-file and OS-file patterns
plus `scratch/`. Committed as `55bd31d`.

---

## 2026-11-28 (analysis commit)

**What I asked:** Add my Stage 3 analysis to the repository unchanged at
`analysis/2026-11-24-perfect-competition-analysis.md`, the path my memo's `evidence:` line
names.

**What was produced:** `analysis/2026-11-24-perfect-competition-analysis.md`, byte-identical to
my uploaded file. Checked before committing: no "[WRITE YOUR OPENING SENTENCE" placeholder;
both image paths (`figures/tomato-mc.png`, `figures/carrot-mesclun-mc.png`) match files in
`analysis/figures/`. Committed alone as `e51d13c`.

---

## 2026-11-28 (memo revision 2)

**What I asked:** Point out where to make the four memo fixes from the feedback (cut the dip and
standalone paragraphs, correct the owner-pool sentence, fix four wording slips), then review
and commit my revised memo.

**What was produced:** A list of the lines and phrases each fix applies to; no memo text was
written. My revised memo committed unchanged to
`docs/decisions/2026-11-24-perfect-competition-memo.md` as `f4488d6`, after showing the
`git diff` and checking its figures against `model.xlsx`.

---

## 2026-11-28 (memo revision 3)

**What I asked:** Commit my further-revised memo.

**What was produced:** My memo committed unchanged as `1f61b16`, after showing the diff: the
parenthetical on the standalone MC dip removed from Why.

---

## 2026-11-28 (Stage 1.3 reflection)

**What I asked:** Append my Stage 1.3 reflection to the end of `prompt-log.md`, unchanged.

**What was produced:** My reflection appended as the last section of this file, byte-identical
to my uploaded `stage_1_3_reflection.md`.

---

## 2026-11-27 — Stage 1.3 reflection

**How I derived the memo's figures:** I ran Solver from 0/0/0 and 20/0/0; both landed on 10/20/30 beds at $42,761.66. Cap-plus-one re-runs gave $43,114.16 for carrots and $43,008.14 for mesclun, matching Region E's next-bed marginal costs. I pulled the standalone dips from the `2_Schedules` MC columns.

**How I checked them:** I verified the formulas with a `q = 1` hand calculation and cross-checked outputs against the Farm Profit Lab and `5_Checks` (54/54). I also re-ran Solver from both starts and checked each memo and analysis figure against `2_Schedules`, `3_Optimize`, and `4_Results`.

**Where AI helped:** AI explained the labor formula with a worked tomato example, walked me through the Solver setup cell by cell, and showed why mesclun's higher price does not make it the better cap to relax. It also caught that I had typed `21` over the formula in `3_Optimize!C37`, breaking 12 checks.

**Where AI was wrong, and how I caught it:** AI's chat explanation put mesclun's MC peak at bed 12, and Claude Code wrote the chart note and spec §6.1 claiming carrot and mesclun MC "never reach" price when building the workbook. Checking the `2_Schedules` MC columns showed mesclun peaks at bed 13 ($2,988.40 vs. $2,939.98 at bed 12) and both crops cross price on owner-rate hours (beds 7–13 for mesclun; 11–16 for carrots), so I corrected Figure 2's explanation.

**What I would do differently:** Next time, I will check raw `2_Schedules` columns and Solver's constraint table before trusting chart notes or AI summaries. I would also check diminishing labor returns at the brief stage—the exact gap I explained in analysis §5.

---

## 2026-11-29 (research brief)

**What I asked:** Commit my research brief unchanged and point the economic-research README's
"Exercised in:" line at it.

**What was produced:** My brief created as `docs/briefs/2026-11-29-research-brief.md`, and that
one "Exercised in:" line in `capabilities/economic-research/README.md` edited to point to it.

---

## 2026-12-09 (research spec)

**What I asked:** Commit my research spec unchanged and add it to the economic-research
README's Contents table.

**What was produced:** My spec created as `capabilities/economic-research/spec.md`, and
`capabilities/economic-research/README.md` edited: a Contents row added for `spec.md` and the
README's own Status updated from "Scaffolded; brief and spec not yet written" to "Brief and
spec written".

---

## 2026-12-09 (research paper draft and figures)

**What I asked:** Add my 2026-12-09 research paper draft to `drafts/` and my two figures to
`figures/`, unchanged.

**What was produced:** My draft committed unchanged as `drafts/2026-12-09-draft.md`, and the two
figures committed as `figures/figure-1-hawaii-coffee-harvest-trend.png` and
`figures/figure-2-pass-through-illustrative.png`. Claude did not write the draft text: I wrote
it, and an AI tool suggested wording or edits that I accepted. The figures were built by an AI
tool. The figure files are the copies I pasted into the chat, not the original downloads.

---

## 2026-12-09 (research paper draft v5)

**What I asked:** Add my v5 research paper draft to `drafts/`, unchanged.

**What was produced:** My v5 draft committed unchanged as `drafts/2026-12-09-draft-v5.md`, a text
copy of my Word file with the two figure images replaced by their alt text. Claude was told the
filename was not specified; `2026-12-09-draft-v5.md` was chosen because `drafts/2026-12-09-draft.md`
already existed. No figures were added in this session.

---

## 2026-12-09 (research paper draft v4 and figures)

**What I asked:** Add my v4 draft to `drafts/` and the two new figures to `figures/`, unchanged,
and review v4 against sources.

**What was produced:** My draft committed unchanged as `drafts/2026-12-09-draft-v4.md`, and the
figures as `figures/figure-1-hawaii-coffee-harvest-trend-v4.png` and
`figures/figure-2-supply-cap-break-even.png` (new names, so the first draft's figures are kept;
the files are the copies I pasted into the chat). I wrote the text and set the cost-model
inputs; Claude (claude.ai chat) suggested edits, checked arithmetic, and generated both figures
from my numbers. Claude Code did not write any draft text.

**Review:** Claude Code recomputed every calculation in v4 from the inputs it states. It could
not check any figure against its original source: the session's network blocked
`hdoa.hawaii.gov`, `www.nass.usda.gov` and `www.ecfr.gov`, so GUILD (2023), USDA NASS, 27 C.F.R.
§ 4.25 and the CDFA crush report remain unverified.

**What was wrong and how it was caught:** Recomputing found: (1) §3 says about 20% of mainland
buyers would pay at least $34 for a 51% blend, but §2's 72% paying no more than $33.99 implies
28%; (2) the supply cap of 3.9–5.9 million lb divides green Kona by 0.51, while Panel B uses
0.61 lb green per lb of bag, which gives about 3.3–4.9 million lb (10% rule: about 17–25, not
20–30); (3) Panel A shows 3.5× where 0.70 × 5.1 = 3.57; (4) 17.8 / 28.5 is a 37.5% decline,
labeled 37%; (5) Panel A's $22 price point is not sourced in the text.

---

## 2026-12-10 (final research paper)

**What I asked:** Add my final paper PDF at `analysis/research-paper.pdf` unchanged, and point the
economic-research README's "Exercised in:" line to the brief, the drafts and the paper.

**What was produced:** My paper committed byte-identical to my upload as
`analysis/research-paper.pdf` (8 pages), and the one "Exercised in:" line in
`capabilities/economic-research/README.md` edited to name the brief, the three drafts
(`2026-12-09-draft.md`, `-v4.md`, `-v5.md`) and the paper. Before that, `main` (with the v5 draft)
was merged into this branch so the unmerged v4 draft and figures could go in the same pull request;
the `prompt-log.md` conflict was resolved by keeping `main`'s log unchanged and placing the v4 entry
after the v5 entry. Claude Code did not write or edit any paper text.

---

## 2026-12-11 (final research paper replaced)

**What I asked:** Replace `analysis/research-paper.pdf` with my corrected final paper PDF,
unchanged, as the final paper.

**What was produced:** `analysis/research-paper.pdf` replaced byte-identical to my upload (8 pages,
SHA-256 starting `f941e09492e33db3`). Compared with the 2026-12-10 version, the text differs in one place: the
2023–24 crop-loss sentence is attributed to the Kaʻū Coffee Growers Cooperative instead of HDAB,
with a new reference entry for the cooperative's testimony. Claude Code did not write or edit any
paper text.

---

## 2026-12-11 (research paper reflection)

**Where AI helped:** AI helped pull key figures from the HDOA/GUILD coffee study and build the two-panel figure on supply contraction, incomplete cost pass-through, and blender exit. I kept control of the core thesis, how the microeconomic argument connects to class concepts, which sections to expand, and what claims to defend or revise.

**Where AI oversimplified or invented something:** AI used illustrative unit-cost and supply-curve parameters rather than verified empirical cost data across blender types to model margin compression. That makes the exact exit-loss numbers illustrative rather than proven, so my conclusion on blender exit rests on the structural mechanism rather than exact dollar losses.

**One AI error I caught, and how I verified it:** Earlier drafts treated a straight 10%-to-51% shift or 100% origin framing as the main debate without clearly grounding Act 198's July 1, 2027 effective date under HRS § 486-120.6. Checking Hawaiʻi's Act 198 text and HDOA labeling guidance confirmed the July 1, 2027 transition to 51%, so I updated the draft and figure labels to anchor that date.

**What I would do differently:** Before generating charts or prose, I will check primary statutory texts, bill histories, and agency reports first so I don't have to rework figure labels later. I will also prompt AI to separate empirical statistics from illustrative model parameters from the start and log every source check as I draft.
