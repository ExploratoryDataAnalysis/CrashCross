# Progress log (resume point for the next session)

Keep this short and current. Newest first.

## 2026-11-20 — Milestone 1: research site scaffold
- Export run used: `analysis/v6-export-20261120-08` (COMPLETE.json present, status
  `validated_with_documented_report_differences`, manifest hash verified by the build script).
- `scripts/build_site_data.py` copies only publishable files (manifest access classes
  `public_candidate_*`, `aggregate_review`) into `web/public/data/` and writes `site_manifest.json`.
- `web/`: Vite + React + TS + Tailwind + Plotly site. Overview, chapters 1–6, Appendices, Report
  (pdf.js reader), Resources implemented. EDAgent tab: in progress (backend in `api/`).
- Next: EDAgent backend + UI, docs, verification script, deployment notes.
