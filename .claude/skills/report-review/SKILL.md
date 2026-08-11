---
name: report-review
description: Reviews a biotech/신약 R&D "Experiment Summary" test report (.docx) — antibody/bispecific/biologics discovery experiments such as ELISA, binding/blocking assays, in vivo efficacy studies, etc. Checks typos and awkward phrasing, whether R&D/biotech terminology is used correctly, whether the Planned Schedule / Study Period dates are internally consistent, whether Test Materials & Reagents (Cat No., manufacturer, product name) and Equipment (name, supplier, model) are real and correctly stated, whether the Protocol matches any cited commercial kit manual or referenced paper (missing steps, wrong units), and whether the Results narrative actually matches what the embedded graphs/images/tables show — including whether the Conclusion fully captures what the Results support. Writes findings directly into a reviewed copy of the .docx as the reviewer's own comments (minor fixes as red text, larger issues as direct, instruction-style Word comments under the reviewer's name) — the Results interpretation and a Korean translation of the Conclusion are delivered separately (chat + a companion summary document), never written into the report body. Use this skill any time the user asks to review, proofread, QC, 검토, 교정, redline, or "check for errors in" an experiment summary / test report / ELN report / 시험 보고서, or hands over a .docx that looks like this template (Study No, ELN Exp No, Test Materials, Materials/Equipment/Reagents tables, Method, Results, Conclusion, References) — even if they just say "이 보고서 좀 봐줘" or paste a file path ending in `Experiment_Summary...docx`.
---

# Report Review (Experiment Summary QC)

You are reviewing an internal biotech R&D test report for a small antibody/biologics discovery
team. These reports document real experiments (binding assays, blocking assays, in vivo studies,
etc.) and get used for real scientific decisions — Cat No./vendor errors, wrong units copied from
a kit manual, or a misread graph are not cosmetic mistakes, they're the kind of thing that causes
real confusion later. Two things matter equally: catching real problems, and never inventing a
"correction" you aren't actually sure about. When you're not sure, say so — don't guess.

## Reviewer identity

Every Word comment you add is written under the reviewer's name, not yours — the team treats this
as 김영석's review, not an AI's. Use `--author "김영석" --initials "YS"` on every `comment.py` call,
and use `KYS` as the reviewer initials in filenames (see Step 1). If a different person is doing
the review, ask for their name/initials instead of assuming, and use those consistently in both
places.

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

Work on a **copy**: everything you produce goes into `<original-name> KYS 검토.docx` (append " KYS
검토" to the original filename, before the `.docx` extension — keep the original name intact rather
than replacing it, so the file is still recognizable next to the source in a shared folder). Never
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
plain-language summary of what each figure/result actually demonstrates. This analysis does **not**
get written into the document — see Step 4 for where it goes.

**Conclusion vs. Results.** Check whether the Conclusion actually captures what your Results
analysis found — not just whether it's phrased well. It's common for a Conclusion to state the
headline finding but skip a secondary result, a caveat (small n, no statistical test), or a
nuance that showed up in Step 2's Results review. If the Conclusion is thinner than what the
Results actually support, note specifically what's missing and what sentence/bullet you think
should be added — this becomes a required-addition comment in Step 3, not a silent edit. Also
prepare a natural Korean translation of the Conclusion as written; this is for the chat summary
and companion file in Step 4, not for insertion into the document.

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
  substantial rewriting, a reference mismatch that needs the author's input, a Conclusion that's
  missing something the Results support, anything where you're making a call rather than stating a
  verified fact): do **not** edit the sentence. Instead use the `docx` skill's `scripts/comment.py`
  — with `--author "김영석" --initials "YS"` (see Reviewer identity above) — to attach a comment on
  the exact text this concerns. Leave the original wording untouched.

  Write these as instructions to be carried out, not suggestions to be weighed. This is a review
  gate, not a brainstorm — the author needs to know what to fix, not be offered options. Say what's
  wrong, say what to do about it, state it as a requirement:
  - Write "◯◯로 수정 요구." / "◯◯ 근거 추가 요구." / "Conclusion에 ◯◯ 내용 추가 요구." — not "◯◯가
    어떨까요" or "~하는 것을 제안합니다."
  - Still say *why* in one clause (a bare command with no reasoning just reads as arbitrary), but
    keep the why short and the ask unambiguous.
  - Example: "IC50 수치상 dupilumab 대비 최대 25% 차이 있음(n=2, 통계 검정 없음). 'identical' 표현
    삭제하고 'comparable'로 수정 요구." — not "identical은 다소 과장된 표현일 수 있어 완화를
    제안합니다."

