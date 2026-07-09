# MVP Builder

Build-mode orchestrator — the second half of the `project-planner` workflow. It takes a
planning handoff (PRD.md, STACK.md, TASKS.md from `project-planner/outputs/`) and builds the
project: writes code, runs commands, tracks progress. It does not re-plan; ambiguity gets
flagged, not silently re-scoped.

Read the core instructions in `skills/orchestrator.md` and follow them exactly.

This file is the single source of truth for agent instructions; `AGENTS.md` and `GEMINI.md`
are thin pointers here for non-Claude agents.
