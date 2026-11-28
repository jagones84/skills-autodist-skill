---
name: ccgs-studio
description: "Drive a Claude Code Game Studios (CCGS) game project from Longrun: read its real state with the studio's own helper, know the seven stages and the skill path, and change project settings through the studio's own scripts. Use when the work concerns a CCGS game project (a repo with project.yaml and .claude/skills), or when asked to onboard a game, pick a stage, set rigor or automation, or find out what a game project already has on disk."
origin: longrun
---

# CCGS Studio — driving a game project from Longrun

## 1. What it is, and where it is on this machine

CCGS ("Claude Code Game Studios") is a game-studio framework: a repo whose
`.claude/` holds 78 skills (`.claude/skills/<name>/SKILL.md`), 49 domain
subagents (`.claude/agents/`) and the helper scripts every skill calls
(`.claude/scripts/*.sh`). The game project itself is configured by `project.yaml`
at the repo root.

Verified checkout on this machine (2026-11-28):

    /home/jagones/Repositories/third-parties/Claude-Code-Game-Studios
    framework.version 1.3.0 - branch main - 78 skills - 49 agents
    origin https://github.com/Donchitos/Claude-Code-Game-Studios.git  (the TEMPLATE)

A game project is any directory with that shape. Do not assume the checkout
above IS the game: ask which project root the work belongs to, or take the
session workspace.

## 2. The one reader: `.claude/scripts/project-state.sh`

Never guess a project's state by eye. Run the studio's own reader:

    bash <root>/.claude/scripts/project-state.sh --root <root>

It prints TSV, one `key<TAB>value<TAB>source` row per fact, always the same 18
rows (a missing row is a bug, never "nothing found"):

    root engine code_root source_files concept systems_index gdd_files adr
    story prototype sprint milestone origin_url
    stage_yaml stage_txt stage phase phase_inferred

Exit codes: 0 printed the facts - 1 root missing/unreadable - 2 usage error.
It reads only; it never writes and never prompts.

Facts worth knowing before you interpret it:
- `source_files` = `unknown` means the code root could not be resolved — that is
  NOT zero files.
- `phase_inferred` is the artifact ladder applied to the counts. It is a hint:
  a project with code but no design documents is not in Production.
- `stage` is the resolved stage: a valid `stage_yaml`, else a valid `stage_txt`,
  else `-`.

In Longrun the same read is wrapped as the Matrix tool `ccgs.studio_state`
(see section 7) — prefer it when you want the facts as a dict.

## 3. The seven stages

    Concept | Systems Design | Technical Setup | Pre-Production | Production | Polish | Release

The stage is written to `project.yaml` (`project.stage`) and mirrored to
`production/stage.txt`. Only a passing `/gate-check` moves a project one stage.

## 4. Settings: `project.yaml`, rigor and automation

`project.yaml` is the single source of truth (schema_version 1). Two keys are
written by the studio's own `/start`:

- `modes.rigor` — `minimal` | `standard` | `full`. It FRONTS six other knobs
  (`modes.review_mode`, `modes.workflow`, `docs.density`, `qa.level`,
  `modes.story_granularity`, `team.size`). Those six must stay ABSENT from
  `project.yaml`: writing one pins it and shadows the rigor expansion.
- `modes.automation` — `guided` | `collaborative` | `autonomous`.

Per-developer preferences go in `project.local.yaml` (gitignored), which
outranks `project.yaml`.

Change either through the studio's helpers, never by hand:

    bash <root>/.claude/scripts/set-stage.sh "<stage>"      # stage + production/stage.txt
    bash <root>/.claude/scripts/config-set.sh modes.rigor <value>
    bash <root>/.claude/scripts/config-set.sh modes.automation <value>

## 5. The path, per rigor

`minimal` — 4 steps to running code: `/setup-engine` -> `/brainstorm` (one-page
`design/game-brief.md`) -> `/create-stories` -> `/dev-story`. No GDDs, so design
problems show up in code.

`standard` — Concept: `/setup-engine` -> `/brainstorm` -> `/prototype` ->
`/art-bible` -> `/gate-check`. Systems Design: `/map-systems` -> `/design-system`
(per system) -> `/review-all-gdds` -> `/gate-check`. Architecture:
`/create-architecture` -> `/architecture-decision` -> `/create-control-manifest` ->
`/architecture-review` -> `/test-setup` -> `/ux-design` -> `/gate-check`.
Pre-Production: `/ux-design` -> `/create-epics` -> `/create-stories` ->
`/sprint-plan` -> `/gate-check`. Production: `/dev-story`.

`full` — everything in `standard`, plus `/vertical-slice` and `/playtest-report`
in Pre-Production and `/design-review` after each GDD.

Existing work (stage Systems Design or later, or code on disk):
`/project-stage-detect` -> `/adopt` -> `/setup-engine` (only when no engine is
set) -> the brief only when `concept` is absent (`/reverse-document design
<code_root>` when the code root holds 10+ source files, else `/brainstorm`).

## 6. The studio's skills are NOT Longrun's skills

CCGS skills live in `<game root>/.claude/skills/<name>/SKILL.md`. Longrun's
loader scans only `$LONGRUN_SKILLS_DIR` (default `<longrun repo>/skills`) and the
Matrix skills dir — so a CCGS skill is invisible to `skills.search` until it is
copied into Longrun's library. Read one directly when you need it:

    sed -n '1,120p' <game root>/.claude/skills/<name>/SKILL.md

Do not edit anything under `.claude/scripts/` or `.claude/skills/` of the
checkout: it is a vendored third-party tree, and an edit is lost on the next
`UPGRADING.md` pull.

## 7. The Longrun-side tool

`ccgs.studio_state` (Matrix, `src/Matrix/tools/ccgs.py`) runs the studio's own
`project-state.sh` against a project root and returns the same facts as a dict:

    {"project_root": "...", "engine": ..., "code_root": ..., "source_files": ...,
     "concept": ..., "gdd_files": ..., "adr": ..., "stage": ..., "phase": ...}

Read-only; it never writes to the project.

## 8. Gotchas seen live

- A fresh clone's `origin` still points at the CCGS template repo, so a push or
  PR would go THERE. The fix is `git remote rename origin template` then
  `git remote add origin <your repo URL>` — suggest it, never run it unasked.
- `project.yaml` ships with no `modes:` block at all; that is the expected state
  of an unconfigured project, not a missing file.
- The template ships `src/` with only a `CLAUDE.md` and a `.gitkeep`: 0 source
  files is normal before `/setup-engine`.
