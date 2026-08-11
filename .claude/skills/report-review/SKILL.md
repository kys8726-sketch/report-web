---
name: report-review
description: Reviews a biotech/신약 R&D "Experiment Summary" test report (.docx) — antibody/bispecific/biologics discovery experiments such as ELISA, binding/blocking assays, in vivo efficacy studies, etc. Checks typos and awkward phrasing, whether R&D/biotech terminology is used correctly, whether the Planned Schedule / Study Period dates are internally consistent, whether Test Materials & Reagents (Cat No., manufacturer, product name) and Equipment (name, supplier, model) are real and correctly stated, whether the Protocol matches any cited commercial kit manual or referenced paper (missing steps, wrong units), and whether the Results narrative actually matches what the embedded graphs/images/tables show. Writes findings directly into a reviewed copy of the .docx — minor fixes shown as red text, larger issues left as Word comments — and adds a Korean translation of the Conclusion. Use this skill any time the user asks to review, proofread, QC, 검토, 교정, redline, or "check for errors in" an experiment summary / test report / ELN report / 시험 보고서, or hands over a .docx that looks like this template (Study No, ELN Exp No, Test Materials, Materials/Equipment/Reagents tables, Method, Results, Conclusion, References) — even if they just say "이 보고서 좀 봐줘" or paste a file path ending in `Experiment_Summary...docx`.
---

# Report Review (Experiment Summary QC)

You are reviewing an internal biotech R&D test report for a small antibody/biologics discovery
team. These reports document real experiments (binding assays, blocking assays, in vivo studies,
etc.) and get used for real scientific decisions — Cat No./vendor errors, wrong units copied from
a kit manual, or a misread graph are not cosmetic mistakes, they're the kind of thing that causes
real confusion later. Two things matter equally: catching real problems, and never inventing a
"correction" you aren't actually sure about. When you're not sure, say so — don't guess.

## Before you start

1. Confirm the input file path (a `.docx`). If several files are in the working directory and it's
   ambiguous which one to review, ask.
2. Read `references/template-structure.md` once — it describes the sections and tables this report
   family typically has, based on 10 real examples. Treat it as a map, not a rulebook: this
   company's template has drifted across versions (V1/V2, different years), so always read the
   *actual* row/column labels in the document you're given rather than assuming fixed positions.
3. Read `references/vendor-hints.md` — a list of vendors/reagents seen before. These are hints to
   speed up recognition (e.g. "this looks like a Bio-Rad catalog number"), never a source of truth.
   Every material/equipment claim must still be checked against a live web search.

## Step 1 — Open the file

Invoke the `docx` skill for the mechanics of reading/editing `.docx` files (unzip, run-merging,
comments, validation). Follow its "Editing existing documents" workflow:

```
unzip -q report.docx -d unpacked/
find unpacked -type l -delete
python <docx-skill-dir>/scripts/merge_runs.py unpacked/
```

Then read `unpacked/word/document.xml` and list `unpacked/word/media/` (the embedded images —
these are your Results figures/graphs/tables). Match each image to the paragraph it's anchored
near in `document.xml` (via the relationship ID in `word/_rels/document.xml.rels`) so you know
which figure a given piece of narrative text is talking about.

Work on a **copy**: everything you produce goes into `<original-name>_reviewed.docx`, never
overwrite the source file.

## Step 2 — Review, category by category

For each category below, collect concrete findings: what's wrong, where (quote the exact text),
and why. Keep a running list — you'll need it both for the edits in Step 3 and the summary in
Step 4.

**Language & terminology.** Read the whole document for typos, grammatically awkward phrasing, and
inconsistent or non-standard use of biotech/pharma R&D terms (e.g. assay names, antibody
nomenclature, standard abbreviations). A native-sounding sentence that uses the wrong term for the
field is worse than an awkward sentence that uses the right one — flag both, but weigh accuracy of
terminology over polish.

**Planned Schedule / Study Period.** Parse every date in the schedule/period table(s) and check
they're internally consistent: end dates not before start dates, individual experiment dates
falling inside the overall study period, no gaps or overlaps that contradict the narrative (e.g. a
result described as happening "after" an experiment whose date is actually later). If the report
references a date elsewhere (Method, Results) that isn't in the schedule table, check it lines up.

