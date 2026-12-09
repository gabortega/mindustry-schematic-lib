# AGENTS.md: msch (compiled schematics)

The schematics to import in game: each `<name>.msch` with its `<name>.png` preview, compiled and simulated from the
source at the same relative path under `../sdf/` (`../sdf/AGENTS.md`). Read the root `../AGENTS.md` first.

## Layout

| Path | What it holds |
|---|---|
| `designs/<tier>/<category>/<name>.msch` | The designs. Tier: `early/` (no titanium or later material in the build cost) or `mid-late/`. Category by number of output types (`single/`, `double/`, ...), or for logistics designs (no production blocks) by purpose: `core/` (core setups), `util/` (item buffers). |
| `designs/<tier>/<category>/<name>.png` | Each design drawn like the game's schematic list preview, written by the generator next to the `.msch`. |
| `training/<name>.msch`, `.png` | The training schematics, flat (no tier or category). Designs for one place on one map (scanned ground: Triad, Stained Mountains, Archipelago, ore patches), generated and described like every design. Special-purpose schematics (bug reproductions, regressions, real-world cases such as the "T5 Feeder" and "T5 Reconstructors" variants), stored as provided or as fixed variants: no tier, no description. |

## What a schematic holds

The generator writes every `.msch` and its `.png`; never edit either by hand (root `../AGENTS.md`). Besides the blocks
compiled from the source, a design's `.msch` carries:

- **A description** with the numbers its simulation measured: `Minimum input: 21 sand/s, 10.5 coal/s`,
  `Expected output: ...`, `Liquids: ...` or `none`, `Power: 210 power/s` or `none` (or
  `Power: 1920 power/s generated, 1890 used` with its own generators). Logistics designs state `Intake:` (core setups)
  or `Throughput:` (item buffers) at their rate per input, and `Storage: <n> per item`.
- **Tags**, among them the tier (`Early game`, `Mid-late game`).

Designs are built in a sandbox: item sources, item voids and power sources mark where the inputs enter, where the
outputs leave and where power comes from. A `.msch` must be a real schematic: never an empty placeholder.

## Designs

What each design is and what its simulation measured. The `.msch` description is the reference for its numbers; the
notes below say how it is laid out. "Full, no waste" means every production block runs at 100% and nothing backs up.

### early/single

Early-game builds: no titanium or later material in the cost.

- **Graphite Press 06x**: six graphite presses fed by one coal bridge chain (3600-tick warmup): the full 4 graphite/s
  from 8 coal/s, no power, nothing short or backed up.
- **Graphite Press 08x**: as many presses as one coal line feeds (96.5%): two rows of four presses around two coal
  columns, fed by a split row above the presses. 5.33 graphite/s into 1 void, full, no waste, in 10x7 (30000-tick
  warmup: the small coal surplus fills buffers slowly).
- **Graphite Press 12x**: 12 graphite presses in two mirrored 5x9 columns, coal down the center, graphite from both
  columns sideways to one void on the ring. Full 8 graphite/s from 2 coal sources into 1 void (71% of a titanium
  conveyor), a 10x9 footprint (area 90, 84.4% used, endpoints on the ring excluded), 100% conversion, no warnings.
- **Graphite Press 16x**: as many presses as two coal lines feed (96.5% each, no press shared): "Graphite Press 12x"
  with a fourth press row. 10.67 graphite/s into 1 void, full, no waste, in 10x12 (30000-tick warmup).
- **Kiln 04x**: four kilns around one center column, collectors above and below joined into 1 void down the right side.
  8 metaglass/s, full, no waste, in 6x6 (sources in the rows next to the kilns).
- **Kiln 05x**: as many kilns as 1 lead and 1 sand line feed (90.5% of each); the bottom-left kiln slot is left empty
  and sand enters through it into the left column's bridge end, which passes the rest under the kilns to the right
  column (no splitter row); lead splits into both columns at a bridge end above. 10 metaglass/s into 1 void, full, no
  waste, in 9x7 (area 63, down from 9x8) (12000-tick warmup).
- **Kiln 06x**: six kilns in 3 columns with two shared center columns; one collector touches all six, and one kiln also
  touches a second collector, so the outputs run 11 and 1/s (both voids on the right) (first line filled).
  12 metaglass/s, full, no waste, in 9x6.
- **Kiln 08x**: two "Kiln 04x" input columns, 8 lead/s and 8 sand/s per line; a bottom kiln shared by both collectors
  fills the first output: 11 and 5/s, both voids on the left. 16 metaglass/s, full, no waste, in 11x6 (86% used).
