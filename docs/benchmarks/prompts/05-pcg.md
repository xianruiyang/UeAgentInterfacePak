**English** · [简体中文](05-pcg.zh-CN.md)

# 05 · Spline-driven fence

[PCG and spline editing](../README.md#case-05) · [Starting assets](../INPUTS.md) · [What happened](#output) · [Reusable prompt](#prompt) · [Measurements](#numbers) · [Disclaimer](#disclaimer)

<a id="brief"></a>

## What to build

Let a level designer reshape a fence by changing a spline. Start with a long straight run, add a corner, soften it into a curve, then shorten the path until only one span fits. The generator has to replace the old fence each time and reproduce the same result when the level reopens.

**Starting assets**

Use the shared project with PCG enabled. Build a fence generator and an example path. The test supplies neither a fence mesh nor a finished spline.

<a id="output"></a>

## Final result

![Spline-driven fence in UE](../media/05-pcg.gif)

*Editor stills · Compare path shapes, the short span and the reopened level.*

Dark posts support two parallel tan rails. Moving a bend changes the route of both rails together. On a smooth S-curve the rails follow the curve while the posts stay upright. When the path was reduced to 125 cm, the first version lost an end post. The corrected version formed a single short span with a post at either end.

**Observed in UAI run U264**

The test changed the spline data, translated and rotated the fence actor, regenerated it and reopened the level. The saved curved example retained six posts and six rail mesh components with matching object identifiers and bounds. The component count is separate from the two visible rail heights.

**Limits of the evidence**

The run edited the spline’s stored points and tangents. Direct dragging of viewport handles was not exercised. Terrain fitting, runtime generation and gameplay collision were outside this test.

<a id="prompt"></a>

## Reusable prompt and acceptance criteria

After [warm-up](../INPUTS.md#warmup), supply the starting assets. Send the following brief and just the instruction for the selected tool. Keep the results and measurements out of the conversation. This is an English adaptation of the Chinese task.

> Build a reusable PCG fence in the editor. Use an editable spline as the sole path input. A normal regeneration must replace the previous result without requiring users to position, rotate or delete individual pieces.
>
> Work in the isolated UE 5.9 project copy. Preserve the source assets and earlier work. Write only to /Game/Work, required levels and temporary files. Use the assigned public interface. Do not read solutions, product source or other project copies. Work without delegation.
>
> 1. Connect the spline and its owning actor to a saved PCG graph. Use no hidden scripts, prebuilt output or decorative path. Define how arc length, unit length, spacing and endpoints interact.
>
> 2. Test straight, multi-corner and smoothly curved runs. Align the rails to the tangent and keep posts upright. Inspect endpoints, tight bends, gaps, overlaps, twists and floating parts.
>
> 3. Move, insert and remove points. Adjust tangents and length. Move and rotate the owner. Regenerate with the same inputs and inspect the saved level after reopening. Check for drift, stale end posts and duplicate or orphaned components.
>
> 4. Keep the graph and related assets editable and free of blocking generation errors. Mesh style, node layout, sampling and endpoint policy are open. Closed loops, gates, damage variation, terrain fitting, runtime generation and collision are optional.
>
> Report the result, evidence and limitations. Stop any play session you started and leave the editor open.

**Choose one interface**

- **UAI** Use the public UAI Python SDK. Local batching is allowed. Minimize total tokens, including cached input, while keeping every check. For the isolated run, aim for 1,858,462 tokens with a ceiling of 2,950,041. If you suspect a plugin defect, preserve the input and response and leave the tools unchanged.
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
| Isolated | 1,841,485 | 2,887,442 | −36.22% | 34 / 71 | 384.2 / 456.9 |
| In sequence | 4,603,400.5 | 6,873,460 | −33.03% | 33 / 52 | 438.1 / 469.1 |

Isolated runs used U248 and U249 for UAI and M07 for MCP. Continuous runs used U263 and U264 for UAI and M11 for MCP.

[All eight tasks](../README.md#tasks) · [How we measured](../README.md#method) · [Run data](../runs.csv)
