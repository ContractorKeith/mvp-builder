# mvp-builder

A build-mode repo. Drop in a planning handoff and start shipping.

Open it in Claude Code, Codex, or Gemini CLI. Drop your `project-planner/outputs/`
files into the root. Run `/build` (Claude Code) or just say "read the plan and
start building." The AI reads the plan and starts building.

---

## The chain

```
project-planner  →  outputs/  →  mvp-builder  →  ship
```

`project-planner` produces the plan. `mvp-builder` executes it.
Each repo has one job.

> See [project-planner](https://github.com/ContractorKeith/project-planner) for the planning side of the chain.

---

## Getting started

**Option 1 — Use as a GitHub template** (recommended):
Click the **"Use this template"** button on GitHub to create your own copy.

**Option 2 — Clone directly:**
```bash
git clone https://github.com/ContractorKeith/mvp-builder.git my-project
cd my-project
```

---

## Quickstart

**With a planning handoff:**
1. Copy the files from `templates/new-project/` into the root of this repo.
2. Fill them out with your project's details.
3. Open in your AI coding tool.
4. Run `/build` (Claude Code) or tell it to read the plan and start.

> **Note:** The `CONTEXT.md` file in the template is a placeholder. You may still want to bring over context from a `project-planner` run.

**Without a handoff:**
1. Open in your AI coding tool.
2. Run `/build` or describe what you want to build.
3. The AI runs a quick inline planning pass, then builds.

> Heads up: don't use `/init` in Claude Code — that's a built-in command that
> generates a CLAUDE.md, not the build entry point.

---

## What the AI does

1. Reads your plan files.
2. Works through `TASKS.md` sprint 1, one task at a time.
3. After each task: tells you what was built, what to verify, and marks it done.
4. Saves progress to `outputs/SESSION.md` so any session can pick up mid-sprint.
5. At the end of the sprint: runs a fresh-eyes spec audit against the PRD before
   calling it done.

---

## How to use

The core logic is stored in `skills/orchestrator.md`. But you don't need to do anything manually because we provide proxy files out of the box for the most common tools. Each AI tool will read its respective proxy file automatically:

| Tool | Setup |
|---|---|
| Claude Code | Works out of the box — reads `CLAUDE.md` automatically, plus a `/build` command |
| OpenAI Codex | Works out of the box — reads `AGENTS.md` automatically |
| Gemini CLI | Works out of the box — reads `GEMINI.md` automatically |
| Cursor | Works out of the box — `.cursor/rules/` (legacy `.cursorrules` also included) |
| Windsurf | Works out of the box — `.windsurf/rules/` (legacy `.windsurfrules` also included) |

---

## Structure

```
mvp-builder/
├── .claude/commands/build.md ← /build command for Claude Code
├── .cursor/rules/            ← IDE instructions for Cursor (+ legacy .cursorrules)
├── .windsurf/rules/          ← IDE instructions for Windsurf (+ legacy .windsurfrules)
├── CLAUDE.md                 ← proxy to orchestrator
├── GEMINI.md                 ← proxy to orchestrator
├── AGENTS.md                 ← proxy to orchestrator
├── README.md
├── LICENSE
├── CONTRIBUTING.md
│
├── templates/
│   └── new-project/          ← clean handoff files for a new project
│       ├── PRD.md
│       ├── STACK.md
│       ├── TASKS.md
│       └── CONTEXT.md
│
├── skills/
│   ├── orchestrator.md       ← core orchestrator logic
│   ├── pre-build-checklist.md← pre-task check: spec, done-state, dependencies
│   ├── task-breakdown.md     ← break large tasks into steps
│   ├── code-reviewer.md      ← review code against PRD + stack
│   ├── spec-audit.md         ← fresh-eyes audit of the build against the PRD
│   ├── remediation.md        ← batch accumulated feedback into one fix pass
│   ├── progress-tracker.md   ← update SESSION.md + TASKS.md
│   ├── inline-planning.md    ← quick plan when no handoff exists
│   └── skill-creator.md      ← create new skills mid-session
│
├── examples/
│   └── quickquote/           ← sample handoff + session state
│       ├── PRD.md
│       ├── STACK.md
│       ├── TASKS.md
│       ├── CONTEXT.md
│       └── SESSION.md
│
└── outputs/                  ← session state, generated artifacts
    └── SESSION.md            ← written each session, read on init
```

---

## Example outputs

The `examples/quickquote/` folder contains a sample handoff and mid-sprint session state
for a fictional quoting app. Browse it to see what a working build session looks like.

---

## Growing the skill set

If the AI needs a capability not covered by existing skills, ask it to create one:
> "Create a skill for [X]"

It uses `skills/skill-creator.md` and the new skill lands in `/skills/` immediately.

---

## License

MIT