- **Kiln 10x**: as many kilns as 2 lead and 2 sand lines feed at full speed (11 reached only 96%): two "Kiln 05x"
  cells, the upper one mirrored, around a shared middle row where each lead line ends and feeds one column of each
  cell; each sand line enters through its cell's empty slot. One upper kiln also touches the lower output, so the
  outputs run 11 and 9/s (voids on the right). 20 metaglass/s, full, no waste, in 9x13 (area 117, down from 15x8 = 120;
  ratio 1.44) (12000-tick warmup, 36000-tick window).
- **Pyratite Mixer 07x**: as many mixers as 1 lead and 1 sand line feed (95% each), with 1 coal line: exactly three
  inputs. Six mixers between four sorter columns (lead and sand alternate from below, coal from above); the seventh
  sits beside the last column's two sorters (sand and coal sideways) and takes lead from an end below it. Both
  collector rows meet at one end on the right. 5.25 pyratite/s into 1 void, 84 power/s, full, no waste, in 13x8
  (area 104, ratio 1.63) (60000-tick warmup, 36000-tick window).
- **Pyratite Mixer 14x**: as many mixers as 1 coal, 2 lead and 2 sand lines feed (95% each). Two mirrored strips of
  seven mixers around a shared middle row where the coal line ends at every column; each strip's outer column ends
  alternate lead and sand from its own lead and sand line, so every mixer gets all three items. Lead and sand enter on
  the top and bottom (grouping them cost an extra row). 10.5 pyratite/s into 1 void (95%), 168 power/s, full, no
  waste, in 15x15 (60000-tick warmup, 36000-tick window).
- **Silicon Smelter 04x**: four smelters around one sorter column (coal from below, sand from above); the second sand
  line (12 sand/s is over one line) comes up a sand-only column on the right. 6 silicon/s into 1 void on the left,
  full, no waste, in 7x6 (area 42, down from 6x8).
- **Silicon Smelter 06x**: six smelters in 3 columns with two shared center columns; one coal line split into both
  columns by a bridge end below the design (it was a sorter next to the source, which counted as two lines).
  9 silicon/s into 1 void (81% of a bridge line), full, no waste, in 9x7 (12000-tick warmup).
- **Silicon Smelter 07x**: as many smelters as 1 coal and 2 sand lines feed (95% of each); the bottom-right smelter
  slot is left empty: coal enters through it into the right column's bridge end, which passes the rest under the
  smelters to the left column, and the collectors come down through it to the void, so neither a splitter row below
  nor a collector column is needed; sand splits above. 10.5 silicon/s into 1 void, full, no waste, in 11x7 (area 77,
  down from 11x8) (12000-tick warmup, 36000-tick window).
- **Silicon Smelter 08x**: eight smelters in 4 columns, 3 input columns (the middle one sand only): 2 coal and 3 sand
  lines. 12 silicon/s, 10.5 and 1.5 into 2 voids on the left (first line filled), full, no waste, in 12x6.
- **Silicon Smelter 10x**: as many smelters as 2 coal and 3 sand lines feed at full speed (11 reached only 96%): five
  smelter columns between four input columns, coal split from below, sand from above (one line per outer column, the
  middle two share the third, which runs full). 15 silicon/s, 10.5 and 4.5 into 2 voids on the left, full, no waste,
  in 15x8 (30000-tick warmup, 36000-tick window).

### mid-late/single

Mid-late-game builds; most are the compact unloader versions of an early design with the same name.

- **Blast Mixer 07x**: seven blast mixers on the pyratite of seven pyratite mixers, which fill 1 lead and 1 sand line
  (95% each); 1 coal and 1 spore line. One row of pyratite mixers, each with a blast mixer stacked on it that takes its
  pyratite directly (1:1); gap columns of unconfigured unloaders balance the inputs between neighbours, and each line
  enters once from the top through a bridge down a gap column into an end. 5.25 blast compound/s into 1 void,
  252 power/s, every mixer at 100%, in 20x5 (area 100, ratio 4; down from 13x14 = 182) (12000-tick warmup,
  36000-tick window).
- **Kiln 05x**: as many kilns as 1 lead and 1 sand line feed (90.5% of each): the "Kiln 04x" cell plus a fifth kiln on
  its right fed by two unloaders from its neighbours. The fifth kiln fills only the middle of its column, so the
  collector rows meet at an end in the empty tile above it, with no collector column. 10 metaglass/s into 1 void,
  full, no waste, in 8x6 (area 48, down from 9x6) (12000-tick warmup, 36000-tick window).
