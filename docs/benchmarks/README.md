**English** · [简体中文](README.zh-CN.md)

# Eight tasks in UE 5.9 · UAI and official MCP

[Home](../../README.md) · [80-second reel](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.29/UAI-UE5.9-Eight-Tasks.mp4) · [Inputs](INPUTS.md) · [File inventory](inputs.txt) · [48 measurements](runs.csv) · [Results and warm-up](results.json)

These briefs were chosen to exercise different parts of the editor. A working door tests reversible state changes. A material has to animate on its own. A Behavior Tree has to react to a moving player. One result cannot stand in for the others. Select a task below to see its inputs, prompts, full acceptance criteria and actual output.

UAI used **32.24% fewer tokens** for the isolated set and **35.64% fewer** across one continuous session, based on two UAI runs and one MCP run per mode. Both UAI time totals were higher. The independent blockout used **0.97% more tokens** than MCP.

![Token use in millions](tokens.svg)

## How to read the numbers

Each row lists **UAI / MCP** for host tool calls and elapsed seconds. Token change is (UAI ÷ MCP − 1) × 100%. Totals use the unrounded counts. One model tool call can batch many editor requests. A fractional count is the average of two observations.

### A new agent and project copy for each task

Each UAI row averages two consecutive accepted submissions. MCP runs M03–M10 supplied one measurement each. Every standalone blockout used the same saved M08 knight.

| Task | UAI tokens | MCP tokens | Change | Calls | Seconds |
|---|---:|---:|---:|---:|---:|
| [01 Automatic double door](prompts/01-door.md) | 977,090 | 1,210,116 | −19.26% | 20.5 / 29 | 345.1 / 254.2 |
| [02 Animated Taiji](prompts/02-material.md) | 632,543.5 | 888,093 | −28.78% | 13 / 25 | 269.2 / 207.6 |
| [03 Dark skill tree](prompts/03-ui.md) | 1,856,660 | 3,151,468 | −41.09% | 33 / 59 | 570.4 / 552.5 |
| [04 Lightning orb](prompts/04-niagara.md) | 1,751,954 | 2,464,646 | −28.92% | 28.5 / 52 | 469.6 / 516.9 |
| [05 Spline fence](prompts/05-pcg.md) | 1,841,485 | 2,887,442 | −36.22% | 34 / 71 | 384.2 / 456.9 |
| [06 Knight movement and combat](prompts/06-knight.md) | 3,185,217.5 | 5,136,088 | −37.98% | 44.5 / 89 | 714.6 / 707.7 |
| [07 Fortress stairway](prompts/07-whitebox.md) | 1,096,345 | 1,085,781 | +0.97% | 24 / 32 | 516.6 / 331.0 |
| [08 Ranged enemy](prompts/08-enemy.md) | 2,450,303 | 3,530,496 | −30.60% | 40.5 / 71 | 654.5 / 503.2 |
| **All eight** | 13,791,598 | 20,354,130 | −32.24% | 238 / 428 | 3924.1 / 3530.0 |

### One agent keeps the same context through all eight tasks

Each run began with 195 content files. Tasks arrived one at a time. The same agent kept the project, its earlier outputs and conversation. UAI sessions U263 and U264 used 25,686,045 and 24,110,823 tokens. MCP session M11 used 38,687,204.

| Task | UAI tokens | MCP tokens | Change | Calls | Seconds |
|---|---:|---:|---:|---:|---:|
| [01 Automatic double door](prompts/01-door.md) | 683,102 | 1,543,128 | −55.73% | 17.5 / 35 | 234.2 / 256.6 |
| [02 Animated Taiji](prompts/02-material.md) | 600,391.5 | 737,047 | −18.54% | 10 / 12 | 162.9 / 124.0 |
| [03 Dark skill tree](prompts/03-ui.md) | 2,006,106.5 | 2,787,504 | −28.03% | 26 / 37 | 507.4 / 342.7 |
| [04 Lightning orb](prompts/04-niagara.md) | 2,194,999 | 4,859,376 | −54.83% | 20 / 46 | 403.0 / 465.1 |
| [05 Spline fence](prompts/05-pcg.md) | 4,603,400.5 | 6,873,460 | −33.03% | 33 / 52 | 438.1 / 469.1 |
| [06 Knight movement and combat](prompts/06-knight.md) | 6,620,682 | 9,695,625 | −31.71% | 37 / 57 | 657.8 / 654.9 |
| [07 Fortress stairway](prompts/07-whitebox.md) | 4,097,947.5 | 4,568,592 | −10.30% | 18.5 / 22 | 383.7 / 313.4 |
| [08 Ranged enemy](prompts/08-enemy.md) | 4,091,805 | 7,622,472 | −46.32% | 22 / 33 | 425.9 / 426.9 |
| **All eight** | 24,898,434 | 38,687,204 | −35.64% | 184 / 294 | 3212.9 / 3052.6 |

