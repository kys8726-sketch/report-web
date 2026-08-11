# Experiment Summary — typical structure

Derived from 10 real reports. Column layout has drifted across versions (some are pandoc-grid
tables, at least one newer one renders as nested HTML tables with `colspan`) — always confirm the
actual labels in the document you're given.

## Header block
Single info table, one field per row (or per row-pair). Commonly seen fields, in this rough order:
- Study No. (e.g. `Y2157-T09`, `Y2162-T013`)
- ELN Exp. No. (numeric, e.g. `202571`)
- Project Title/Code (e.g. `YHC2157/IL-4RαxTSLP bsAb development`)
- Study title
- Objective
- Study Director (team / person name)
- **Study Period / Planned Schedule** — sub-table: one row per experiment/item, each with a date
  range (e.g. `2025.01.14–2025.01.15`). This is what "Planned Schedule" refers to — validate it.

## Test Materials table
Columns seen (not always all present): Identity (Test material / Control) · Name · Cat No./Lot
no. · Conc. (mg/mL) · Provider. Rows typically alternate Test material / Control(s), plus a
"Remark" row.

## Materials section (usually three sub-tables)
- **System**: what kind of assay (e.g. "ELISA assay")
- **Materials** (sometimes split further into "ELISA kit" / general materials): Item · Supplier ·
  Cat No.
- **Reagents**: Item · Supplier · Cat No. — buffers, blocking/detection reagents, substrates, etc.
- **Equipment**: Item · Supplier · Model

## Method
Usually two labeled subsections: `[Buffer preparation]` (numbered list of buffer recipes) and
`[Method: <assay name>]` (numbered step-by-step protocol). This is what to compare against a kit
manual or cited paper.

## Results
Narrative text plus embedded images (png/jpeg/emf in `word/media/`) — graphs, plate layouts,
tables of raw data. Narrative is often numbered (`1. ... 2. ... 3. As a result of ... `).

## Conclusion
Bullet-style summary, in English, of what the study demonstrated.

## References
Numbered list — can include patents (`[US 12,012,456 B2]`), journal articles (author, title,
journal, year), and database/tool citations (e.g. Cortellis links). Useful for the protocol
cross-check step when a paper is cited.
