# School Radar · Liberal-Arts-to-Tech Master's Program Selector

[![ci](https://github.com/momenhanyhisin-cloud/school-radar/actions/workflows/ci.yml/badge.svg)](https://github.com/momenhanyhisin-cloud/school-radar/actions/workflows/ci.yml)

A reference tool for applicants from humanities / social-science backgrounds (English, linguistics, etc.) moving into Data Science, Information Science, Digital Humanities, Business Analytics, Localization, and Computational Linguistics master's programs. Target intake: Fall 2028.

## Files
- `index.html` — Self-contained selection report (open directly in a browser). Covers the safe-tier deep dive, reach-tier thresholds, budget estimates, application timeline, gap-closing plan, and a verification checklist.
- `data/选校数据库_文科转码_公开版.md` — Structured program database: regions C1–C18 plus C19 (Computational Linguistics / NLP / Language Technology track). Fields: QS rank, tuition, prerequisites, deadlines, official links, tier, verification status, and matching logic.

## Usage
- Local: open `index.html` in any browser.
- Online (GitHub Pages): repo Settings → Pages → Build and deployment → Source = "Deploy from a branch" → Branch = `main` / `/(root)` → Save. After about one minute, visit `https://momenhanyhisin-cloud.github.io/school-radar/`.

## Data conventions
- Official university sources take priority; third-party or estimated figures are marked "待核验" (to be verified). Costs are converted to CNY, and each entry carries a source link.
- Figures reflect the 2026/27–2027 published cycles. Fall 2028 deadlines and tuition are generally not yet published; any such reference must be flagged "to be verified / projected".
- Exchange rates and living costs are rough estimates. Confirm against each university's current-year figures before applying.

## Maintenance
This repository is maintained periodically by the owner. Updates are pushed only on explicit request. When the data file changes, regenerate its checksum: `sha256sum data/选校数据库_文科转码_公开版.md > SHA256SUMS`.

## Disclaimer
For reference only; not an admission guarantee. All program details are subject to each university's official current-year publication.

## Privacy
This repository contains public program data only. No personal information of any specific individual is included.
