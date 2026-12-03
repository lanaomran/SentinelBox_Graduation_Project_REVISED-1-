# SentinelBox Revision QA Report

**Release:** `SentinelBox_Graduation_Project_REVISED.zip`  
**Baseline supplied:** `Graduation_Project_Thesis (1)(2).zip` (22 archive entries)  
**Feedback authority:** `GP031_SentinelBox_Student_Feedback_RELEASE(2).pdf` (12 pages)  
**Revision date:** 21 October 2026  
**Disposition:** Substantial document-level revision completed; formal readiness remains pending.

## 1. Original archive inventory

The supplied archive contains 22 entries: main LaTeX source; chapter sources for Introduction, Literature Review, Proposed System Design, and Time Plan; bibliography; English/Arabic title pages and abstract sources; abbreviation, cost, conclusion, acknowledgement, and appendix sources; and project images/publication-year assets. It does **not** contain the referenced standalone FR/NFR/SRS registers, elicitation matrices, nine-paper matrix CSV/XLSX, search logs, source PDFs, Git history, or slide deck. Claims requiring those absent artifacts are therefore kept open or unverified.

## 2. Files changed or added

### Modified
- `main.tex`: corrected package setup, added packages needed by tables/landscape pages, removed empty acknowledgement/cost/conclusion/appendix inputs from the compiled thesis.
- `Introduction.tex`: corrected literature cross-reference and qualified counterexample leads whose complete bibliography records are missing.
- `Literature.tex`: repaired a malformed query-provenance table; added search-provenance table, nine-study comparison table, corpus-focus visualization, and interpretation; marked unrecovered counterexample records unverified.
- `Proposed.tex`: repaired malformed tables; added actor/context table, functional and NFR table structure, requirements traceability, and conceptual event-to-recommendation boundary; distinguished draft requirements and planned tests from completed validation.
- `TimePlan.tex`: changed requirements consolidation/SRS alignment from DONE to OPEN and clarified that bibliography verification remains open.
- `References.bib`: removed the placeholder DOI field for Siswanto et al.; retained explicit metadata/result verification notes rather than inventing identifiers.
- `Abbreviations.tex`: replaced inherited template abbreviations with terms used in the thesis.
- `ArabicAbstract.tex`: added an Arabic abstract based on the English abstract; it describes the system as proposed and evaluation as planned.
- `TitlePageArabic.tex`: corrected the malformed academic-year string to `2026/2027`.

### Added
- `REVISION_QA_REPORT.md` (this report)
- `FEEDBACK_TRACEABILITY.md`
- `REQUIREMENTS_RECONCILIATION_LEDGER.md`
- `Figures/corpus_focus_distribution.png`
- `main.pdf` (compiled thesis)

### Removed from the build, not deleted from the source archive
The empty `Acknowledgement.tex`, `Cost.tex`, `Conclusion.tex`, and `Appendices.tex` remain in the project as recoverable source files but are no longer input into the compiled document as empty or misleading sections. No original archive was overwritten.

## 3. Requirements reconciliation summary

The thesis now explicitly treats the SRS as a **draft, not a frozen baseline**. FR-013 remains OPEN because the supplied thesis reports a conflict between supporting-artifact SHOULD wording and SRS/FR shall wording, and the separate controlling files are not present in the archive. The five SRS NFRs are described as the working draft set; the nine differently numbered detailed NFR entries are retained as supplementary proposals rather than silently merged or renumbered. The conflicting meaning of NFR-003 is documented in the ledger. The target device, workloads, numerical thresholds, and stakeholder approvals remain OPEN/TO BE FROZEN where evidence is missing.

## 4. Bibliography and citation verification

