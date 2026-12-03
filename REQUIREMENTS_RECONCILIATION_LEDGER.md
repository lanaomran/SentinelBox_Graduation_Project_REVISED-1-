# Requirements Reconciliation Ledger — SentinelBox

**Status:** Draft reconciliation; not an approved/frozen baseline.  
**Evidence boundary:** The supplied archive contains thesis chapter sources but no standalone FR register, detailed NFR register, SRS file, elicitation workbook, or Git history. The thesis text describes conflicts; the ledger below records defensible interim dispositions without claiming unavailable approvals.

## Version authority

- Archive supplied: `Graduation_Project_Thesis (1)(2).zip`.
- Repository commit/version: **NOT RECORDED** in supplied archive.
- Working designation: **DRAFT — revision identifier not recorded**.
- Current thesis: `Proposed.tex`, subsection “Functional Requirements” and “Non-Functional Requirements” plus the new traceability tables.
- Baseline freeze: **OPEN** pending confirmation against authoritative external registers and supervisor/team approval.

## Conflict ledger

| Conflict ID | Affected ID / artifact | Existing statements described by the supplied thesis | Evidence basis | Disposition | Proposed resulting wording / identity | Dependent updates | Verification / approval dependency | Status |
|---|---|---|---|---|---|---|---|---|
| RC-01 | FR-013; supporting consolidation artifact vs FR register/SRS | Supporting artifact describes reporting as SHOULD; FR/SRS use normative shall | Feedback F07 and existing Proposed.tex discussion | REVISE (proposed; do not freeze without approval) | Draft candidate: “The system shall generate incident and system reports from stored security and operational information.” Normative strength remains disputed; do not treat as approved until the source register and supervisor/team confirm it. | FR register, SRS, detailed register, thesis tables, traceability, verification plan, progress table | Confirm original wording/source and approve shall vs should; then verify report generation against controlled stored incidents | OPEN |
| RC-02 | SRS NFR-003 vs detailed NFR-03 | SRS NFR-003 is edge-deployment feasibility; detailed register NFR-03 is health visibility/safe failure | Feedback F07 and Proposed.tex supplementary NFR discussion | RECLASSIFY (interim) | Preserve SRS NFR-003 meaning in the draft SRS set: evaluate selected model/services against selected hardware resource constraints. Keep detailed NFR-03 as a supplementary candidate concerning health/failure handling; it must not share the authoritative NFR-003 ID. | SRS, detailed NFR register, traceability, test mapping, chapter text | Compare against actual source files and obtain approval before assigning a final ID to detailed NFR-03 | OPEN |
| RC-03 | Detailed NFR-01..09 vs SRS NFR-001..005 | Different numbering, meanings, and additional thresholds; some detailed targets are numerical and provisional | Supplied thesis states nine supplementary entries and five SRS entries | KEEP (as supplementary draft only) | Keep NFR-001..005 as the thesis's working SRS draft; label NFR-01..09 as supplementary proposals, not a second authoritative baseline. Numeric targets remain provisional/approval-dependent. | Detailed NFR register, SRS, requirements traceability, tests | Recover full registers; establish one final unique ID and disposition for every candidate; approve measurement conditions and targets | OPEN |
| RC-04 | SRS/requirements consolidation status | Progress table previously marked consolidation/SRS alignment DONE while conflicts remained | Feedback F09 and TimePlan.tex | REVISE | “Requirements consolidation and SRS alignment — OPEN”; draft requirements exist, but the baseline is not frozen. | Time plan, abstract/status statements, chapter 3, QA report | Verify all IDs/meanings align in actual authoritative files and approval is recorded | PASS for thesis status correction; baseline remains OPEN |
| RC-05 | NFR performance/resource targets | Target hardware and representative workload not yet selected; universal thresholds not justified | Proposed.tex states target device/workload remain unselected | KEEP / TO BE FROZEN | Retain measurable obligations to record latency, throughput, CPU, memory, and storage. Do not present supplementary numeric targets as approved. Freeze thresholds only after platform/workload selection, baseline measurements, and stakeholder approval. | SRS, test plan, architecture, project plan | Select hardware and workload; define measurement boundaries; run baseline benchmark; record approval | OPEN |
| RC-06 | Source identifiers SRC-001..006 in thesis | Thesis uses these as controlled source identifiers, but the external source register is absent from this archive | Proposed.tex narrative references a source register that was not supplied | KEEP with qualification | Treat source IDs in this revision as identifiers referenced by the existing thesis text; do not claim the underlying source register was independently recovered. Newly added `REV-SRC-01..06` are explicitly revision-local audit labels, not historical stakeholder IDs. | Traceability table, source register, thesis | Recover and version the actual source register; map revision-local labels to actual records or replace them | OPEN |

## Interim baseline rules

1. The requirements baseline is **DRAFT / NOT FROZEN**.
2. No conflicting ID is silently renumbered to hide a semantic conflict.
3. SRS NFR-003 remains the edge-feasibility draft requirement; health/safe-failure wording is treated as a separate supplementary proposal pending final ID assignment.
4. FR-013 reporting is a draft candidate; normative force is OPEN pending confirmation.
5. NFR targets without a justified measurement basis remain `TO BE FROZEN`.
6. A planned test is not a completed test. The thesis does not claim production-tested security, autonomous enforcement, or verified live Fortinet integration.
