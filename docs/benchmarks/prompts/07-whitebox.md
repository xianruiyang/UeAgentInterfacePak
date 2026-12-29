**English** · [简体中文](07-whitebox.zh-CN.md)

# 07 · Fortress stairway blockout

[Level design and spatial composition](../README.md#case-07) · [Starting assets](../INPUTS.md) · [What happened](#output) · [Reusable prompt](#prompt) · [Measurements](#numbers) · [Disclaimer](#disclaimer)

<a id="brief"></a>

## What to build

Translate the perspective in a single screenshot into a scene that still makes sense from another angle. The left side is a raised rubble platform. Below it, the main flight meets the higher edge of one rectangular lower area. Two short flights connect that edge to the inner floor. Match the camera framing as well as the layout.

**Starting assets**

Use the supplied 1908 × 1066 screenshot. For an isolated run, add the 53 Paladin files and the 20 knight files from run M08 to the 142 shared files. In the continuous suite, use the knight you just built in task 06. Start a new level in either case. [Open the input image](../references/fortress-stairway-whitebox-reference.png)

<a id="output"></a>

## Final result

| Input reference | Result in UE |
|:---:|:---:|
| <a href="../references/fortress-stairway-whitebox-reference.png"><img src="../references/fortress-stairway-whitebox-reference.png" alt="Fortress stairway blockout reference" width="448"></a> | ![Fortress stairway blockout in UE](../media/07-whitebox.gif) |

*Editor stills · Main view, overview and the lower level. No gameplay footage.*

The knight stands at the top of a broad flight of pale steps. Rubble sits on the raised platform to the left. A thick wall bounds the right side of the stairs. Below, the upper strip turns a corner to form an L. The left short flight cuts into this strip, while the other projects onto the lower floor. A recess interrupts the far wall. The bare trees on the right share the same lower area.

**Observed in UAI run U264**

The saved level reused the playable character from task 06. The reference view and two additional editor views showed the stair connections, wall thickness and height changes. The blockout is brighter than the reference, and the foreground wall and stairs cover different portions of the lower area.

**Limits of the evidence**

Only ordinary editing, saving and editor views were permitted. Traversal, collision, play mode and a dedicated reload test were excluded. The screenshot does not establish exact dimensions, field of view or hidden connections.

<a id="prompt"></a>

## Reusable prompt and acceptance criteria

After [warm-up](../INPUTS.md#warmup), supply the starting assets and the [reference image](../references/fortress-stairway-whitebox-reference.png). Send the following brief and just the instruction for the selected tool. Keep the results and measurements out of the conversation. This is an English adaptation of the Chinese task.

> In a new level, recreate the visible environment in the supplied fortress screenshot as an editable 3D blockout. Reuse the existing knight. Keep the camera editable and save the level. Review it in the editor only.
>
> Work in the isolated UE 5.9 project copy. Preserve the source assets and earlier work. Write only to /Game/Work, required levels and temporary files. Use the assigned public interface. Do not read solutions, product source or other project copies. Work without delegation.
>
> 1. Use the supplied image of the High Wall of Lothric in Dark Souls III as the reference. Match its high oblique perspective, aspect ratio, foreground stair width, right wall and top surface, upper rubble platform, far buildings, recessed wall and bare trees. Keep the stairs and platforms at a credible scale for the knight.
>
> 2. Lead the main flight down to the higher L-shaped edge of the rectangular lower area. Join the inner floor with a recessed stair at the left and a projecting stair at the far middle. Keep the right side part of the same space. A separate courtyard, tower or isolated pit changes the layout.
>
> 3. Compare the main view and supporting views for silhouette, depth, occlusion, negative space and relative heights. Check visually for floating or intersecting blocks, disconnected steps, inverted faces, stretched surfaces and flicker. State which unseen details you inferred.
>
> 4. Use real geometry. Omit interface elements, watermarks, detailed vegetation, final lighting and surface artwork. No image planes or projected screenshot. Preserve uncertainty about camera parameters, dimensions and the hidden layout.
>
> 5. Limit review to ordinary editing, saving and editor views. Do not enter play mode, test traversal, probe collisions, run test scripts or perform a dedicated reload. Report what you saw without claiming that the level is traversable.
>
> Report the result, evidence and limitations. Leave the editor open.

**Choose one interface**

- **UAI** Use the public UAI Python SDK. Local batching is allowed. Minimize total tokens, including cached input, while keeping every check. For the isolated run, aim for 1,327,587 tokens with a ceiling of 2,072,163. If you suspect a plugin defect, preserve the input and response and leave the tools unchanged.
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
| Isolated | 1,096,345 | 1,085,781 | +0.97% | 24 / 32 | 516.6 / 331.0 |
| In sequence | 4,097,947.5 | 4,568,592 | −10.30% | 18.5 / 22 | 383.7 / 313.4 |

Isolated runs used U232 and U235 for UAI and M09 for MCP. Continuous runs used U263 and U264 for UAI and M11 for MCP.

[All eight tasks](../README.md#tasks) · [How we measured](../README.md#method) · [Run data](../runs.csv)