- **Kiln 10x**: as many kilns as 2 lead and 2 sand lines feed at full speed (11 reached only 96%): two "Kiln 04x"
  cells, each with its own lead and sand line, and two kilns stacked between them fed by unloaders from both cells.
  20 metaglass/s, 9 (left) and 11 (right), full, no waste, in 15x6 (area 90, down from 15x8; ratio 2.5, kept because
  every layout within 2:1 needed far more area, 9x13 = 117) (12000-tick warmup, 36000-tick window).
- **Multi-Press 05x**: as many multi-presses as 3 coal lines feed (90.5% each); three presses side by side below and
  two above, offset so that each coal end (fed from the top, in the gaps beside the top presses) touches a bottom press
  and one or two top presses. One short conduit or router per press (5 water sources, 30 water/s, 540 power/s).
  20 graphite/s, 11 out the bottom and 9 out the top, full, no waste, in 10x8 (area 80, down from 11x8).
- **Phase Weaver 04x**: as many phase weavers as 2 sand lines feed (90.5% each), with 1 thorium line (72.4%). Four
  weavers in a 2x2 grid around a middle feed row and a central collector column, all inputs from below: each sand line
  bridges up over a bottom weaver into an end that feeds its side through an unconfigured sorter, thorium bridges up
  into the middle end, the output leaves at the top, and the sorters refuse phase (both sideways targets are ends).
  2 phase/s into 1 void, 1200 power/s, full, no waste, in 5x7 (area 35, ratio 1.4) (12000-tick warmup, 36000-tick
  window).
- **Silicon Crucible 09x**: silicon crucibles with pyratite made in the design (no pyratite source): 9 crucibles to 8
  mixers is the only ratio where every unit can run at 100% (48 silicon/s from 30 coal, 48 sand, 12 lead). Three
  columns of three crucibles with two columns of four mixers between them; 15 unconfigured unloaders in the gaps
  balance sand, coal, lead and pyratite between neighbours, so each line enters at one building. Coal from the top,
  sand from the top and both sides, lead from the bottom, 5 outputs on the bottom (4 x 10.67 + 5.33/s). Full
  48 silicon/s, full, no waste, in 17x14 (area 238, down from 27x21 = 567) (60000-tick warmup, 72000-tick window).
- **Silicon Smelter 06x**: six smelters in three columns; a sorter column on the left and a sand-only column on the
  right (sand from below passed up by sorters, an unloader on top handing coal across). One coal and two sand lines.
  9 silicon/s into 1 void, full, no waste, in 9x6 (area 54, down from 9x7).
- **Silicon Smelter 07x**: as many smelters as 1 coal and 2 sand lines feed (95% of each): "Silicon Smelter 06x" plus
  a seventh smelter fed by two unloaders; the collector rows meet at an end in the empty tile above it, with no
  collector column. 10.5 silicon/s into 1 void, full, no waste, in 11x6 (area 66, down from 12x6) (12000-tick warmup,
  36000-tick window).
- **Silicon Smelter 10x**: as many smelters as 2 coal and 3 sand lines feed at full speed (11 reached only 96%). Five
  smelter columns between four input columns: sorter, unloaders, sorter, sand-only with an unloader on top.
  15 silicon/s, 4.5 left and 10.5 right, full, no waste, in 15x6 (area 90, down from 15x8; ratio 2.5) (30000-tick
  warmup, 36000-tick window).

### early/core and mid-late/core

Core setups, measured with each input fed by one full titanium belt (12 items/s).

- **V1 Core Setup**: a core shard ringed by 16 underflow gates; all 20 inputs take a full belt, alone and together:
  240 items/s, 4000 per item.
- **V2 Core Setup**: a core foundation with 10 linked containers, 36 gates and corner junction pairs; all 40 inputs
  take a full belt: 480 items/s, 12000 per item.
- **V3 Core Setup**: a core foundation with 8 linked vaults, 44 gates and pinwheel junction runs; every input alone
  takes a full belt, but with all 48 fed, 12 corner inputs sharing a junction run take 9.7-11.8/s: 566.7 of
  576 items/s (accepted in the design, `// @accepted`), 17000 per item.
- **V4 Core Setup**: a core nucleus with 8 vaults and 2 containers, 48 gates and two junction columns; with all 52 fed,
  14 inputs take 9.3-11.8/s: 611.6 of 624 items/s (accepted), 21600 per item.

