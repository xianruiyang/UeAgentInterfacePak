**English** · [简体中文](README.zh-CN.md)

# ![UAI · HJSON for Unreal Engine](docs/images/uai.svg)

<p align="center">
  <a href="https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.31/UAI-UE5.9.0-Win64-Source.zip"><strong>Download for UE&nbsp;5.9</strong></a>　<a href="docs/INSTALL.md">Install</a>　<a href="#playtesting">PIE playtest</a>　<a href="#animation">Skeletal animation</a>　<a href="#by-task">8 tasks</a>　<a href="docs/releases/2026-12-31.md">Release&nbsp;notes</a>
</p>

AI agents use [one HJSON workflow](#workflow) to edit Blueprints, materials, Niagara effects and levels.

<a id="by-task"></a>

## Token savings vs. the official UE 5.9 MCP

UAI used **32.24% fewer tokens** with a fresh agent and project for each task and **35.64% fewer** when one agent completed all eight in sequence.

**[See all eight tasks and demos →](docs/benchmarks/README.md#demos)** · [Token counts and time](docs/benchmarks/README.md#costs) · [Full-size chart](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/main/docs/benchmarks/tokens.svg) · [Test method](docs/benchmarks/README.md#method) · [Disclaimer](docs/benchmarks/README.md#disclaimer)

[![Token counts for UAI and the official UE 5.9 MCP by task, including cached input. UAI used 32.24% fewer tokens across independent tasks and 35.64% fewer in sequence.](docs/benchmarks/tokens.svg)](docs/benchmarks/README.md#costs)

In the table below, select a task for its brief, inputs and demo, or a percentage for token counts, calls and time.

| Task | Fresh start | In sequence |
|:---|:---:|:---:|
| [**01 Double door**](docs/benchmarks/prompts/01-door.md) | [![](docs/benchmarks/savings/01-independent.svg) **↓19.26%**](docs/benchmarks/prompts/01-door.md#numbers) | [![](docs/benchmarks/savings/01-continuous.svg) **↓55.73%**](docs/benchmarks/prompts/01-door.md#numbers) |
| [**02 Taiji material**](docs/benchmarks/prompts/02-material.md) | [![](docs/benchmarks/savings/02-independent.svg) **↓28.78%**](docs/benchmarks/prompts/02-material.md#numbers) | [![](docs/benchmarks/savings/02-continuous.svg) **↓18.54%**](docs/benchmarks/prompts/02-material.md#numbers) |
| [**03 Skill tree UI**](docs/benchmarks/prompts/03-ui.md) | [![](docs/benchmarks/savings/03-independent.svg) **↓41.09%**](docs/benchmarks/prompts/03-ui.md#numbers) | [![](docs/benchmarks/savings/03-continuous.svg) **↓28.03%**](docs/benchmarks/prompts/03-ui.md#numbers) |
| [**04 Niagara orb**](docs/benchmarks/prompts/04-niagara.md) | [![](docs/benchmarks/savings/04-independent.svg) **↓28.92%**](docs/benchmarks/prompts/04-niagara.md#numbers) | [![](docs/benchmarks/savings/04-continuous.svg) **↓54.83%**](docs/benchmarks/prompts/04-niagara.md#numbers) |
| [**05 PCG fence**](docs/benchmarks/prompts/05-pcg.md) | [![](docs/benchmarks/savings/05-independent.svg) **↓36.22%**](docs/benchmarks/prompts/05-pcg.md#numbers) | [![](docs/benchmarks/savings/05-continuous.svg) **↓33.03%**](docs/benchmarks/prompts/05-pcg.md#numbers) |
| [**06 Knight combat**](docs/benchmarks/prompts/06-knight.md) | [![](docs/benchmarks/savings/06-independent.svg) **↓37.98%**](docs/benchmarks/prompts/06-knight.md#numbers) | [![](docs/benchmarks/savings/06-continuous.svg) **↓31.71%**](docs/benchmarks/prompts/06-knight.md#numbers) |
| [**07 Level blockout**](docs/benchmarks/prompts/07-whitebox.md) | [![](docs/benchmarks/savings/07-independent.svg) **↑0.97%**](docs/benchmarks/prompts/07-whitebox.md#numbers) | [![](docs/benchmarks/savings/07-continuous.svg) **↓10.30%**](docs/benchmarks/prompts/07-whitebox.md#numbers) |
| [**08 Ranged enemy**](docs/benchmarks/prompts/08-enemy.md) | [![](docs/benchmarks/savings/08-independent.svg) **↓30.60%**](docs/benchmarks/prompts/08-enemy.md#numbers) | [![](docs/benchmarks/savings/08-continuous.svg) **↓46.32%**](docs/benchmarks/prompts/08-enemy.md#numbers) |

*Percentages compare UAI with the official MCP. ↓ Fewer tokens. ↑ More tokens. A full gray bar in the table represents a 60% change.*

<details>
<summary>6.56 million and 13.79 million tokens saved. See the totals, sample sizes and elapsed time.</summary>

| Eight tasks in UE 5.9 | Official MCP | UAI | Tokens saved | Reduction |
|---|---:|---:|---:|---:|
| Fresh agent and project per task | 20,354,130 | 13,791,598 | **6,562,532** | **32.24%** |
| One agent and project across all eight | 38,687,204 | 24,898,434 | **13,788,770** | **35.64%** |

The eight tasks cover Blueprint interactions, procedural materials, UI, Niagara, PCG, character animation, level blockouts and AI. Both groups used GPT-6.3 Astra medium. UAI used fewer tokens on **7 of 8** independent tasks and **8 of 8** in sequence. The independent level blockout used 0.97% more.

Each row compares the mean of two accepted UAI runs with one MCP run after warm-up. UAI took longer in both modes. Most of the reduction came from cached input, so the percentages measure token volume and do not predict the bill.

[Totals chart](docs/benchmarks/token-savings.svg) · [Starting assets](docs/benchmarks/INPUTS.md) · [All 48 measurements](docs/benchmarks/runs.csv)

</details>

<a id="showcase"></a>
<a id="效果一览"></a>

## What else can UAI do?

<a id="playtesting"></a>

### Playtest from the player’s point of view

**Rift Academy**　·　Built and playtested with **GPT-6.3 Astra**　·　Dec 31, 2026

Can the agent find and defeat the first enemy without a route overlay? In this Play in Editor (PIE) run, it chose each move from the player’s view, HUD and game audio. Watch the input strip as it climbs the stairs, takes a hit and counters in the lecture hall.

[![Rift Academy playtest showing the player entering the lecture hall and defeating the first enemy, with timed inputs underneath](docs/showcase/pie/rift-academy.webp)](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.31/UAI-PIE-Rift-Academy.mp4)

**[53-second playtest with game audio ↗](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.31/UAI-PIE-Rift-Academy.mp4)** (MP4, 33.4 MiB)　·　**[Level design and full walkthrough on Bilibili ↗](https://www.bilibili.com/video/BV14E2Uz7E7T/)**

PIE pauses between decisions. The agent can keep a key down, review a moment without replaying the input, or wait for a change on screen or in the sound. For debugging, it can also inspect existing cameras or query the live world. [See the PIE workflow](https://github.com/xianruiyang/UeAgentInterfaceCMD/blob/v2026.12.31/docs/active/pie_flows.md)

<a id="animation"></a>

### Author skeletal animation

Choose a point on a bone or an attached prop, sketch its path with a few targets and set the timing of each motion. UAI solves the joint chain within its limits. The remaining bones follow, and the agent can inspect the result from more than one angle. [See the animation workflow](https://github.com/xianruiyang/UeAgentInterfaceCMD/blob/v2026.12.31/docs/active/t22_sequence_domain.md)

**Both examples first appeared in the V0.0.3 showcase on Dec 23, 2026.**

**Revolver reload**　·　Made with **GPT-6.3 Astra**

| [Third person](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.23/docs/showcase/v0.0.3/aurora-six.mp4) | [First person](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.23/docs/showcase/v0.0.3/aurora-six-fp.mp4) |
| --- | --- |
| [![Third-person reload](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.23/docs/showcase/v0.0.3/aurora-six.webp)](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.23/docs/showcase/v0.0.3/aurora-six.mp4) | [![First-person reload](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.23/docs/showcase/v0.0.3/aurora-six-fp.webp)](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.23/docs/showcase/v0.0.3/aurora-six-fp.mp4) |

Two views of the same eight-second skeletal animation. Six rounds go in one at a time, then the cylinder closes and spins. Select either view for full-speed playback.

**Dual blades**　·　Made with **GPT-6.3 Astra**

[![Dual-blade animation next to the reference](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.23/docs/showcase/v0.0.3/dual-blades.webp)](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.23/docs/showcase/v0.0.3/dual-blades.mp4)

The [reference](https://b23.tv/aFXBFlj) plays on the left and the Unreal animation on the right. The [full-speed comparison](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.23/docs/showcase/v0.0.3/dual-blades.mp4) repeats three times.

<details>
<summary><strong>Earlier showcases</strong>　·　V0.0.2 walkthrough and V0.0.1 playable blockout</summary>

### V0.0.2　·　First featured Oct 31, 2026

**Architectural walkthrough**　·　Made with **GPT-6.2 Sol**

Follow the camera through the entrance, between rooms and up the stairs.

https://github.com/user-attachments/assets/491e91bc-ac50-4a95-aefd-33d6c977eb98

### V0.0.1　·　First featured Oct 31, 2026

**First playable blockout**　·　Made with **GPT-6.2 Sol**

A character runs through a greybox level. [Watch the full demo on Bilibili](https://www.bilibili.com/video/BV1RDxC67EXB).

https://github.com/user-attachments/assets/2cb24660-7e34-4d27-a46e-383c59d5cac0

</details>

Showcase numbers mark development milestones. The source package excludes demo projects.

<a id="workflow"></a>

## What the agent edits

> Dim the point lights in the corridor by 20%. Keep their colors and ranges. Show me the changes before applying them.

1. **Open and locate.** `asset.open` creates a local HJSON draft of the level. With `asset.find`, the agent can locate each light and check the field rules where needed.
2. **Edit the draft.** Multiply each light’s current intensity by 0.8. For a light starting at 1,800, only this entry in its property group changes.

   ```diff
   - Intensity: { value: 1800 }
   + Intensity: { value: 1440 }
   ```

3. **Apply and verify.** The agent can show the diff while the level is unchanged. After approval, `asset.apply` submits the edits together. UAI validates them in Unreal and reports any issues. The agent checks the saved values and previews the result.

The same operations work with graph nodes and emitter settings. The full draft stays on disk, so the agent can read just the relevant entries, look up unfamiliar fields on demand and submit several changes in one call. In the benchmark, the number of model tool calls fell from 428 to 238 across the independent tasks and from 294 to 184 in sequence.

## First session

**UE 5.9.0 · Windows x64 · Plugin 0.9.0 · SDK and CLI 0.10.0**

Use the named source ZIP above. It includes the plugin, SDK, CLI and two Codex skills. GitHub’s automatic source archives omit the submodules.

1. [Install and build the plugin](docs/INSTALL.md). In the editor, start the server from **Window → UeAgentInterface**.
2. Install the SDK and run `ueagentinterfacecmd exec project.summary` next to your `.uproject`. Look for `ok: true` and `GeneralProjectSettings`.
3. [Set up the Codex skills](skills/README.md) to work with an assistant. You can also use the [Python SDK or CLI](https://github.com/xianruiyang/UeAgentInterfaceCMD/blob/main/README.md) directly. No MCP setup is required.

## Documentation

[Plugin and build](https://github.com/xianruiyang/UeAgentInterface/tree/v2026.12.31) · [Python SDK and CLI](https://github.com/xianruiyang/UeAgentInterfaceCMD/tree/v2026.12.31) · [Other versions](docs/UPGRADING.md) · [Releases](https://github.com/xianruiyang/UeAgentInterfacePak/releases) · [License](LICENSE)
