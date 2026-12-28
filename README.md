# lifekit-health

> [!NOTE]
> **Archived on December 16, 2026.** This repository is frozen and read-only.

**Vision.** Small local tools that an AI agent can call to track workouts, food and daily state, kept as plain JSON files on your own machine.

**What it did.** It held three command-line tools: `workout-claw` logs gym sessions and reports personal records, `nutrition-claw` logs meals and macros with offline semantic search, and `life-state` records mood, energy, soreness and sleep. Each tool has a `SKILL.md` file that tells an agent when to call it.

**Why it was retired.** The reference deployment, [lifekit-stack](https://github.com/lifekit-hq/lifekit-stack), now records workouts and food in [wger](https://github.com/wger-project/wger). The code here is frozen, not fully stopped: `life-state` is still called by an agent in that deployment.

**Successor.** [wger](https://github.com/wger-project/wger) for workouts and food, and the [Kit agent](https://github.com/lifekit-hq/lifekit-stack/tree/main/defaults/agents/kit) in lifekit-stack for daily state.

### Example: log a set, read it back

The first command logs one set of bench press, ten reps at 60 kg. The second reads back the estimated one-rep max for bench. The third reads back the stored session. The set is invented sample data.

```console
$ workout-claw log "bench 1x10@60" --date 2026-12-27
logged:
  date: 2026-12-27
  session_id: pPaDt24m
  muscle_group: chest
  time: 09:18
  exercises_count: 1
  total_sets: 1
  total_volume_kg: 600
exercises:
  - name: bench
    muscle: chest
    sets: 1
    reps_per_set: 10
    weight: 60

$ workout-claw pr bench
exercise: bench
estimated_1rm_kg: 80
from_set:
  date: 2026-12-27
  weight_kg: 60
  reps: 10
formula: "Epley: 1RM = weight × (1 + reps/30)"

$ workout-claw last
date: 2026-12-27
id: pPaDt24m
time: 09:18
muscle_group: chest
total_sets: 1
total_volume_kg: 600
exercises:
  - name: bench
    muscle: chest
    sets: 1
    reps_per_set: 10
    weight: 60
    total_volume_kg: 600
```

**The log.** `log` appends the session to one JSON file per day, tags each exercise with a muscle group, and computes the volume. The write goes to a temporary file that is renamed into place, so a crash cannot leave a half-written day file.

**The read back.** `pr bench` reads the stored set and applies the Epley formula: 60 kg × (1 + 10/30) = 80 kg. `last` shows the stored session as written. Both come from the file on disk, not from the command's input.

**The confirm step.** The skill was written to say a set is logged only after the read back shows it. If the read back does not show the set, the agent reports that the set is not logged.

### Credits

`nutrition/` holds nutrition-claw, written by Peter "Pita" Martischka and published as `@pita/nutrition-claw` under the MIT license (see `nutrition/package.json`). This repository is only where it was published. This note makes no claim about its design or results.

---

The lifekit **health module**: local-first CLI tools + agent skills for workout, nutrition, and daily-state tracking. Built for [OpenClaw](https://openclaw.ai) agents, usable by humans directly.

| dir | npm / ClawHub | role | lang |
|-----|-----|------|------|
| [`workout/`](workout/) | `workout-claw` | gym workout tracker — sessions, PRs, volume-by-muscle | TypeScript |
| [`nutrition/`](nutrition/) | `@pita/nutrition-claw` | meals, macros, food library with local semantic search (offline ONNX embeddings) | TypeScript |
| [`life-state/`](life-state/) | `life-state` | daily mood/energy/soreness/sleep capture with merge semantics | TypeScript |

`workout/` stays here for standalone use. lifekit-stack, the reference deployment, no longer uses `workout-claw`: it records workouts in [wger](https://github.com/wger-project/wger).

## Architecture: CLI + SKILL.md, no daemon

Each tool is two layers:

1. **A deterministic CLI** — plain-JSON storage under `~/.workout-claw/`, `~/.nutrition-claw/`, `~/.life/state/` (override with `LIFE_STATE_DIR`). YAML output built for agent parsing. No network, no daemon, fully local.
2. **A `SKILL.md`** — tells any agent when to invoke the CLI (trigger phrases), how to call it, and how to verify writes (log → read back → only then confirm).

The skills are published on [ClawHub](https://clawhub.com); the binaries install from npm. Skills declare `metadata.openclaw.requires.bins` so OpenClaw gates them until the binary is on PATH instead of failing silently.

Cross-skill design: `life-state` is the shared state primitive — workout/nutrition coaching reads today's energy/soreness before recommending intensity.

## Install

```bash
# binaries
npm install -g workout-claw life-state
# nutrition-claw: see nutrition/README.md (native ONNX deps)

# skills (OpenClaw)
openclaw skills install workout-claw
openclaw skills install nutrition-claw
```

## Develop

```bash
( cd workout    && npm ci && npm test )   # build + node:test suite
( cd life-state && npm ci && npm test )
( cd nutrition  && npm ci && npm run build )  # build requires bun
```

---
_Consolidated 2026-06-08 from dsdevq/{workout-claw, life-state, health-claw} (archived); `nutrition/` joined 2026-07-20 (first public source release — previously ClawHub-only)._