### mid-late/util

Item buffers, measured like the core setups.

- **Buffered checkpoint**, **(2x2)**, **(3x2)**, **(4x2)**: 1, 4, 6 and 8 containers fed through underflow gates and
  junctions, balanced by unloaders between them and emptied by 2, 4, 6 and 8 unloaders on the right: 22, 44, 66 and
  88 items/s with every input fed, 300 per item per container, and every input alone reaches the outputs. The grids
  need inputs into the right column (top and bottom): left inputs alone reach only 68%, 90% and 93% of the output.

### training

Designs for one place on one map, simulated on their scanned ground (from the source):

- **Airblast Drill 05x (Triad area, coal)**: a Triad mining camp (four airblast drills into one mass driver, kept) with
  its coal patch mined by an airblast and a laser drill, each boosted by a water extractor, into a second mass driver.
  The scan holds neither the power grid nor the drivers' receivers, so as stored nothing runs (accepted). With a power
  source on the grid and a core in place of each driver, every drill and extractor runs full, at 100% of the boosted
  rates: 10.6 coal/s, and copper and lead at 32.98 of the existing driver's 36 items/s, so the coal needs the second
  driver.
- **Airblast Drill 23x (Triad area)**: a whole 65x65 scan around the same nucleus: 23 airblast, 18 laser and 12
  pneumatic drills on every reachable patch and the sand around both lakes, each boosted with water (35 extractors,
  17 lake pumps; airblasts on basalt get two extractors), carried by 8 mass drivers to 3 receivers on a ring of 5
  vaults. About 221 items/s of copper, lead, sand, coal, titanium, thorium and scrap reach the core, each at its
  theoretical rate (copper and sand fill the core during the window; what it then destroys counts as delivered). 109
  large solar panels make 10464 power/s for the 9993 used, at full satisfaction.
- **Triad Battery**: a separator battery on Triad ground (accepted): fires at 63-93% of each turret's most with
  targets; overflow gates to incinerators keep the separators working at rest, the full turrets holding their ammo in
  reserve.
- **Disassembler 04x (Triad area)**: a solar-powered Triad base with 39 RTGs added for night power: scrap from the core
  goes by mass driver to a receiver that feeds 4 disassemblers and 4 melters directly; their thorium runs down a spine
  of underflow gates to the RTG rows, the other results leave by a mass driver of their own to a receiver beside the
  core vaults (a shared one that paused stopped the disassemblers: `Separator.shouldConsume`) and the leftover thorium
  goes back to the core. The chain and the RTGs run at 100%, and the RTGs alone cover what the main grid needs at full
  speed.
- **Laser Drill 03x (copper patch)**: water-boosted drills for one real copper patch (16 copper and 5 coal tiles, walls
  and a darksand-water shore rebuilt with `// @ore`, `// @oreTiles` and `// @terrain`), no airblast drills: 3 laser
  drills cover 14 copper tiles, none with more coal than copper under it; 3 mechanical pumps on the deep water past the
  shore (31.5 of 14.4 water/s needed; the surplus tops the tanks off in a minute, two pumps take four) feed the top
  drill by conduit and the other two through a bridge-conduit end over the collector. 6.516 copper/s into 1 void,
  198 power/s, every drill at 100%, in 17x8 (3600-tick warmup, 36000-tick window).
- **Laser Drill 04x (lead patch)**: drills for one real lead patch (28 ore tiles from a screenshot, in the design's
  `// @oreTiles`), no airblast drills: 4 laser and 2 pneumatic drills cover 26 tiles, the most any drill packing
  reaches there. 4.485 lead/s into 1 void through two titanium-conveyor collectors, 264 power/s through one power node,
  every drill at 100%, in 9x12 (3600-tick warmup, 36000-tick window).
- **Laser Drill 10x (Stained Mountains)**: a scanned area with an existing base kept: 10 water-boosted laser drills on
  two lead veins on their own grid (2 steam and 2 combustion generators, 780 power/s for the 660 used), which underflow
  gates fill first from boosted pneumatic drills on the coal patch. 30.78 lead/s into the core, 100% of the
  theoretical; the generators burn all the coal. The base's idle air factories and short generators are accepted.