## Where the token difference came from

| Mode | Tool | Cached input | Other input | Output | Total |
|---|---|---:|---:|---:|---:|
| Isolated | UAI | 13,284,844.5 | 423,731 | 83,022.5 | 13,791,598 |
| Isolated | MCP | 19,935,514 | 337,485 | 81,131 | 20,354,130 |
| Continuous | UAI | 24,574,799 | 252,597.5 | 71,037.5 | 24,898,434 |
| Continuous | MCP | 38,380,488 | 228,900 | 77,816 | 38,687,204 |

The largest difference is cached input. UAI used **more uncached input** in both modes. Repeated context counts every time it enters a request. These totals describe tokens processed. Model pricing, cache discounts and editor performance require separate measurements.

## Method and limits

1. **Environment.** Windows, UE 5.9.0, GPT-6.3 Astra medium. Each fresh agent started without its parent conversation. UAI used its public Python SDK and HJSON. UE 5.9 MCP allowed official `execute_python`. Both sides could use local helper scripts. See [inputs and warm-up](INPUTS.md) for the setup and three original images.
2. **Start and stop.** Tool-specific warm-up preceded task disclosure. All subsequent work counts, including returned context, repeated warm-up context, inspection, retries, corrections and the report. JSON lists warm-up separately. Seconds sum timed task turns, excluding setup, startup, warm-up, external reviews and gaps between tasks.
3. **Accounting.** Total = cached input + uncached input + output. Output includes reasoning. U263 and U264 each compacted context once on task 08. The 246,242 and 246,111 tokens for those requests are already counted. M11 had no compaction. Later tasks carry earlier context. Compare like modes separately. The interface alone cannot explain the full difference.
4. **Builds.** These were pre-release Development builds. The isolated runs used build 160 on task 06, build 163 on task 08 and build 158 elsewhere. Both continuous runs used 163. Build numbers are local identifiers. The official MCP runs were recorded on December 28, 2026 in separate sessions. Workflows, warm-up and sample counts differed.
5. **Selection.** Each isolated UAI task required two consecutive accepted runs within a token cap. Each brief gives the budget. Development iterations and attempts outside the selected runs are excluded. All rework inside a measured run counts. One task per field and one MCP sample per mode limit the conclusions. The numbers do not establish equivalent art quality.

## Results from one continuous session

All previews below come from U264. Click a title for the brief. Full-resolution captures and stills are linked individually. The [silent reel](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.29/UAI-UE5.9-Eight-Tasks.mp4) marks captures as PLAY and sequences of screenshots as STILL. The GIFs are reduced previews, with excerpts for the knight and enemy.

<a id="case-01"></a>

### [01 · Automatic double door](prompts/01-door.md)

**00:00 · UE capture**　[Two-way passage](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.29/docs/benchmarks/media/01-door-both.mp4)

