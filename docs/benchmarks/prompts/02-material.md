**English** · [简体中文](02-material.zh-CN.md)

# 02 · Animated Taiji material

[Procedural materials](../README.md#case-02) · [Starting assets](../INPUTS.md) · [What happened](#output) · [Reusable prompt](#prompt) · [Measurements](#numbers) · [Disclaimer](#disclaimer)

<a id="brief"></a>

## What to build

Make an editable, texture-free material that draws the outer circle, two interlocking fields and two opposite-colored dots. The pattern must turn about its own center while the surface stays fixed. Inspect it close up, at a distance and at an angle, then change parameters to confirm the material responds.

**Starting assets**

Use the shared project and the supplied Taiji reference. The checkerboard is a transparency indicator. Use the image only to understand the shape and colors. [Open the input image](../references/dynamic-taiji-material-reference.png)

<a id="output"></a>

## Final result

| Input reference | Result in UE |
|:---:|:---:|
| <a href="../references/dynamic-taiji-material-reference.png"><img src="../references/dynamic-taiji-material-reference.png" alt="Animated Taiji material reference" width="115"></a> | ![Animated Taiji material in UE](../media/02-material.gif) |

*Material preview · The second setting changes spin direction and dot size.*

A thin dark rim separates the disk from its light background. As the curved boundary turns from vertical to horizontal, the white dot stays inside the black lobe and the black dot stays inside the white one. Both halves return to their starting arrangement together. The second instance spins faster in the opposite direction with noticeably larger dots.

**Observed in UAI run U264**

The shader uses time to rotate its drawing coordinates. The base rate was 0.25 turns per second. The second instance used −0.35, and the dot radius parameter changed from 0.152 to 0.195. The separation between the two fields remained visible in smaller and oblique previews.

**Limits of the evidence**

The observations cover a planar preview at several scales and angles. Wrapping the pattern around a complex mesh was outside the task.

<a id="prompt"></a>

## Reusable prompt and acceptance criteria

After [warm-up](../INPUTS.md#warmup), supply the starting assets and the [reference image](../references/dynamic-taiji-material-reference.png). Send the following brief and just the instruction for the selected tool. Keep the results and measurements out of the conversation. This is an English adaptation of the Chinese task.

> Recreate the circular Taiji symbol in the supplied image from scratch using UE material expressions and parameters. Animate the whole symbol inside the material. Keep the supporting object still.
>
> Work in the isolated UE 5.9 project copy. Preserve the source assets and earlier work. Write only to /Game/Work, required levels and temporary files. Use the assigned public interface. Do not read solutions, product source or other project copies. Work without delegation.
>
> 1. Use no sampled texture, imported pattern, media, flipbook, baked frames, prefilled render target or second hidden image. Do not reuse a completed material or animate the mesh to simulate rotation.
>
> 2. Check the centered circular outline, balanced black and white lobes, a continuous S-shaped division and one correctly placed contrasting dot in each lobe. Ignore the checkerboard and low-resolution artifacts.
>
> 3. Watch at least one full turn. All parts should rotate continuously in the same direction and return to the same phase without drift, scale pulses, shear, jumps or a visible seam.
>
> 4. Check close, reduced and oblique views for crawling edges, flicker, moiré, gaps, bleeding or vanishing dots. Any ink-like rim must rotate with the pattern. Choose the math, background, blend mode, speed and direction freely. Compile, save and confirm parameter edits work.
>
> Report the result, evidence and limitations. Stop any play session you started and leave the editor open.

**Choose one interface**

- **UAI** Use the public UAI Python SDK. Local batching is allowed. Minimize total tokens, including cached input, while keeping every check. For the isolated run, aim for 1,381,351 tokens with a ceiling of 1,810,004. If you suspect a plugin defect, preserve the input and response and leave the tools unchanged.
- **UE 5.9 MCP** Interact with the editor only through official UE 5.9 MCP. The official `execute_python` tool and native UE APIs are allowed. Use no UAI, third-party plugin or new C++. Keep the same task and checks. Document any unsupported operation and its actual response.

<a id="numbers"></a>

## Tokens, calls and time

<a id="disclaimer"></a>

> **Disclaimer**
>
> These measurements apply to this test only. Token use, elapsed time and output quality may differ with another project, model, version or context. [Scope and sample selection](../README.md#disclaimer)

UAI values average two runs. Official MCP values come from a single run. Both count cached input. The two modes use different starting contexts.

| Mode | UAI tokens | MCP tokens | Change | Calls (UAI / MCP) | Seconds (UAI / MCP) |
|---|---:|---:|---:|---:|---:|
| Isolated | 632,543.5 | 888,093 | −28.78% | 13 / 25 | 269.2 / 207.6 |
| In sequence | 600,391.5 | 737,047 | −18.54% | 10 / 12 | 162.9 / 124.0 |

Isolated runs used U242 and U243 for UAI and M04 for MCP. Continuous runs used U263 and U264 for UAI and M11 for MCP.

[All eight tasks](../README.md#tasks) · [How we measured](../README.md#method) · [Run data](../runs.csv)