- **Laser Drill 23x (Triad area)**: a scanned area with its existing blocks kept: 20 new laser and 3 pneumatic drills,
  one output per patch, powered by 4 thorium reactors fed through underflow gates and cooled by one cryofluid mixer
  through liquid routers. Three grids: the reactor grid passes its surplus through battery-diode-battery links to the
  drill grid and to the cryofluid grid (mixer, extractors, the titanium drill feeding it, a large battery), so nothing
  can drain the cooling. Every new unit runs at 100%, the reactors full and cooled.
- **Laser Drill 27x (Triad core)**: a design for a scanned area (`// @terrain`, `// @core`, `// @derelict`): 27 laser
  and 20 pneumatic drills over every minable ore tile but three, delivering copper, lead, sand, coal, titanium and
  scrap into the nucleus on the ground through seven lines (bridges, phase conveyors, titanium conveyors). 20 large
  solar panels make 1920 power/s for the 1854 used, on one graph at full satisfaction; every drill runs full, 99.9% of
  the theoretical output.
- **Phase Weaver 01x (Triad north)**: the northern Triad area with a phase weaver and a silicon smelter at full speed:
  water-boosted thorium and coal drills, a mass driver lifting the lake's idle sand and coal to a receiver beside both
  crafters, outputs and spare items toward the core through the area's mass driver, the crafters on their own
  diode-fed grid and three RTGs for the night. The crafters run at 100% (0.5 phase fabric/s, 1.5 silicon/s), the
  reactors stay full and cooled, and the reactors and RTGs cover the night.
- **Silicon Feed 06x (Stained Mountains)**: laser drills feeding an existing 6-smelter plant (kept): the free darksand
  supports two sand drills, 3.21 of the 18 sand/s the plant wants, so it makes 1.6 silicon/s (accepted), the smelters
  starve of sand and the coal drills stand blocked on their surplus.

Two generated designs without a scanned ground, kept as training material (they still carry the `Mid-late game` tag):

- **Silicon Smelter 07x (face meter)**: the mid-late 07x plus a large logic display and a logic processor that sums the
  smelters' progress and draws a happy face while the rate stays within 1.5/s of 10.5/s (the faces show in game only:
  drawing is skipped headless). The meter costs the production nothing.
- **Separator Turret Battery**: a turret design (accepted): a melter and three separators feed a salvo, scatter, ripple
  and fuse with their own metal each, cryofluid-cooled. Measured with targets: 53-89% of each turret's most, since three
  separators make about 5 items/s; at rest, with no overflow, the full turrets stall the separators and the melter.

Schematics stored as provided:

- **Graphite 12x (unlinked ends)**: an earlier 12-press design whose 8 bridge ends were stored without a link (in game
  they get re-linked by build order, `ItemBridgeBuild.playerPlaced`). A simulation never re-links: 8 graphite/s, and a
  "has no link" warning for each end.
- **T5 Reconstructors**: a T5 unit line (dagger payload source through all four reconstructors, 19 cryofluid mixers,
  5 RTGs, a vault and a container with 26 unloaders, an overdrive). It has no item sources, so nothing runs: the
  reconstructors, mixers and RTGs starve, the power source alone powers it (477/s), the water stops once the mixers are
  full, the overdrive stays at 1.5x without phase fabric, and there is no output.
  - **T5 Reconstructors (with sources)** adds a sending mass driver in the empty corner, fed by 11 item sources
    (weighted to titanium, silicon and plastanium) and linked to the design's receiver: the whole line runs (overdrive
    at 2.25x), limited by one mass driver's ~36 items/s and by cryofluid (the design's single water source leaves the
    mixers short of water), with the surplus burned by its incinerator. A payload router sends part of the scepters to
    a payload void, so reigns come out slower than scepters (about one every 300-400 s).
  - **T5 Reconstructors (fixed)** adds the fewest inputs that keep every block from waiting, with the output side
    unchanged: sources next to the multiplicative, exponential and tetrative reconstructors, one titanium source at a
    bottom mixer (the unloaders spread it and the design's own water source then supplies all 19 mixers), and a sending
    mass driver for what only the vault reaches (graphite, phase fabric), powered by one solar panel so it ships about
    2.5 items/s of the 1.8 used. At steady state (270000-tick warmup) no block starves, the mixers and the exponential
    reconstructor run full, 0.55 reigns/min come out, and only 0.27 graphite and 0.41 phase fabric per second overflow
    into the incinerator.
- **T5 Feeder (no void)**, **T5 Feeder**, **T5 Feeder (fixed)**: a real-world feeder layout and its variants, kept as
  regression cases; the stored layout has a pyratite jam and a bridge end at (13, 5) worth inspecting.
