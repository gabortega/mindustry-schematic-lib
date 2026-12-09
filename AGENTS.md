# AGENTS.md

Guidance for AI coding agents working in this repository. This file is the single entry point; read the nearest
`AGENTS.md` before editing (see "Hierarchical AGENTS.md Structure" below). The overview for people is `README.md`.

## Repository Overview

**mindustry-schematic-lib** — a library of [Mindustry](https://github.com/Anuken/Mindustry) schematics, with no code of
its own. Each design is stored twice: its Schemacode source (`.sdf`, [Mindcode](https://github.com/cardillan/mindcode)'s
schematic language) and the schematic compiled from it (`.msch`) with a PNG preview. Both are produced by
[SchemBench](https://github.com/gabortega/SchemBench)'s generator, which compiles the source with Mindcode's schematic
builder, simulates it headless on the game's own code and writes the measured input, output, liquids and power into the
schematic's description and tags. A design's generator settings ride along as `// @` comment lines at the top of its
`.sdf` (`// @warmup`, `// @ticks`, `// @sourceRate`, `// @ore`, `// @oreTiles`, `// @terrain`, `// @core`,
`// @planet`, `// @accepted`, `// @theoretical`).

The library is only worth something if its numbers match the game, so every number comes from a simulation run, never
from memory.

### Layout

- **`schematics/msch/`** — the schematics: each `<name>.msch` next to its `<name>.png`.
- **`schematics/sdf/`** — the sources: each `<name>.sdf` at the same relative path as its `.msch`.

Both trees mirror each other file for file:

- **`designs/<tier>/<category>/`** — tier `early/` (no titanium or later material in the build cost) or `mid-late/`;
  category by number of output types (`single/`, `double/`, ...), or for logistics designs (no production blocks) by
  purpose: `core/` (core setups), `util/` (item buffers).
- **`training/`** — additional test cases for SchemBench, not designs offered for play. Flat, no tier or category.
  Designs for one place on one map (scanned ground in the source: Triad, Stained Mountains, Archipelago, ore patches),
  generated and described like every design; and special-purpose schematics (bug reproductions, regressions, real-world
  cases such as the "T5 Feeder" and "T5 Reconstructors" variants), stored as provided or as fixed variants, with no
  tier and no description. SchemBench's tests and feature tests run them.

## Start Here: What to Read for Your Task

| Task | Read |
|---|---|
| Add or change a design | "Changing or adding a design" below; SchemBench's `AGENTS.md` |
| Answer a question about a design | Its `.sdf`, its `.msch` description; then simulate it with SchemBench's simulator |
| Find a design | `README.md`, "Designs"; or list `schematics/sdf/` |
| Contribute (branch, commit, pull request) | `CONTRIBUTING.md` |

## Core Principles

1. **Start from a simulation run** for any number, rule or behaviour, not from memory or outside sources.
2. **Trace every unexpected result to the source of truth before explaining it.** The source of truth is the code that
   decides the behaviour: the Mindustry source (`deps/Mindustry/core/src/mindustry/` in SchemBench), or SchemBench's
   generator and simulator. Read it, cite the file and the member, then decide which of these it is:
    - the behaviour is real: change the design or the expectation;
    - the tool is wrong: report it in SchemBench, with the design that shows it;
    - the reference is wrong: correct it through its own workflow.

   Never guess a cause or report a number nobody ran.
3. **Report only what was run.** Numbers come from the simulator, not from arithmetic alone; failures and skipped steps
   are reported as they are.
4. **Never fit the description to the result.** A `.msch` description is written by the generator; never reword it by
   hand.

## Scope & Guidelines for Agents

- **The designs are largely human-designed.** Any change keeps the layout condensed and follows the design's existing
  style; do not rearrange a design nobody asked to change.
- **When proposing a design change**, advise the user to **review it in game before committing**.
- **Do not modify a design** unless the user has explicitly asked for it.
- **Never add someone else's schematic.** Add, copy, recreate or convert a schematic from another source (the Steam
  Workshop, Discord, a schematic site, a video, a screenshot, a server) only when the user confirms they made it or have
  the author's explicit permission to contribute it under the MIT license; otherwise refuse and say why
  (`CONTRIBUTING.md`). Everything added here is public and may be reused by anyone, AI training included.
- **Credit original authors.** A schematic made by someone other than the contributor starts its `.sdf` with
  `// Original author: <name>` (as in the `training/T5 ...` sources), and so does every variant of it. Keep the line
  when editing or adding a variant; it is a plain comment, not a `// @` setting.
- **Never edit a `.msch` or `.png` by hand.** They are generated (see "Generated Artifacts"); change the `.sdf` and
  regenerate.
- **Keep the two trees in step.** Every `.sdf` has its `.msch` and `.png` at the same relative path, and the reverse;
  a rename or move touches all three.
- **Training schematics are test cases: keep them as they are.** One stored as provided stays as provided, even when
  it is flawed (the flaw may be what a test pins). Fix one by adding a variant (`<name> (fixed)`), never by overwriting
  it. Add one when SchemBench needs a new case (a bug reproduction, a real-world layout, ground from a real map).
- Focus assistance on **finding**, **explaining** and **simulating** designs. Do not reorganise the library or add
  designs unless the user asks.

### Working Conduct

- The person you work for answers for everything you produce: make it reviewable. Say what you changed, what you ran
  and its result, and what you couldn't verify.
- **Act instead of narrating.** When a tool call fails, re-read the error and change the approach; never retry it
  unchanged.
- **When the goal is met and validated, stop.** Don't invent follow-up verification.
- Commit or push only when asked, on a feature branch, never on `main` (`CONTRIBUTING.md`, "Workflow: feature
  branches"). Never commit secrets or build output.

## Changing or adding a design

1. Edit or add the source: `schematics/sdf/designs/<tier>/<category>/<name>.sdf`, or `schematics/sdf/training/<name>.sdf`
   for a design usable on one map only. Generator settings go in the `// @` comment lines.
2. Generate it with SchemBench's generator (build: SchemBench `README.md`):

   ```bash
   java -jar <SchemBench>/generator/build/libs/schematic-generator.jar \
     "schematics/sdf/designs/<tier>/<category>/<name>.sdf" --out "schematics/msch/designs/<tier>/<category>/"
   ```

   It writes the `.msch` (description and tags) and the `.png`, and prints a summary with any issues.
3. Check the summary: no issues, and the tier matches the folder.
4. SchemBench's tests read the designs from `schematics/msch/` and `schematics/sdf/` under its root (its
   `generator/build.gradle`: `schematics.root`, `sources.root`), the layout of this repository. Run them against the
   changed design: SchemBench `AGENTS.md`, "How to Build & Run".

## Generated Artifacts

| Generated file(s) | Produced by | From |
|---|---|---|
| `schematics/msch/**/<name>.msch` | SchemBench generator | `schematics/sdf/**/<name>.sdf` |
| `schematics/msch/**/<name>.png` | SchemBench generator | `schematics/sdf/**/<name>.sdf` |

## Software Requirements

| Requirement | Version |
|---|---|
| **SchemBench** | to generate and simulate (its own requirements: JDK 25, Git) |
| **Mindustry** | to use the schematics in game; SchemBench pins the version the numbers were measured on |

---

## Hierarchical AGENTS.md Structure

```
mindustry-schematic-lib/
├── AGENTS.md              ← THIS FILE (repo-level)
├── README.md              ← overview and catalog for people
├── CONTRIBUTING.md        ← authorship rule, licensing notice, feature branch workflow
└── schematics/
    ├── AGENTS.md          ← carried over from SchemBench: its paths are SchemBench's layout, not this repository's
    ├── msch/{designs,training}/
    └── sdf/{designs,training}/
```
