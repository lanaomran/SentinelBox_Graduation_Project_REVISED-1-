# Feedback Traceability — GP-031 SentinelBox

**Feedback source:** `GP031_SentinelBox_Student_Feedback_RELEASE(2).pdf`, 12 pages.  
**Rule:** `PASS` means the change was made and the available acceptance condition was checked. Missing external evidence and human approvals remain `OPEN`, `PARTIAL`, or `UNVERIFIED`.

## Findings F01–F11

| ID | Relevant file / section | Implemented change | Verification evidence | Status |
|---|---|---|---|---|
| F01 | `main.tex`, `Introduction.tex`, `Literature.tex`, `Proposed.tex`, `References.bib` | Fixed broken Literature table; repaired table structures; corrected known chapter cross-reference; removed undefined citation keys; added real labels/captions | `latexmk` completed; final `.log` has no undefined citation/reference warnings; source grep found no `??` or literal `[sbox...]` keys | PARTIAL — four counterexample leads and some metadata remain unverified |
| F02 | `main.tex`, `Abbreviations.tex`, `ArabicAbstract.tex`, `TitlePageArabic.tex` | Removed empty misleading chapters from compiled build; replaced irrelevant abbreviations; added Arabic abstract; corrected malformed Arabic academic-year string | Source residue scan; compiled PDF is 64 pages | PARTIAL — full human page-by-page scan and official front-matter order confirmation remain open |
| F03 | `Literature.tex`, `Proposed.tex`, `Figures/corpus_focus_distribution.png` | Added search provenance, nine-study comparison, corpus-focus chart, actors table, requirements traceability, and conceptual safety-boundary figure | Tables/figures have captions and labels; cross-references compile | PARTIAL — source PDFs and external evidence matrix were not included; table readability needs visual review |
| F04 | `Introduction.tex` | Preserved provisional, testable contribution and advisory-only boundary; removed unsupported citations to unverified leads | Text source review; no empirical superiority claim added | PARTIAL — final comparator/decision criteria require team/supervisor confirmation |
| F05 | `Literature.tex` | Added provenance table; dates/database mappings not recoverable are marked NOT RECORDED/unverified; documented corpus allocations separated from search hit counts | Table text and source records reviewed; no invented timestamps/deduplication totals added | PARTIAL — original query logs are absent |
| F06 | `Literature.tex`, `References.bib` | Added nine-study comparison with unknown cells marked; explained that cross-dataset results are not directly comparable; counterexamples explicitly marked unverified | All nine core corpus entries represented; all cited keys exist | PARTIAL — closest counterexample records/source PDFs must be recovered |
| F07 | `Proposed.tex`, `TimePlan.tex`, `REQUIREMENTS_RECONCILIATION_LEDGER.md` | Marked baseline draft/open; documented FR-013 and NFR ID/meaning conflicts; kept supplementary detailed NFRs separate | Ledger contains dispositions, rationale, dependent updates, verification and approval dependencies | OPEN — external FR/NFR/SRS registers and approval are absent |
| F08 | `Proposed.tex` | Added actor/context table, candidate requirements table, FR/NFR tables, traceability table, and event-to-recommendation boundary diagram | Compiled cross-references; planned tests explicitly not claimed as executed | PARTIAL — source register and external requirements artifacts are absent; source IDs need reconciliation |
| F09 | `TimePlan.tex`, `Proposed.tex`, `REVISION_QA_REPORT.md` | Changed requirements consolidation/SRS alignment to OPEN; retained planned language for evaluation | Status/source inspection and successful compilation | PARTIAL — other project artifacts outside archive could contain conflicting status |
| F10 | `References.bib`, `Introduction.tex`, `Literature.tex`, `Abbreviations.tex` | Removed placeholder DOI; no longer cites missing counterexample keys; standardizes SME terminology and relevant abbreviations | BibTeX key set compared with citation keys; no undefined keys | PARTIAL — publisher-level metadata verification not performed |
| F11 | `TimePlan.tex`, `REVISION_QA_REPORT.md` | Did not invent individual ownership, GitHub commits, AI-policy compliance, or oral-defense results; lists them as open | QA report records absent Git history, slide deck, and viva evidence | OPEN — GitHub evidence, current university AI policy, and individual viva required |

## Micro-level checks I1–W3 (28)