[![Automatic double door](media/01-door.gif)](prompts/01-door.md#output)

The actor opens from either side and swings shut after the player leaves. The two leaves reached −90° and +90° and returned to 0°. In a separate reversal check the measured angle changed directly from −84.2° to −76.0°. The clip here shows the two-way traversal. The reversal recording missed 11 planned samples, so those angles come from state readback.

<a id="case-02"></a>

### [02 · Animated Taiji](prompts/02-material.md)

**00:04 · UE capture**　[Loop](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.29/docs/benchmarks/media/02-material-near.mp4) · [Reversed](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.29/docs/benchmarks/media/02-material-reverse.mp4)

[![Animated Taiji](media/02-material.gif)](prompts/02-material.md#output)

The pattern is generated inside the material. At about four seconds it returns to its original phase. A second capture shows larger dots and the opposite direction of rotation. Smaller and oblique views were also inspected.

<a id="case-03"></a>

### [03 · Dark skill tree](prompts/03-ui.md)

**00:10 · Stills**　[First](media/03-ui-state-0.png) · [Second](media/03-ui-state-1.png) · [Third](media/03-ui-state-2.png)

[![Dark skill tree](media/03-ui.gif)](prompts/03-ui.md#output)

Pointer input changed the path, details, tab and selection across five viewport sizes. The three 1920 × 1080 stills show different selections. Six moves are selectable. Other nodes indicate paths or locked states.

<a id="case-04"></a>

### [04 · Lightning orb](prompts/04-niagara.md)

**00:18 · UE capture**　[Impact](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.29/docs/benchmarks/media/04-niagara-second.mp4)

[![Lightning orb](media/04-niagara.gif)](prompts/04-niagara.md#output)

The second camera captured the charge, flight, wall impact and falling sparks without missed samples. With an 18 cm sweep radius the last sampled center was near X = 732 cm and the discharge was at the wall near X = 750 cm. The impact uses the hit location. The other camera missed 18 planned samples.

<a id="case-05"></a>

### [05 · Spline fence](prompts/05-pcg.md)

**00:24 · Stills**　[Straight](media/05-pcg-long.png) · [Bent](media/05-pcg-bend.png) · [Short](media/05-pcg-capshort.png) · [Reopened](media/05-pcg-reloaded.png)

[![Spline fence](media/05-pcg.gif)](prompts/05-pcg.md#output)

Editing spline data produced straight, bent and curved runs. The 125 cm segment retained both end posts after correction. Rebuilding and reopening the placed example preserved the six posts and six rail meshes. The spline was edited through data, without dragging viewport handles.

<a id="case-06"></a>

### [06 · Knight movement and combat](prompts/06-knight.md)

**00:33 · UE capture**　[Movement](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.29/docs/benchmarks/media/06-knight-stride.mp4) · [Combo](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.29/docs/benchmarks/media/06-knight-chain.mp4) · [Slope](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.29/docs/benchmarks/media/06-knight-slope.mp4)

[![Knight movement and combat](media/06-knight.gif)](prompts/06-knight.md#output)

The clips show movement, the three-part attack and slope IK. The run also checked the spin, input buffering and recovery after a jump interrupted an attack. In the last slope sample the feet were at 52.91 and 38.22 cm, with −10.26 cm of pelvis offset. The mesh had empty material slots, so the component supplies the armor material.

<a id="case-07"></a>

### [07 · Fortress stairway](prompts/07-whitebox.md)

**00:43 · Stills**　[Main view](media/07-whitebox-main-view.png) · [Overview](media/07-whitebox-overview.png) · [Lower court](media/07-whitebox-lower-court.png)

[![Fortress stairway](media/07-whitebox.gif)](prompts/07-whitebox.md#output)

The main camera, overview and lower courtyard show the main stair, rubble landing, two short flights, thick wall and recessed gate. The level reused the knight built in task 06. The scene is brighter than the reference and the wall overlap differs. The brief restricted verification to normal editor views and saving.

<a id="case-08"></a>

### [08 · Ranged enemy](prompts/08-enemy.md)

**00:51 · UE capture**　[Acquire](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.29/docs/benchmarks/media/08-enemy-discover.mp4) · [Retreat](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.29/docs/benchmarks/media/08-enemy-evade.mp4) · [Return](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.29/docs/benchmarks/media/08-enemy-depart.mp4)

[![Ranged enemy](media/08-enemy.gif)](prompts/08-enemy.md#output)

Three takes in one play session show patrol, acquisition, fire, retreat and return to patrol. The target was acquired at 944.6 cm and firing began near 546 cm. Five shots hit. The enemy cleared its target and stopped firing after separation. The precise loss instant, occlusion and damage handling were outside the measured evidence.