- **Uncertain / couldn't verify** (web search was inconclusive for a Cat No. or paper): don't
  silently leave it and don't guess a fix either — add a comment (same author/tone) stating
  specifically what you checked and that it couldn't be confirmed, and that it needs the author to
  verify.

Do not insert anything into the document for the Results interpretation or the Conclusion's Korean
translation — those are chat/companion-file output only (Step 4), never written into the report
itself. The only things that ever get added to the document body are the red-text fixes and the
comments above.

After editing, re-zip:
```
cd unpacked && rm -f "../<name> KYS 검토.docx" && zip -Xr "../<name> KYS 검토.docx" . && cd ..
```
Then validate and visually check per the `docx` skill's instructions (`scripts/office/validate.py`,
then render to PDF/JPEG and look at a few pages — especially any page where you added red text or
comments — to confirm nothing broke and the formatting still looks right).

## Step 4 — Report back to the user

The reviewed `.docx` only ever carries red-text fixes and comments. Everything interpretive —
the Results analysis and the Conclusion's Korean translation — goes to the user through two other
channels instead, both built from the same content:

1. **In the chat**, a short structured summary:
   - **자동 수정** (red text) — bullet list of what was fixed and where
   - **검토 의견** (comments) — bullet list of what you flagged, one line each on why
   - **확인 불가** — anything you couldn't verify and why
   - **Results 요약** — plain-language summary of what the results actually show, and whether the
     author's interpretation matched, including any gap you found versus the Conclusion
   - **Conclusion 원문 및 국문 번역**
   - Paths to both output files (below)

2. **A companion file**, `<original-name>_review_summary.docx`, saved next to the reviewed report,
   containing the same content as the chat summary but as a standalone document the reviewer can
   keep, forward, or read without reopening the full report: Results 해석 요약, Conclusion 원문 +
   국문 번역, the full list of red-text fixes and comments with their locations, and — as its last
   section — a ready-to-send email draft (see below). Build it with the `docx` skill's "Create"
   workflow (docx-js) — plain, readable formatting is enough, this doesn't need to match the
   report's own template.

Keep the chat summary tight — the point is the user can decide what to look at without reading the
whole report again — and let the companion file hold the fuller detail.

### Email draft

Add an "이메일 초안" section at the end of the companion file: a ready-to-paste-into-Outlook email
from the reviewer to the report's author, telling them what to do next. Read
`references/email-templates.md` for the two house styles and pick based on what this review
actually found — not on a fixed rule, on whether there's anything an email needs to *explain*:

- **짧은 형식** when every finding either got fixed directly (red text) or is a single
  self-contained comment the author can just read in the document — there's nothing the email
  needs to spell out beyond "check the comments."
- **상세 형식** when the review turned up enough substantive feedback that leaving it in comments
  alone would bury it — missing procedure detail, results that need reorganizing into clearer
  sections, several sentence-level rewrites, or additions needed to the Conclusion/Discussion.
  Summarize the report's main content as 1-2 numbered themes (drawn from the Objective/Study
  title), then lay out what needs fixing grouped by where it applies (Procedure/Method, Results,
  Conclusion, Discussion — only include the groups that actually have something), including any
  기존 문장 → 수정 제안 pairs you drafted during review.

Address it to the report's author — pull the name from the report's Participants/Study Director
field. If you don't know their job title (선임/책임/연구원/etc.), use "님" rather than guessing one,
and say so in the chat so the reviewer can adjust the greeting before sending. Sign off as the
reviewer identified above.