| ID | Required concern | Revision location / evidence | Status |
|---|---|---|---|
| I1 | Problem definition and motivation | `Introduction.tex`; scope preserved | PASS |
| I2 | Objectives, scope, exclusions | `Introduction.tex`, `Proposed.tex`; advisory-only boundary preserved | PASS |
| I3 | Testable contribution | `Introduction.tex`; provisional testable relationship retained | PARTIAL |
| I4 | Method, status, navigation | `main.tex`, chapter labels, `TimePlan.tex`; compilation passes | PARTIAL — human page scan open |
| L1 | Search strategy/reproducibility | `Literature.tex`, Table `tab:search-provenance` | PARTIAL |
| L2 | Corpus screening/qualification | `Literature.tex`; missing screening records explicitly qualified | PARTIAL |
| L3 | Thematic synthesis | `Literature.tex`; synthesis retained and linked to gap | PASS |
| L4 | Closest prior art/comparison | `Literature.tex`, Table `tab:nine-study-comparison` | PARTIAL |
| L5 | Evidence visualization | `Figures/corpus_focus_distribution.png`, Fig. `fig:corpus-focus` | PASS for chart generation; full visual review open |
| G1 | Gap/threatening evidence | `Literature.tex`; counterexamples retained as leads, not proof of absence | PARTIAL |
| G2 | Research question/contribution/comparator | `Introduction.tex`, `Literature.tex` | PARTIAL |
| G3 | Falsification/uncertainty | `Introduction.tex`, `Literature.tex`; provisional MEDIUM-confidence gap preserved | PASS |
| R1 | Elicitation source provenance | `Proposed.tex`; source IDs qualified, missing register disclosed | PARTIAL |
| R2 | Consolidation/validation | Ledger RC-01–RC-04; open conflicts explicit | OPEN |
| R3 | Functional requirements | `Proposed.tex`, Table `tab:functional-requirements` | PARTIAL — approval/source-register cross-check open |
| R4 | Non-functional requirements | `Proposed.tex`, Tables `tab:srs-nfr`, `tab:detailed-nfr-proposals` | PARTIAL — separate baseline remains open |
| R5 | Traceability/analysis visual | `Proposed.tex`, Tables `tab:verification-traceability` and `tab:requirements-traceability` | PARTIAL |
| D1 | System context/boundary | `Proposed.tex`, Table `tab:system-boundary`, Fig. `fig:sentinelbox-boundary` | PASS as conceptual model |
| D2 | Pipeline / provisional HLD | `Proposed.tex`; conceptual workflow distinguished from implemented architecture | PARTIAL |
| D3 | Verification and failure cases | `Proposed.tex`; tests explicitly planned | PARTIAL — no test execution evidence in archive |
| P1 | Schedule/truthful progress | `TimePlan.tex`; requirements alignment OPEN | PARTIAL |
| P2 | Individual ownership | `REVISION_QA_REPORT.md`; no invented attribution | OPEN |
| P3 | Execution/evidence packaging | ZIP includes source, compiled PDF, QA and traceability reports; GitHub paths/commits absent | PARTIAL |
| E1 | Source/claim integrity | Citation audit and bibliography-key comparison | PARTIAL — external verification remains |
| E2 | AI accountability/disclosure | QA report identifies policy/ownership check as pending | OPEN |
| W1 | Template and organization | Empty chapter inputs removed from build; abbreviations/title cleanup | PARTIAL — page-by-page visual inspection open |
| W2 | Figures/tables/captions | New labelled/captioned figures and tables | PARTIAL — visual legibility review open |
| W3 | Clarity / IEEE bibliography | `References.bib`, terminology cleanup, citation audit | PARTIAL — metadata needs publisher checks |

## Macro-level checks M1–M6

| ID | Whole-project question | Evidence / disposition | Status |
|---|---|---|---|
| M1 | Problem → gap → FR/NFR → design continuity | Literature gap and draft requirements traceability connected; normative baseline conflicts documented | PARTIAL |
| M2 | Defensible novelty and claims | Provisional gap, core corpus comparison, counterexamples qualified | PARTIAL |
| M3 | Engineering maturity matches checkpoint | Implementation and tests remain planned; no false production claim added | PASS for status honesty |
| M4 | Thesis and slides communicate same evidence/status | Slide deck not in archive | OPEN |
| M5 | Progress, risks, ownership credible | TimePlan status corrected; individual evidence unavailable | PARTIAL |
| M6 | Both students can independently defend core decisions | Oral assessment not included and not performed | OPEN |

## Bounded revision contracts A–C

| Contract | Required deliverable | Evidence | Status |
|---|---|---|---|
| A — Evidence and LaTeX integrity | Updated sources, compiled PDF, citation/compilation QA | PDF compiled; citation keys/labels resolved; placeholder DOI removed; QA report included | PARTIAL — external source verification and visual inspection open |
| B — One truthful requirements story | Reconciliation matrix, draft FR/NFR/SRS baseline, source-to-test visual | Ledger, updated Proposed chapter, traceability tables; conflicts remain explicitly open | PARTIAL / OPEN pending external registers and approval |
| C — Chapters 2 and 3 evidence visuals | Nine-study table, corpus graph, engineering/traceability visual | Tables and figures integrated and referenced | PARTIAL — original evidence source PDFs/matrix unavailable; visual inspection open |

## Release checklist

| Check | Result | Evidence / remaining limitation |
|---|---|---|
| Archive inventory and baseline preserved | PASS | Original ZIP retained separately; 22 entries inventoried |
| No literal `??`, `Tobeverified`, placeholder citation keys | PASS | Source scan |
| Citation keys map to bibliography entries | PASS | Set comparison; no undefined keys |
| No unresolved reference/citation warnings | PASS | Final LaTeX log |
| Bibliography metadata verified against publisher records | OPEN | External source verification not completed |
| Search claims match original logs | PARTIAL | Logs not included; missing dates/counts explicitly not recorded |
| Requirements IDs/normative meaning consistent across external registers | OPEN | Registers not included; ledger documents conflicts |
| Figure/table captions, labels, in-text references | PASS at source/build level | Final PDF compiles; visual legibility check open |
| Implementation status matches evidence | PARTIAL | Thesis statuses revised; no software implementation repository supplied |
| Advisory-only boundary preserved | PASS | Conceptual diagram and prose state no unapproved autonomous/live changes |
| Human page-by-page PDF inspection | OPEN | Not completed |
| Final PDF generated | PASS | `main.pdf`, 64 pages |
| ZIP opens and includes revised project/reports | To be confirmed at packaging | Final archive integrity check will be recorded in QA report |

## Explicit exclusions / not applicable

- No official grade, jury score, or pass decision is inferred from this formative feedback.
- No oral-defense assessment is reported.
- No GitHub commit or individual contribution is invented.
- No PRISMA/systematic-search compliance is claimed.
- No production security, live Fortinet integration, or autonomous enforcement is claimed.
