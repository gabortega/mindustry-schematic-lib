# AGENTS.md: schematics

**Module:** `schematics` (Gradle `:schematics`; no Java source: its resources are the stored schematics, its tests the
design tests)
**Test packages:** `test/mindustry/schematics/` (`DescriptionTests`, `CheckTests`, `LogisticsTest`) with one sub-package
per schematic folder: `early/core`, `early/single`, `midlate/core`, `midlate/single`, `midlate/util`, `training`. Each
has an `../../SchemBench/AGENTS.md` listing its test classes, the design each covers and what it pins.

The finalized schematics: every stored design as a `.msch` file (importable in game) with its preview PNG, and one test
class per design. Read the root `../../SchemBench/AGENTS.md`, `RULES.md` (design rules and conventions) and `references/` (verified
numbers and design lessons) before changing a design.

**Core principles** (root `../../SchemBench/AGENTS.md`, "Core Principles" and "Scope & Guidelines for Agents"): look numbers up in `references/` first; build and test every schematic through
Schemacode and answer every question about one by simulating it; and always verify an unexpected or unsatisfactory
result against the Mindustry source in the submodule (`references/Mindustry/core/src/mindustry/`) before explaining,
working around or reporting it.

## Layout

| Path | What it holds |
|---|---|
| `resources/designs/<tier>/<category>/<name>.msch` | The designs. Tier: `early/` (no titanium or later material in the build cost) or `mid-late/`; category by number of output types: `single/`, `double/`, ... (`RULES.md`); logistics designs (no production units) by purpose: `core/` (core setups), `util/` (item buffers). |
| `resources/designs/<tier>/<category>/<name>.png` | Each design drawn like the game's schematic list preview, written by the generator next to the `.msch`. |
| `test/mindustry/schematics/<tier>/<category>/<Name>Tests.java` | One test class per design (package `early.single`, `midlate.single`: Java packages can't hold a hyphen). |
| `test/mindustry/schematics/DescriptionTests.java` | Every design's description (the training designs' too) states the numbers the simulation computes. |
| `resources/training/` | The training schematics, usable only on one map (flat: no tier or category; tests in `test/mindustry/schematics/training/`, see below). Designs for one place on one map (scanned ground: the Triad, Stained Mountains and ore-patch designs), generated and described like every design. And special-purpose schematics stored as provided or as fixed variants (bug reproductions, regressions, real-world cases such as the "T5 Feeder" and "T5 Reconstructors" variants): no tier, no description, and the simulator's feature tests run some of them. The sources are in `generator/test/resources/training/`: the designs' own, and for the others Schemacode decompiled with Mindcode's decompiler, which rebuilds them up to configs that act the same (`../../SchemBench/generator/AGENTS.md`); those stored files stay as provided. |

The designs are written in Schemacode (`references/languages/schemacode.md`) and stay in the generator at the same path
(`generator/test/resources/designs/<tier>/<category>/<name>.sdf`, `generator/test/resources/training/<name>.sdf`), which tests that each one still compiles to its
stored design block for block, with the generator's description and tags. Mindcode's schematic builder compiles them;
the generator adds the description, the tags and the PNG.

## Changing or adding a design

1. Edit or add the design in `generator/test/resources/designs/<tier>/<category>/<name>.sdf`, or in
   `generator/test/resources/training/<name>.sdf` for a design usable only on one map (Schemacode; the
   generator's settings go in `// @warmup`, `// @ticks`, `// @sourceRate`, `// @ore`, `// @oreTiles`, `// @terrain`,
   `// @core`, `// @planet`, `// @accepted`, `// @theoretical` comment lines; `DescriptionTests` reads a design's ground settings from its
   source, `DesignTest.terrainArgs`). A design for a real place takes its ground from the Mindustry AI assistant mod
   (`mod/AGENTS.md`): paste the scanned lines above `schematic`.
