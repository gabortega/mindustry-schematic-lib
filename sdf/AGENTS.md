# AGENTS.md: sdf (Schemacode sources)

The source of every schematic in this repository, written in [Mindcode](https://github.com/cardillan/mindcode)'s
Schemacode. Each `<name>.sdf` here has its compiled `<name>.msch` and `<name>.png` at the same relative path under
`../msch/` (`../msch/AGENTS.md`). Read the root `../AGENTS.md` first.

## Layout

| Path | What it holds |
|---|---|
| `designs/<tier>/<category>/<name>.sdf` | The designs' sources. Tier and category as in `../msch/AGENTS.md`. |
| `training/<name>.sdf` | The training schematics' sources, flat. A design for one place on one map carries its scanned ground in the source. A schematic stored as provided has a source decompiled with Mindcode's decompiler, which rebuilds it up to configs that act the same; its `.msch` stays as provided. |

## What a source holds

1. **Credit**, when someone other than the contributor made it: a first line `// Original author: <name>`, kept in every
   variant (root `../AGENTS.md`, "Credit original authors").
2. **Plain comments** (`// ...`) explaining the design's choices. They don't reach the schematic.
3. **Generator settings**, one per `// @` comment line, before `schematic`: `// @warmup`, `// @ticks`,
   `// @sourceRate`, `// @ore`, `// @oreTiles`, `// @terrain`, `// @core`, `// @planet`, `// @accepted`,
   `// @theoretical`, `// @derelict`, `// @rules`, and for some decompiled sources `// @allowLinkGaps`. They set how
   the design is simulated: the warmup and measuring window, the item source rate, the ground (ore, terrain, core,
   derelict blocks), the game rules and accepted shortfalls.
4. **The schematic**: `schematic`, its `name`, then one line per block (`@kiln at (0, 2)`, `@sorter at (2, 3) item @sand`,
   `@bridge-conveyor at (2, 1) connected to +(0, 1)`). The schematic's description and tags are not written here: the
   generator writes them into the `.msch` from the simulation.

## Changing a source

Follow the root `../AGENTS.md`, "Changing or adding a design": edit the `.sdf`, regenerate its `.msch` and `.png`, and
check the generator's summary. Never edit the `.msch` to match the source; regenerate it.
