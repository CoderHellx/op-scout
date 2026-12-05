# OpScout — VALORANT Operator Tendency Profiler (working title)

Category 1 (VAL/GC): VALORANT Tactical Scouting, Utility Placement & Operator Profiler.

> Status: project skeleton. Blueprint: **Operator Tendency & Sniper Profiler**. Stack: **FastAPI + React, built in PyCharm**.

## Repo layout
- `backend/` — FastAPI + Python pipeline that turns GRID feeds into Operator profiles
- `frontend/` — React dashboard
- `data/` — **aggregated** profile JSON only (committed so the demo runs with no API key). Raw GRID data is licensed and must never be committed: clone it next to this repo at `../stl-hackathon-2026-grid-starter` (override with `STL_DATA_DIR`).
- `docs/` — methodology write-up, screenshots for the AI workflow story
- `.idea/` — JetBrains project files, tracked on purpose as evidence of JetBrains usage
- `AI_SHOWCASE.md` — build log for the "Best AI-Powered Workflow Story" bonus prize

## Key dates
- Submissions close: **Jan 12, 2027, 11:00 am PT**

## License
MIT — see [LICENSE](LICENSE).