2. Generate it into this module:
   `java -jar generator/build/libs/schematic-generator.jar <design.sdf> --out schematics/resources/designs/<tier>/<category>/`
   (or `--out schematics/resources/training/`)
   (writes the `.msch` with its description and tags, and the PNG). Never edit a `.msch` by hand.
3. Add or update its test class here. The block counts come from the design; the footprint the tests assert is in the
   generator's summary (`footprint`) and in the simulator's `schematic.footprint`.
4. Run `./gradlew generator:test schematics:test` (CI runs them too, on every push and pull request). After a generator
   or simulator change, run `python3 regenerate.py --verify` instead: it regenerates every design and runs all
   tests.

## Tests

Design tests run the stored designs (compiled from their Schemacode sources) in the simulator and assert on its JSON. A
test that needs a variant of a design, or a small schematic of its own, writes it in Schemacode with
`DesignTest.schemacode(...)` (or derives it from a compiled design, as `aloneRates` does); it never assembles blocks
tile by tile or edits a `.msch`. When a test fails, debug with the simulator: rerun the design with `--probe x,y` on the
blocks involved (`../../SchemBench/simulator/AGENTS.md`, "Debugging with the simulator and Schemacode").

The test task sets `schematics.root` to `resources/` and `sources.root` to `generator/test/resources/`, and runs in
`references/Mindustry/core/assets` (the game assets from the submodule). `DesignTest.resource(name)` loads a schematic by
its path under `resources/` (`"designs/early/single/Kiln 04x"`, `"training/T5 Feeder"`), and `DesignTest.source(name)`
finds its Schemacode source at the same path under `generator/test/resources/` (for its ground: `terrainArgs`). A `.msch` here must be a
real schematic: an empty placeholder file fails `parser.SchemacodeDecompilerTests.storedDesignsRoundTrip`, and a design
without a description fails `DescriptionTests`.
`DesignTest` is the generator's test fixture (`../../SchemBench/generator/testFixtures`), shared with the generator's tests.