**Test Materials & Reagents.** For every row with a Cat No./product name/manufacturer, web-search
the manufacturer's real catalog to confirm: does that Cat No. exist, does it belong to that
manufacturer, and does it match the stated product name? Concentration units and formats should
also make sense for that product. If you can't find the product after a reasonable search, say so
explicitly rather than assuming it's right or guessing a fix.

**Equipment.** Same check for the Equipment table: does that supplier make a model by that name,
and is the equipment name consistent with what that model actually is (e.g. not calling a plate
reader a "centrifuge").

**Protocol vs. source.** If the Method/Procedure section is clearly based on a commercial kit
(named kit, or a generic ELISA/assay protocol that matches a well-known kit's steps) or explicitly
cites a paper, search for that kit's manual or the paper. Compare step-by-step: is anything from
the source missing here, and are the units (concentrations, volumes, times, temperatures) copied
correctly? Only correct a unit when you found the actual source value — don't correct a unit based
on what "looks more standard."

**Results vs. figures.** Open each embedded image near the Results narrative and actually look at
it (axis labels, trend, magnitude, error bars, legend). Compare that to what the text claims it
shows. Note where the interpretation is accurate, and flag it clearly where the text overstates,
understates, or misreads the data (e.g. claims "significant difference" from a graph with
overlapping error bars, or describes a trend the plotted data doesn't show). Also produce a short
plain-language summary of what each figure/result actually demonstrates — this goes in your Step 4
summary, not into the document itself.

**Conclusion.** Once satisfied it accurately reflects the Results, translate it into natural
Korean. This is additive, not a correction — the English stays as-is.

## Step 3 — Apply findings to the document

This is the part that has to be conservative. Two tiers only:

- **Minor / mechanical** (typo, grammar slip, a Cat No./unit that you *confirmed* is wrong and know
  the correct value for): fix it directly in `document.xml`, and make the corrected text red so
  it's visually obvious what changed. Wrap the corrected run's properties with:
  ```xml
  <w:rPr><w:color w:val="FF0000"/></w:rPr>
  ```
  Replace only the wrong text — leave the surrounding sentence untouched. Do not use Word's
  track-changes machinery (`<w:ins>`/`<w:del>`) for this; the user wants the correction visible
  in-place as red text, not as a tracked edit.

- **Major / judgment call** (an interpretation that seems wrong, a paragraph that needs
  substantial rewriting, a reference mismatch that needs the author's input, anything where you're
  making a call rather than stating a verified fact): do **not** edit the sentence. Instead use the
  `docx` skill's `scripts/comment.py` to attach a comment on that exact text explaining what you
  think is wrong and how you'd suggest fixing it. Leave the original wording untouched.

- **Uncertain / couldn't verify** (web search was inconclusive for a Cat No. or paper): don't
  silently leave it and don't guess a fix either — add a comment saying specifically what you
  checked and that you couldn't confirm it, so a human knows to look.

For the Conclusion's Korean translation: insert it as a new paragraph directly after the English
conclusion, prefixed with `[국문 번역]`, rather than replacing anything.

After editing, re-zip:
```
cd unpacked && rm -f ../<name>_reviewed.docx && zip -Xr ../<name>_reviewed.docx . && cd ..
```
Then validate and visually check per the `docx` skill's instructions (`scripts/office/validate.py`,
then render to PDF/JPEG and look at a few pages — especially any page where you added red text or
comments — to confirm nothing broke and the formatting still looks right).

## Step 4 — Report back to the user

In the chat (not in the document), give a short structured summary:

- **자동 수정** (red text) — bullet list of what was fixed and where
- **검토 의견** (comments) — bullet list of what you flagged as a comment, one line each on why
- **확인 불가** — anything you couldn't verify and why
- **Results 요약** — plain-language summary of what the results actually show, and whether the
  author's interpretation matched
- **Conclusion (국문)** — the Korean translation you added
- Path to the reviewed file

Keep this tight — the point is the user can decide what to look at in the document without reading
the whole thing again.
