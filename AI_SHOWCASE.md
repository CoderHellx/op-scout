# AI-Powered Workflow Story

Running log of how this project was built with JetBrains tools + AI coding agents.
Add a dated entry and a screenshot (in `docs/screenshots/`) at each milestone.

## Log

### 2026-11-23 — Kickoff
- Used Claude Code to read the official rules, then set up the repo: git, MIT license,
  `.gitignore` that keeps `.idea/` tracked, a `data/` folder for GRID files, and this log.
- Locked scope with Claude: Operator Tendency & Sniper Profiler, FastAPI + React, PyCharm.
- Claude read the GRID starter README and caught that raw data must never be committed, so the
  data repo lives next to the project and only aggregates are committed.
- Next: install PyCharm, open the repo in it, clone the GRID data, inspect the schema.