Each design has its own test class in the package of its tier and category, `mindustry.schematics.<tier>.<category>`
(`early.single`, `midlate.single`: Java packages can't hold a hyphen); a training schematic's is in `training`. They extend `DesignTest` (the generator's test
fixture), which boots the game, loads designs from `` with `resource("designs/<tier>/<category>/<name>")`,
checks the tier (`tier()`: `assertEarlyGame` / `assertMidLateGame`), runs the simulator and holds the rule checks
`assertFullAndNoWaste` (rule 1 at its full mark, 100%, which the stored designs keep: the 80% bar is for designs an agent stores
in its bridge's folder), `assertOutputLines` (rule 2) and `assertInputLines` (rule 3). Designs with splitters or a line running full need a
longer warmup (12000) and sometimes a longer window (`--ticks 36000`) before `assertFullAndNoWaste` holds.

`mindustry.schematics`:

- `DescriptionTests`: every stored design (both tiers) states its minimum input, expected output, liquids and power in
  its description (`Minimum input: 21 sand/s, 10.5 coal/s`, `Expected output: ...`, `Liquids: ...` or `none`,
  `Power: 210 power/s` or `none`, or `Power: 1920 power/s generated, 1890 used` with its own generators); checks them against the
  theoretical required input, output and liquids, the blocks' power use at full speed and the simulated generation. Logistics designs state `Intake:` (core setups) or `Throughput:` (item buffers) at
  their rate per input, and `Storage: <n> per item`: rerun at that `--source-rate` with another warmup (within 1%), and
  checked against the capacity the storage blocks report.
- `LogisticsTest`: the shared base of the logistics design tests (extends `DesignTest`): runs them with
  `--source-rate 12` (each source one titanium belt, `references/` `t-belt-into-sorter`), and checks block counts,
  footprint, intake, full outputs (11/s per unloader), storage, and every input on its own (`assertEveryInputAlone`,
  through `DesignTest.aloneRates`: the design with only that source).

`mindustry.schematics.early.single` (early-game builds: no titanium or later material in the cost):

- `GraphitePress06xTests`: "Graphite Press 06x" as provided (six graphite presses fed by one coal bridge chain), with a
  3600-tick warmup: the full 4 graphite/s from 8 coal/s, no power, nothing short or backed up.
- `GraphitePress08xTests`: "Graphite Press 08x": as many presses as one coal line feeds (96.5%): two rows of four
  presses around two coal columns, fed by a split row above the presses. 5.33 graphite/s into 1 void, 100% / 100%, in
  10x7 (30000-tick warmup: the small coal surplus fills buffers slowly).
- `GraphitePress12xTests`: "Graphite Press 12x" as provided: 12 graphite presses in two mirrored 5x9 columns, coal down
  the center, graphite from both columns sideways to one void on the ring. Full 8 graphite/s from 2 coal sources into 1
  void (71% of a titanium conveyor), a 10x9 footprint (area 90, 84.4% used, endpoints on the ring excluded), 100%
  conversion, no warnings.
- `GraphitePress16xTests`: "Graphite Press 16x": as many presses as two coal lines feed (96.5% each, no press shared):
  "Graphite Press 12x" with a fourth press row. 10.67 graphite/s into 1 void, 100% / 100%, in 10x12 (30000-tick warmup).
- `Kiln04xTests`: "Kiln 04x": four kilns around one center column, collectors above and below joined into 1 void down
  the right side. 8 metaglass/s, 100% / 100%, in 6x6 (sources in the rows next to the kilns).
- `Kiln05xTests`: "Kiln 05x": as many kilns as 1 lead and 1 sand line feed (90.5% of each); the bottom-left kiln slot is
  left empty and sand enters through it into the left column's bridge end, which passes the rest under the kilns to the
  right column (no splitter row); lead splits into both columns at a bridge end above. 10 metaglass/s into 1 void,
  100% / 100%, in 9x7 (area 63, down from 9x8) (12000-tick warmup).
- `Kiln06xTests`: "Kiln 06x": six kilns in 3 columns with two shared center columns; one collector touches all six, and
  one kiln also touches a second collector, so the outputs run 11 and 1/s (both voids on the right) (first line filled).
  12 metaglass/s, 100% / 100%, in 9x6.
- `Kiln08xTests`: "Kiln 08x": two "Kiln 04x" input columns, 8 lead/s and 8 sand/s per line; a bottom kiln shared by both
  collectors fills the first output: 11 and 5/s, both voids on the left. 16 metaglass/s, 100% / 100%, in 11x6 (86%
  used).
- `Kiln10xTests`: "Kiln 10x": as many kilns as 2 lead and 2 sand lines feed at full speed (11 reached only 96%): two
  "Kiln 05x"
  cells, the upper one mirrored, around a shared middle row where each lead line ends and feeds one column of each cell;
  each sand line enters through its cell's empty slot. One upper kiln also touches the lower output, so the outputs run
  11 and 9/s (voids on the right). 20 metaglass/s, 100% / 100%, in 9x13 (area 117, down from 15x8 = 120; ratio 1.44)
  (12000-tick warmup, 36000-tick window).
- `PyratiteMixer07xTests`: "Pyratite Mixer 07x": as many mixers as 1 lead and 1 sand line feed (95% each), with 1 coal
  line: exactly three inputs. Six mixers between four sorter columns (lead and sand alternate from below, coal from
  above); the seventh sits beside the last column's two sorters (sand and coal sideways) and takes lead from an end
  below it. Both collector rows meet at one end on the right. 5.25 pyratite/s into 1 void, 84 power/s, 100% / 100%, in
  13x8 (area 104, ratio 1.63) (60000-tick warmup, 36000-tick window).
- `PyratiteMixer14xTests`: "Pyratite Mixer 14x": as many mixers as 1 coal, 2 lead and 2 sand lines feed (95% each). Two
  mirrored strips of seven mixers around a shared middle row where the coal line ends at every column; each strip's
  outer column ends alternate lead and sand from its own lead and sand line, so every mixer gets all three items. Lead
  and sand enter on the top and bottom (rule 7 is a suggestion; grouping them cost an extra row). 10.5 pyratite/s into 1
  void (95%), 168 power/s, 100% / 100%, in 15x15 (60000-tick warmup, 36000-tick window).
- `SiliconSmelter04xTests`: "Silicon Smelter 04x": four smelters around one sorter column (coal from below, sand from
  above); the second sand line (12 sand/s is over one line) comes up a sand-only column on the right. 6 silicon/s into 1
  void on the left, 100% / 100%, in 7x6 (area 42, down from 6x8).
- `SiliconSmelter06xTests`: "Silicon Smelter 06x": six smelters in 3 columns with two shared center columns; one coal
  line split into both columns by a bridge end below the design (it was a sorter next to the source, which counted as
  two lines). 9 silicon/s into 1 void (81% of a bridge line), 100% / 100%, in 9x7 (12000-tick warmup).
- `SiliconSmelter07xTests`: "Silicon Smelter 07x": as many smelters as 1 coal and 2 sand lines feed (95% of each); the
  bottom-right smelter slot is left empty: coal enters through it into the right column's bridge end, which passes the
  rest under the smelters to the left column, and the collectors come down through it to the void, so neither a splitter
  row below nor a collector column is needed; sand splits above. 10.5 silicon/s into 1 void, 100% / 100%, in 11x7 (area
  77, down from 11x8) (12000-tick warmup, 36000-tick window).
- `SiliconSmelter08xTests`: "Silicon Smelter 08x": eight smelters in 4 columns, 3 input columns (the middle one sand
  only): 2 coal and 3 sand lines. 12 silicon/s, 10.5 and 1.5 into 2 voids on the left (first line filled), 100% / 100%,
  in 12x6.
- `SiliconSmelter10xTests`: "Silicon Smelter 10x": as many smelters as 2 coal and 3 sand lines feed at full speed (11
  reached only 96%): five smelter columns between four input columns, coal split from below, sand from above (one line
  per outer column, the middle two share the third, which runs full). 15 silicon/s, 10.5 and 4.5 into 2 voids on the
  left, 100% / 100%, in 15x8 (30000-tick warmup, 36000-tick window).

`mindustry.schematics.midlate.single` (mid-late-game builds; most are the compact unloader versions of an early design
with the same name):

- `BlastMixer07xTests`: "Blast Mixer 07x": seven blast mixers on the pyratite of seven pyratite mixers, which fill 1
  lead and 1 sand line (95% each); 1 coal and 1 spore line. One row of pyratite mixers, each with a blast mixer stacked
  on it that takes its pyratite directly (1:1); gap columns of unconfigured unloaders balance the inputs between
  neighbours, and each line enters once from the top through a bridge down a gap column into an end. 5.25 blast
  compound/s into 1 void, 252 power/s, every mixer at 100%, in 20x5 (area 100, ratio 4; down from 13x14 = 182)
  (12000-tick warmup, 36000-tick window).
- `Kiln05xTests`: "Kiln 05x": as many kilns as 1 lead and 1 sand line feed (90.5% of each): the "Kiln 04x" cell plus a
  fifth kiln on its right fed by two unloaders from its neighbours (`references/` `t-unloader-balance`). The fifth kiln
  fills only the middle of its column, so the collector rows meet at an end in the empty tile above it, with no
  collector column. 10 metaglass/s into 1 void, 100% / 100%, in 8x6 (area 48, down from 9x6) (12000-tick warmup,
  36000-tick window).
- `Kiln10xTests`: "Kiln 10x": as many kilns as 2 lead and 2 sand lines feed at full speed (11 reached only 96%): two
  "Kiln 04x"
  cells, each with its own lead and sand line, and two kilns stacked between them fed by unloaders from both cells. 20
  metaglass/s, 9 (left) and 11 (right), 100% / 100%, in 15x6 (area 90, down from 15x8; ratio 2.5, kept because every
  layout within 2:1 needed far more area, 9x13 = 117) (12000-tick warmup, 36000-tick window).
- `MultiPress05xTests`: "Multi-Press 05x": as many multi-presses as 3 coal lines feed (90.5% each); three presses side
  by side below and two above, offset so that each coal end (fed from the top, in the gaps beside the top presses)
  touches a bottom press and one or two top presses. One short conduit or router per press (5 water sources, 30 water/s,
  540 power/s). 20 graphite/s, 11 out the bottom and 9 out the top (rule 7 is a suggestion), 100% / 100%, in 10x8 (area
  80, down from 11x8).
- `PhaseWeaver04xTests`: "Phase Weaver 04x": as many phase weavers as 2 sand lines feed (90.5% each), with 1 thorium
  line (72.4%). Four weavers in a 2x2 grid around a middle feed row and a central collector column, all inputs from
  below: each sand line bridges up over a bottom weaver into an end that feeds its side through an unconfigured sorter,
  thorium bridges up into the middle end, the output leaves at the top, and the sorters refuse phase (both sideways
  targets are ends). 2 phase/s into 1 void, 1200 power/s, 100% / 100%, in 5x7 (area 35, ratio 1.4) (12000-tick warmup,
  36000-tick window).
- `SiliconCrucible09xTests`: "Silicon Crucible 09x": silicon crucibles with pyratite made in the design (no pyratite
  source): 9 crucibles to 8 mixers is the only ratio where every unit can run at 100% (48 silicon/s from 30 coal, 48
  sand, 12 lead). Three columns of three crucibles with two columns of four mixers between them; 15 unconfigured
  unloaders in the gaps balance sand, coal, lead and pyratite between neighbours (`references/` `t-unloader-balance`),
  so each line enters at one building. Coal from the top, sand from the top and both sides (opposite sides; rule 7 is a
  suggestion), lead from the bottom, 5 outputs on the bottom (4 x 10.67 + 5.33/s). Full 48 silicon/s, 100% / 100%, in
  17x14 (area 238, down from 27x21 = 567) (60000-tick warmup, 72000-tick window).
- `SiliconSmelter06xTests`: "Silicon Smelter 06x": six smelters in three columns; a sorter column on the left and a
  sand-only column on the right (sand from below passed up by sorters, an unloader on top handing coal across). One coal
  and two sand lines. 9 silicon/s into 1 void, 100% / 100%, in 9x6 (area 54, down from 9x7).
- `SiliconSmelter07xTests`: "Silicon Smelter 07x": as many smelters as 1 coal and 2 sand lines feed (95% of each):
  "Silicon Smelter 06x" plus a seventh smelter fed by two unloaders; the collector rows meet at an end in the empty tile
  above it, with no collector column. 10.5 silicon/s into 1 void, 100% / 100%, in 11x6 (area 66, down from 12x6)
  (12000-tick warmup, 36000-tick window).
- `SiliconSmelter10xTests`: "Silicon Smelter 10x": as many smelters as 2 coal and 3 sand lines feed at full speed (11
  reached only 96%). Five smelter columns between four input columns: sorter, unloaders, sorter, sand-only with an
  unloader on top. 15 silicon/s, 4.5 left and 10.5 right, 100% / 100%, in 15x6 (area 90, down from 15x8; ratio 2.5)
  (30000-tick warmup, 36000-tick window).

`mindustry.schematics.early.core` and `mindustry.schematics.midlate.core` (core setups, extending `LogisticsTest`):

- `V1CoreSetupTests`: "V1 Core Setup": a core shard ringed by 16 underflow gates; all 20 inputs take a full belt, alone
  and together: 240 items/s, 4000 per item.
- `V2CoreSetupTests`: "V2 Core Setup": a core foundation with 10 linked containers, 36 gates and corner junction pairs;
  all 40 inputs take a full belt: 480 items/s, 12000 per item.
- `V3CoreSetupTests`: "V3 Core Setup": a core foundation with 8 linked vaults, 44 gates and pinwheel junction runs;
  every input alone takes a full belt, but with all 48 fed, 12 corner inputs sharing a junction run take 9.7-11.8/s:
  566.7 of 576 items/s (accepted in the design, `// @accepted`), 17000 per item.
- `V4CoreSetupTests`: "V4 Core Setup": a core nucleus with 8 vaults and 2 containers, 48 gates and two junction columns;
  with all 52 fed, 14 inputs take 9.3-11.8/s: 611.6 of 624 items/s (accepted), 21600 per item.

`mindustry.schematics.midlate.util` (item buffers, extending `LogisticsTest`):

- `BufferedCheckpointTests`, `BufferedCheckpoint2x2Tests`, `BufferedCheckpoint3x2Tests`, `BufferedCheckpoint4x2Tests`:
  1, 4, 6 and 8 containers fed through underflow gates and junctions, balanced by unloaders between them and emptied by
  2, 4, 6 and 8 unloaders on the right: 22, 44, 66 and 88 items/s with every input fed, 300 per item per container, and
  every input alone reaches the outputs. The grids need inputs into the right column (top and bottom):
  `leftInputsAloneFallShort` pins that left inputs alone reach only 68%, 90% and 93% of the output.

`mindustry.schematics.training`: the training schematics (`resources/training/`), usable only on one map. First the
designs for one place on one map, simulated on their scanned ground (`DesignTest.terrainArgs`, from the source at the
same path in `generator/test/resources/training/`):

- `AirblastDrill05xTriadAreaCoalTests`: "Airblast Drill 05x (Triad area, coal)", the player's Triad mining camp (four
  airblast drills into one mass driver, kept) with its coal patch mined by an airblast and a laser drill, each boosted
  by a water extractor, into a second mass driver. The scan holds neither the power grid nor the drivers' receivers, so
  as stored nothing runs (accepted). A variant with a power source on the grid and a core in place of each driver runs
  every drill and extractor full, at 100% of the boosted rates: 10.6 coal/s, and copper and lead at 32.98 of the
  existing driver's 36 items/s, so the coal needs the second driver.
- `AirblastDrill23xTriadAreaTests`: "Airblast Drill 23x (Triad area)", a whole 65x65 scan around the same nucleus: 23
  airblast, 18 laser and 12 pneumatic drills on every reachable patch and the sand around both lakes, each boosted with
  water (35 extractors, 17 lake pumps; airblasts on basalt get two extractors), carried by 8 mass drivers to 3 receivers
  on a ring of 5 vaults. About 221 items/s of copper, lead, sand, coal, titanium, thorium and scrap reach the core, each
  at its theoretical rate (copper and sand fill the core during the window; what it then destroys counts as delivered).
  109 large solar panels make 10464 power/s for the 9993 used, at full satisfaction. Also checks the lint and the
  simulated blocking it was fixed for.
- `TriadBatteryTests`: "Triad Battery", the separator battery on the player's Triad ground (accepted): fires at 63-93% of
  each turret's most with targets; overflow gates to incinerators keep the separators working at rest, the full turrets
  holding their ammo in reserve.
- `Disassembler04xTriadAreaTests`: "Disassembler 04x (Triad area)", the player's solar-powered Triad base with 39 RTGs added
  for night power: scrap from the core goes by mass driver to a receiver that feeds 4 disassemblers and 4 melters directly;
  their thorium runs down a spine of underflow gates to the RTG rows, the other results leave by a mass driver of their own to a receiver beside the core vaults
  (a shared one that paused stopped the disassemblers: `Separator.shouldConsume`) and the leftover thorium goes back to the
  core. Checks the chain and the RTGs at 100%, that the RTGs alone cover what the main grid needs at full speed, and that a
  stuck west driver no longer matters.
- `LaserDrill03xCopperPatchTests`: "Laser Drill 03x (copper patch)": water-boosted drills for one real copper patch (16
  copper and 5 coal tiles, walls and a darksand-water shore rebuilt with `// @ore`, `// @oreTiles` and `// @terrain`),
  no airblast drills: 3 laser drills cover 14 copper tiles, none with more coal than copper under it (`copperOnly`); 3
  mechanical pumps on the deep water past the shore (31.5 of 14.4 water/s needed; the surplus tops the tanks off in a
  minute, two pumps take four, `drillsTopOff`) feed the top drill by conduit and the other two through a bridge-conduit
  end over the collector. 6.516 copper/s into 1 void, 198 power/s, every drill at 100%, in 17x8 (3600-tick warmup,
  36000-tick window).
- `LaserDrill04xLeadPatchTests`: "Laser Drill 04x (lead patch)": drills for one real lead patch (28 ore tiles from a
  screenshot, given to the simulator with `--ore-tiles` from the design's `// @oreTiles`), no airblast drills: 4 laser
  and 2 pneumatic drills cover 26 tiles, the most any drill packing reaches there. 4.485 lead/s into 1 void through two
  titanium-conveyor collectors, 264 power/s through one power node, every drill at 100%, in 9x12 (3600-tick warmup,
  36000-tick window).
- `LaserDrill10xStainedMountainsTests`: "Laser Drill 10x (Stained Mountains)", a scanned area with the player's base
  kept: 10 water-boosted laser drills on two lead veins on their own grid (2 steam and 2 combustion generators, 780
  power/s for the 660 used), which underflow gates fill first from boosted pneumatic drills on the coal patch. 30.78
  lead/s into the core, 100% of the theoretical; the generators burn all the coal. The base's idle air factories and
  short generators are accepted.
- `LaserDrill23xTriadAreaTests`: "Laser Drill 23x (Triad area)", a scanned area with the player's blocks kept: 20 new laser
  and 3 pneumatic drills, one output per patch, powered by 4 thorium reactors fed through underflow gates and cooled by one
  cryofluid mixer through liquid routers. Three grids: the reactor grid passes its surplus through battery-diode-battery
  links to the drill grid and to the cryofluid grid (mixer, extractors, the titanium drill feeding it, a large battery), so
  nothing can drain the cooling. Checks every new unit at 100%, the reactors full and cooled, and each patch's output.
- `LaserDrill27xTriadCoreTests`: "Laser Drill 27x (Triad core)", a design for a scanned area (`// @terrain`, `// @core`,
  `// @derelict`): 27 laser and 20 pneumatic drills over every minable ore tile but three, delivering copper, lead, sand,
  coal, titanium and scrap into the nucleus on the ground through seven lines (bridges, phase conveyors, titanium
  conveyors). 20 large solar panels make 1920 power/s for the 1854 used, on one graph at full satisfaction; every drill runs
  full, 99.9% of the theoretical output.
- `PhaseWeaver01xTriadNorthTests`: "Phase Weaver 01x (Triad north)", the player's northern Triad area with a phase weaver and a
  silicon smelter at full speed: water-boosted thorium and coal drills, a mass driver lifting the lake's idle sand and coal to a
  receiver beside both crafters, outputs and spare items toward the core through the area's mass driver, the crafters on their
  own diode-fed grid and three RTGs for the night. Checks the crafters at 100% (0.5 phase fabric/s, 1.5 silicon/s), the reactors
  still full and cooled, and that the reactors and RTGs cover the night.
- `SiliconFeed06xStainedMountainsTests`: "Silicon Feed 06x (Stained Mountains)", laser drills feeding the player's
  6-smelter plant (kept): the free darksand supports two sand drills, 3.21 of the 18 sand/s the plant wants, so it
  makes 1.6 silicon/s (accepted), the smelters starve of sand and the coal drills stand blocked on their surplus.

Then two generated designs without a scanned ground, kept as training material (moved from `designs/mid-late/single/`;
their tests still check the `Mid-late game` tag):

- `SiliconSmelter07xFaceMeterTests`: "Silicon Smelter 07x (face meter)": the mid-late 07x plus a large logic display and a
  logic processor that sums the smelters' progress and draws a happy face while the rate stays within 1.5/s of 10.5/s
  (the faces are checked in game: drawing is skipped headless). The meter costs the production nothing.
- `SeparatorTurretBatteryTests`: "Separator Turret Battery", a turret design (accepted): a melter and three separators feed a
  salvo, scatter, ripple and fuse with their own metal each, cryofluid-cooled. Measured with targets (`--targets`): 53-89%
  of each turret's most, since three separators make about 5 items/s; at rest, with no overflow, the full turrets stall the
  separators and the melter (pinned).

Then the schematics stored as provided (moved from the simulator module; they extend `DesignTest`, which has the same
helpers as the simulator's `SimulatorTest`, plus `incinerated` and `warns`):

- `Graphite12xUnlinkedEndsTests`: "Graphite 12x (unlinked ends)" as provided, an earlier 12-press design whose 8 bridge
  ends were stored without a link (in game they get re-linked by build order, `ItemBridgeBuild.playerPlaced`). The
  simulation never re-links: 8 graphite/s, and a "has no link" warning for each end.
- `Silicon8PackTests`: "silicon 8pack" as provided (eight silicon smelters with their own sources, void and power
  source), with a 3600-tick warmup: 11.05 silicon/s of a possible 12, limited by its single coal line (about 11.05
  items/s); sand comes down two lines.
- `T5ReconstructorsTests`: "T5 Reconstructors" as provided (renamed from "Tom test"), a T5 unit line (dagger payload
  source through all four reconstructors, 19 cryofluid mixers, 5 RTGs, a vault and a container with 26 unloaders, an
  overdrive). It has no item sources, so nothing runs: the reconstructors, mixers and RTGs starve, the power source
  alone powers it (477/s), the water stops once the mixers are full, the overdrive stays at 1.5x without phase fabric,
  and there is no output.
  "T5 Reconstructors (with sources)" adds a sending mass driver in the empty corner, fed by 11 item sources (weighted to
  titanium, silicon and plastanium) and linked to the design's receiver: the whole line runs (overdrive at 2.25x),
  limited by one mass driver's ~36 items/s and by cryofluid (the design's single water source leaves the mixers short of
  water), with the surplus burned by its incinerator. `throughput.units` shows a payload router sending part of the
  scepters to a payload void, so reigns come out slower than scepters (about one every 300-400 s).
  "T5 Reconstructors (fixed)" adds the fewest inputs that keep every block from waiting, with the output side unchanged:
  sources next to the multiplicative, exponential and tetrative reconstructors, one titanium source at a bottom mixer
  (the unloaders spread it and the design's own water source then supplies all 19 mixers), and a sending mass driver for
  what only the vault reaches (graphite, phase fabric), powered by one solar panel so it ships about 2.5 items/s of the
  1.8 used. At steady state (270000-tick warmup) no block starves, the mixers and the exponential reconstructor run
  full, 0.55 reigns/min come out, and only 0.27 graphite and 0.41 phase fabric per second overflow into the incinerator.
- `T5FeederTests`: regression tests on the "T5 Feeder (no void)", "T5 Feeder" and "T5 Feeder (fixed)" designs, including
  detection of the pyratite jam and the inspection of the bridge end at (13, 5). Expected values use default settings
  with tolerances of about 5%. Simulator bugs found on these designs have regression tests here that fail without their
  fix (neighbor order, clock reset, overdrive timing in both update orders, power void JSON, power precision, stall
  classification, warning wording and noise). Add one for each new bug. If a core change shifts a number on purpose,
  check it in game, then update the expected value.