- Citation keys used in the `.tex` sources were compared with `References.bib`: **no undefined citation keys remain**.
- Structural labels/references were checked through compilation: **no unresolved `??` references were reported in the final build log**.
- The literal placeholder DOI `To be verified` was removed from the bibliography.
- The Zhang DOI note remains explicitly unconfirmed; it is not represented as verified.
- The Pandhare record retains a note that methods/results are not confirmed in the supplied matrix.
- Four counterexample leads (Ortiz-Garcés, Nguyen, ENTRUST/Sanjalawe, Kizhakel--Pande) are discussed as **UNVERIFIED leads**, not as verified cited evidence, because complete bibliography records/source files were not included.
- External publisher/database verification was not completed in this revision. Consequently, metadata, DOI validity, and numerical claims requiring source-PDF inspection remain OPEN/UNVERIFIED.

## 5. Build and document checks

- Build command: `latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex`
- Result: **PASS**; `main.pdf` generated (63 pages, approximately 565 KB).
- Bibliography backend: `biblatex` with `biber` through `latexmk`.
- Final log scan: no undefined citations or references detected.
- Template residue text checks in source: no matches for `??`, `Tobeverified`, `To be verified`, literal `[sbox...]` keys, “sample of the code”, “translate your English abstract”, or 2024–2025 cover text.
- Evidence tables and two conceptual figures are integrated and cross-referenced.
- Warnings/limitations: Arabic text rendering reports missing Latin-character glyphs for some English tokens in the Arabic font; some tables have overfull/underfull box warnings and should receive visual refinement. `biblatex` reports Arabic language fallback. These are not fatal compilation errors.
- Spot-rendered and inspected the search-provenance table, nine-study comparison table, corpus chart, and List of Figures/Tables pages. The core comparison table is readable but dense, and some columns wrap awkwardly; a full human page-by-page inspection was not completed. The PDF is therefore compiled but not claimed to have passed complete visual QA.

## 6. Major feedback categories addressed

F01 citation/label integrity and compilation; F02 removal of empty misleading sections from the build and abbreviation cleanup; F03 evidence tables/visuals; F04 contribution remains testable and provisional; F05 search provenance honesty; F06 nine-study comparison and counterexample qualification; F07 draft-baseline status and reconciliation ledger; F08 requirements traceability and boundary diagram; F09 progress status correction; F10 terminology/bibliography placeholder cleanup; F11 ownership and AI/viva evidence remain pending rather than fabricated.

## 7. Remaining open items

1. Recover and inspect the standalone FR/NFR/SRS registers and authoritative version/commit.
2. Obtain supervisor/team disposition for FR-013 SHOULD vs shall and approve a single normative baseline.
3. Reconcile the detailed NFR register with SRS NFR IDs/meanings; confirm target hardware, workload, and thresholds.
4. Recover the nine-paper corpus matrix, query logs, paper PDFs, and complete counterexample records; verify metadata and all numerical claims against original sources.
5. Recover GitHub history and individual contribution evidence; do not infer ownership from joint task descriptions.
6. Check the presentation against the revised thesis and conduct individual oral defense; both remain outside this archive-only revision.
7. Perform a human page-by-page PDF inspection and improve table readability/font issues before submission.
8. Confirm university rules for AI-use disclosure and Arabic abstract/front-matter ordering.

## 8. Acceptance checklist

| Check | Result |
|---|---|
| ZIP extracted and source inventory recorded | PASS |
| Thesis source updated | PASS |
| Nine-study comparison added with unknowns marked | PASS (source verification still open) |
| Search provenance added without invented timestamps/counts | PASS |
| Evidence visualization added | PASS |
| Draft requirements traceability added | PARTIAL |
| FR/NFR/SRS conflicts documented without falsely claiming closure | PASS |
| Citation keys/labels compile without unresolved references | PASS |
| Bibliographic metadata independently verified against publishers | OPEN |
| Thesis PDF compiled | PASS |
| Full visual page-by-page inspection | OPEN |
| GitHub/slide deck/viva/ownership evidence checked | OPEN |
| Final archive opens and contains updated sources/PDF/reports | PASS | `zipfile.testzip()` returned no corrupt member; 28 entries listed; revised PDF and required reports present |

This is a bounded revision of the supplied archive, not an official grade, guarantee of academic acceptance, or claim that all external evidence has been verified.
