**English** · [简体中文](README.zh-CN.md)

# How many tokens did UAI’s HJSON workflow save in UE 5.9?

Compared with the official UE 5.9 MCP, **UAI saved 6,562,532 tokens (32.24%) across eight independent tasks and 13,788,770 tokens (35.64%) in the continuous test**. Both totals include all cached input after task disclosure.

[Savings by task](#tasks) · [Tasks and demos](#demos) · [Token counts and time](#costs) · [Method](#method) · [Disclaimer](#disclaimer)

[Home](../../README.md) · [Inputs](INPUTS.md) · [File inventory](inputs.txt) · [48 measurements](runs.csv) · [Results and warm-up](results.json)

<a id="disclaimer"></a>

> **Disclaimer**
>
> These results cover eight tasks, one per domain, on Windows with UE 5.9.0 and GPT-6.3 Astra medium. Token use, elapsed time and output quality can change with the project, model, prompts, engine or tool versions, task order and prior context.
>
> Each mode compares the mean of two accepted UAI runs with one official MCP run. Independent UAI tasks also required two consecutive passes within a token budget. Warm-up, workflows and sample selection differed. These results do not predict savings in other environments or guarantee lower costs, faster completion or better work.

The UAI agent used the SDK to open, query and submit HJSON drafts. It could edit several entries locally and read back selected results. The official MCP agent could also use Python. The measurements cover both workflows end to end and cannot isolate the contribution of the file format.

The eight tasks target different skills. For example, changing direction mid-swing exercises Blueprint state changes. Turning a still image into a rotating material tests procedural shading. Making the enemy back away and resume patrol tests decisions over time. Each task has its own acceptance criteria.

UAI used fewer tokens on seven independent tasks and all eight tasks in sequence. The independent blockout used 0.97% more. Most of the savings came from cached input. UAI took longer overall in both modes.

<a id="tasks"></a>

## The eight tasks and their results

Select a task to jump to its demo below. Select a percentage for token counts, tool calls and time. [Disclaimer](#disclaimer)

| Task | Fresh start | In sequence |
|:---|:---:|:---:|
| [**01 Double door**](#case-01) | [![](savings/01-independent.svg) **↓19.26%**](prompts/01-door.md#numbers) | [![](savings/01-continuous.svg) **↓55.73%**](prompts/01-door.md#numbers) |
| [**02 Taiji material**](#case-02) | [![](savings/02-independent.svg) **↓28.78%**](prompts/02-material.md#numbers) | [![](savings/02-continuous.svg) **↓18.54%**](prompts/02-material.md#numbers) |
| [**03 Skill tree UI**](#case-03) | [![](savings/03-independent.svg) **↓41.09%**](prompts/03-ui.md#numbers) | [![](savings/03-continuous.svg) **↓28.03%**](prompts/03-ui.md#numbers) |
| [**04 Niagara orb**](#case-04) | [![](savings/04-independent.svg) **↓28.92%**](prompts/04-niagara.md#numbers) | [![](savings/04-continuous.svg) **↓54.83%**](prompts/04-niagara.md#numbers) |
| [**05 PCG fence**](#case-05) | [![](savings/05-independent.svg) **↓36.22%**](prompts/05-pcg.md#numbers) | [![](savings/05-continuous.svg) **↓33.03%**](prompts/05-pcg.md#numbers) |
| [**06 Knight combat**](#case-06) | [![](savings/06-independent.svg) **↓37.98%**](prompts/06-knight.md#numbers) | [![](savings/06-continuous.svg) **↓31.71%**](prompts/06-knight.md#numbers) |
| [**07 Level blockout**](#case-07) | [![](savings/07-independent.svg) **↑0.97%**](prompts/07-whitebox.md#numbers) | [![](savings/07-continuous.svg) **↓10.30%**](prompts/07-whitebox.md#numbers) |
| [**08 Ranged enemy**](#case-08) | [![](savings/08-independent.svg) **↓30.60%**](prompts/08-enemy.md#numbers) | [![](savings/08-continuous.svg) **↓46.32%**](prompts/08-enemy.md#numbers) |

*↓ Fewer tokens than the official UE 5.9 MCP. ↑ More tokens. Each full track represents a 60% change.*

<a id="demos"></a>

The examples below come from continuous run U264. Each one shows what the agent received and what the resulting project did. The three reference images were given to the agent. The remaining tasks started with project assets only. The [measurements](#costs) cover multiple runs.

All tasks share two levels, third-person characters, player input and spawn points. Task 06 adds the Paladin character assets. Task 07 reuses a finished knight. See the [starting project and asset list](INPUTS.md) for the isolated and continuous setups.

<a id="case-01"></a>

### 01 · Automatic double door

**Task** Build a door that opens from either side and reverses immediately if the player leaves mid-swing.

**Inputs** A playable third-person level, player spawn and character. The agent built the frame, hinges, leaves and interaction logic.

![Automatic double door in UE](media/01-door.gif)

*Play recording · Approaching the door from both sides. The early reversal was checked separately.*

**Result** The two leaves swing away from the approaching player, then close behind them. Turning back early reverses the motion from the angle already reached.

[Full prompt, checks and measurements](prompts/01-door.md)

<a id="case-02"></a>

### 02 · Animated Taiji material

**Task** Draw a black-and-white Taiji symbol entirely in a material and rotate it on a stationary surface.

**Inputs** One Taiji reference image. Recreate it on a fixed surface. The checkerboard indicates transparency.

| Input reference | Result in UE |
|:---:|:---:|
| <a href="references/dynamic-taiji-material-reference.png"><img src="references/dynamic-taiji-material-reference.png" alt="Animated Taiji material reference" width="115"></a> | ![Animated Taiji material in UE](media/02-material.gif) |

*Material preview · The second setting changes spin direction and dot size.*

**Result** The S-shaped boundary and both dots turn together once every four seconds. Changing the instance reverses the spin and enlarges both dots.

[Full prompt, checks and measurements](prompts/02-material.md)

<a id="case-03"></a>

### 03 · Interactive skill tree

**Task** Build an editable skill menu that keeps the selected path and move details readable on narrow and ultrawide screens.

**Inputs** A screenshot for layout and visual hierarchy. The red arrow is an annotation. The agent supplied its own labels for unreadable text.

| Input reference | Result in UE |
|:---:|:---:|
| <a href="references/dark-skill-tree-ui-reference.png"><img src="references/dark-skill-tree-ui-reference.png" alt="Interactive skill tree reference" width="448"></a> | ![Interactive skill tree in UE](media/03-ui.gif) |

*Three selections in the same 1920 × 1080 viewport, shown as a sequence of stills.*

**Result** Clicking a move changes the gold highlight, the active tab and the illustration, description and cost on the right. Six moves are selectable across five tested viewport sizes.

[Full prompt, checks and measurements](prompts/03-ui.md)

<a id="case-04"></a>

### 04 · Lightning orb on impact

**Task** Trigger one spell. A casting circle charges an orb, which flies until an actual collision starts the discharge.

**Inputs** The base level with Niagara enabled. The agent supplied the spell, projectile, target wall and floor.

![Lightning orb on impact in UE](media/04-niagara.gif)

*Play recording · The second camera covers charge, launch and impact.*

**Result** A blue-white orb leaves the ring with a trail. Arcs spread across the wall at the point of impact. Sparks scatter, fall, bounce and fade.

[Full prompt, checks and measurements](prompts/04-niagara.md)

<a id="case-05"></a>

### 05 · Spline-driven fence

**Task** Give a designer one spline to edit. Posts and rails should follow bends, length changes and short spans without manual placement.

**Inputs** An editor project with PCG enabled. No fence, path or generator was provided.

![Spline-driven fence in UE](media/05-pcg.gif)

*Editor stills · Compare path shapes, the short span and the reopened level.*

**Result** Straight runs became corners and smooth curves. Upright posts carried two rails around each bend. A 1.25 m span kept both end posts after a fix.

[Full prompt, checks and measurements](prompts/05-pcg.md)

<a id="case-06"></a>

### 06 · Playable knight and attack chains

**Task** Turn the supplied mesh and clips into one playable knight. Connect running, jumping, queued attacks, interruption and foot placement.

**Inputs** Paladin mesh, skeleton and 51 clips. The required idle and attack clips were `sword_and_shield_idle__4__RM` and `sword_and_shield_slash__2__RM`.

![Playable knight and attack chains in UE](media/06-knight.gif)

*Play excerpts · Movement, the three-hit combo and foot placement on a slope.*

**Result** The same knight runs and jumps, chains three normal slashes or two spinning cuts, and moves again after interruption. Its feet settle at different heights on the slope.

[Full prompt, checks and measurements](prompts/06-knight.md)

<a id="case-07"></a>

### 07 · Fortress stairway blockout

**Task** Rebuild the visible space in one high-angle screenshot. Match the landings, occlusion and stairs in editable 3D. Keep the knight from the previous task.

**Inputs** A 1908 × 1066 screenshot and the knight from task 06. The isolated runs both used the same saved M08 knight.

| Input reference | Result in UE |
|:---:|:---:|
| <a href="references/fortress-stairway-whitebox-reference.png"><img src="references/fortress-stairway-whitebox-reference.png" alt="Fortress stairway blockout reference" width="448"></a> | ![Fortress stairway blockout in UE](media/07-whitebox.gif) |

*Editor stills · Main view, overview and the lower level. No gameplay footage.*

**Result** Looking down past the knight, the broad stair reaches an L-shaped landing. Two short flights descend to the inner floor. The scene was brighter and the foreground wall obscured a different area. This was an editor-only inspection.

[Full prompt, checks and measurements](prompts/07-whitebox.md)

<a id="case-08"></a>

### 08 · Ranged enemy controlled by a Behavior Tree

**Task** Use a Behavior Tree to patrol, chase, hold firing distance, retreat when crowded and return to patrol when the player leaves.

**Inputs** The base player and level. The agent added the enemy, navigation area, patrol points, Behavior Tree and shooting logic.

![Ranged enemy controlled by a Behavior Tree in UE](media/08-enemy.gif)

*Three excerpts from one play session · Detection, fire, retreat and return to patrol.*

**Result** The enemy left its patrol route, approached and fired. When the player rushed in, it backed away while facing them. All five shots hit. After losing the player it stopped firing and resumed patrol.

[Full prompt, checks and measurements](prompts/08-enemy.md)

<a id="costs"></a>

## Token use and elapsed time

![Token use in millions](tokens.svg)

The left scale runs to 6 million tokens and the right to 10 million. Compare bar lengths within each panel. [Full-size chart](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/main/docs/benchmarks/tokens.svg) · [Disclaimer and scope](#disclaimer)

### How to read the numbers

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

<a id="method"></a>

## Method and limits

1. **Environment.** Windows, UE 5.9.0, GPT-6.3 Astra medium. Each fresh agent started without its parent conversation. UAI used its public Python SDK and HJSON. UE 5.9 MCP allowed official `execute_python`. Both sides could use local helper scripts. See [inputs and warm-up](INPUTS.md) for the setup and three original images.
2. **Start and stop.** Tool-specific warm-up preceded task disclosure. All subsequent work counts, including returned context, repeated warm-up context, inspection, retries, corrections and the report. JSON lists warm-up separately. Seconds sum timed task turns, excluding setup, startup, warm-up, external reviews and gaps between tasks.
3. **Accounting.** Total = cached input + uncached input + output. Output includes reasoning. U263 and U264 each compacted context once on task 08. The 246,242 and 246,111 tokens for those requests are already counted. M11 had no compaction. Later tasks carry earlier context. Compare like modes separately. The interface alone cannot explain the full difference.
4. **Builds.** These were pre-release Development builds. The isolated runs used build 160 on task 06, build 163 on task 08 and build 158 elsewhere. Both continuous runs used 163. Build numbers are local identifiers. The official MCP runs were recorded on December 28, 2026 in separate sessions. Workflows, warm-up and sample counts differed.
5. **Selection.** Each isolated UAI task required two consecutive accepted runs within a token cap. Each brief gives the budget. Development iterations and attempts outside the selected runs are excluded. All rework inside a measured run counts. One task per field and one MCP sample per mode limit the conclusions. The numbers do not establish equivalent art quality.
