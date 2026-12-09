# mindustry-schematic-lib

A library of [Mindustry](https://github.com/Anuken/Mindustry) schematics. Each design is kept twice: as text, in
[Mindcode](https://github.com/cardillan/mindcode)'s Schemacode (`.sdf`), and as the game schematic compiled from it
(`.msch`, with a PNG preview). Every schematic was generated and simulated with
[SchemBench](https://github.com/gabortega/SchemBench), so the numbers in its description (minimum input, expected output,
liquids, power) are measured on the game's own code, not computed by hand.

> Note: this repository's documentation was written with the help of AI assistants.

## What is inside

| Directory | What it is |
|---|---|
| `schematics/msch/` | The schematics to import in game: each `.msch` next to its `.png` preview. |
| `schematics/sdf/` | The Schemacode source of each schematic, at the same path with the `.sdf` extension. |

Both trees share one layout:

| Path | What it holds |
|---|---|
| `designs/<tier>/<category>/` | General-purpose designs. Tier: `early/` (no titanium or later material in the build cost) or `mid-late/`. Category: `single/` (one output type), `core/` (core setups), `util/` (item buffers). |
| `training/` | Additional test cases for SchemBench: designs for one place on one map (Triad, Stained Mountains, Archipelago, ore patches), and special-purpose schematics (bug reproductions, real-world layouts) kept as provided or as fixed variants. Not meant as designs to play with. |

## Designs

| Tier | Category | Designs |
|---|---|---|
| early | core | V1 Core Setup |
| early | single | Graphite Press 06x, 08x, 12x, 16x; Kiln 04x, 05x, 06x, 08x, 10x; Pyratite Mixer 07x, 14x; Silicon Smelter 04x, 06x, 07x, 08x, 10x |
| mid-late | core | V2, V3, V4 Core Setup |
| mid-late | single | Blast Mixer 07x; Kiln 05x, 10x; Multi-Press 05x; Phase Weaver 04x; Silicon Crucible 09x; Silicon Smelter 06x, 07x, 10x |
| mid-late | util | Buffered checkpoint, (2x2), (3x2), (4x2) |

The number in a name is the count of production blocks (`Kiln 04x`: four kilns). `training/` holds 48 more schematics, kept as test cases for SchemBench.

## Usage

**In game:** copy a `.msch` into Mindustry's `schematics` folder, or open it from the schematics menu with
**Import → Import File**. Its description states what it needs and what it gives.

The designs are tested in a sandbox: item sources, item voids and power sources mark where the inputs enter, where the
outputs leave and where power comes from. Replace them with the real supply lines, conveyors to the core and generators
when placing a design.

**Rebuilding a schematic** from its source needs SchemBench's generator (see its README for the build):

```bash
java -jar <SchemBench>/generator/build/libs/schematic-generator.jar \
  "schematics/sdf/designs/early/single/Kiln 04x.sdf" --out schematics/msch/designs/early/single/
```

The generator simulates the design and writes the `.msch` (with its description and tags) and the PNG. Never edit a
`.msch` by hand: change the `.sdf` and regenerate.

## Contributing

Contributions go through feature branches and pull requests into `main`; see `CONTRIBUTING.md`. Two things to know
before uploading anything:

- **Only upload schematics you made yourself, or that you have the author's explicit permission to upload.** Other
  people's schematics (from the Workshop, Discord, schematic sites, videos, servers or anywhere else), including
  recreations or tweaked copies of them, are not accepted without that permission, and are removed if found.
- **Credit the original author** of a schematic you didn't make: `// Original author: <name>` as the first line of its
  `.sdf`, and in the pull request.
- **Everything here is public under the MIT license.** A schematic uploaded here may be used by anyone for any purpose,
  including **training AI models**, other projects and datasets, and commercial use, and copies outlive its removal.

## License

MIT, see `LICENSE`. Contributions are accepted under the same license (`CONTRIBUTING.md`).
