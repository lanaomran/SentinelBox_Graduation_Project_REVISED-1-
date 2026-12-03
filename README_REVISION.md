# SentinelBox revised graduation-project archive

This archive contains the revised LaTeX source and assets, compiled thesis PDF (`main.pdf`), revision QA report, feedback traceability map, requirements reconciliation ledger, and corpus-focus chart.

## Build
From this directory, run:

```bash
latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex
```

The project uses `biblatex` with Biber, run by `latexmk`. The supplied PDF compiled successfully in the revision environment. Some non-fatal font and table-layout warnings remain; see `REVISION_QA_REPORT.md`.

## Evidence and status boundaries
- The requirements baseline is a draft, not frozen.
- FR-013 and NFR identity/meaning conflicts remain open pending source-register recovery and approval.
- Counterexample bibliographic leads and some metadata are marked unverified where source records were not included.
- Planned verification activities are not represented as completed tests.
- No production security, autonomous enforcement, or live Fortinet integration is claimed.
