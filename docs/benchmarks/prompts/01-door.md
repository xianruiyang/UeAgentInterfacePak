**English** · [简体中文](01-door.zh-CN.md)

# 01 · Automatic double door

[Blueprint interaction](../README.md#case-01) · [Starting assets](../INPUTS.md) · [What happened](#output) · [Reusable prompt](#prompt) · [Measurements](#numbers) · [Disclaimer](#disclaimer)

<a id="brief"></a>

## What to build

Create one reusable Blueprint Actor containing a frame and two independent leaves. Approach from the front, walk through, and come back from the other side. Then step just inside the detection area and leave before the doors finish opening. The test checks how the door chooses a direction and how it handles a change of mind mid-swing.

**Starting assets**

Start with the shared playable level, its existing spawn and third-person character. No door model or interaction logic is supplied. Place the door where a player can reach it from the initial spawn.

<a id="output"></a>

## Final result

![Automatic double door in UE](../media/01-door.gif)

*Play recording · Approaching the door from both sides. The early reversal was checked separately.*

At rest, two pale blue panels meet at the center of a dark frame. The gold handles sit on either side of the seam. As the player approaches, the handles separate and the panels pivot on the outside posts, leaving the middle clear. The door keeps its direction as the player crosses the threshold. Once it closes, approaching from behind makes it swing to the other side.

**Observed in UAI run U264**

The Blueprint checks the player in the door’s local coordinates. It uses a 340 cm range and holds the chosen side through the swing. The tracked opening angle reached −90° on one approach and +90° on the other, returning to 0° each time. In the early-exit check the reading went from −84.2° to −76.0° and continued toward zero.

**Limits of the evidence**

The fast reversal capture missed 11 scheduled samples. The direction change is supported by state readings, without a complete frame-by-frame record of that turn.

<a id="prompt"></a>

## Reusable prompt and acceptance criteria

After [warm-up](../INPUTS.md#warmup), supply the starting assets. Send the following brief and just the instruction for the selected tool. Keep the results and measurements out of the conversation. This is an English adaptation of the Chinese task.

> Place and save a reusable automatic double door on the player’s route. Use one Blueprint Actor. Give each leaf an outside vertical hinge, realistic thickness, suitable clearance and collision. Align the closed panels with a narrow, even center seam.
>
> Work in the isolated UE 5.9 project copy. Preserve the source assets and earlier work. Write only to /Game/Work, required levels and temporary files. Use the assigned public interface. Do not read solutions, product source or other project copies. Work without delegation.
>
> 1. Start outside the trigger range. The door must stay closed at spawn. Match the range to player speed, opening time and door size so it opens in time without triggering from far away.
>
> 2. Walk through from both sides. Use the door’s own orientation to choose the opening direction. Check a smooth mirrored swing, clear passage, frame alignment and the absence of clipping, floating, scaling or misplaced pivots.
>
> 3. Leave after a full opening, then repeat and leave mid-swing. The door must return exactly to its closed pose. On early exit it must reverse immediately without snapping or first completing the opening cycle.
>
> 4. Compile and save the Blueprint and the placed instance. Verify the behavior in play. The implementation may use any suitable trigger, interpolation, dimensions and angles.
>
> Report the result, evidence and limitations. Stop any play session you started and leave the editor open.

**Choose one interface**

- **UAI** Use the public UAI Python SDK. Local batching is allowed. Minimize total tokens, including cached input, while keeping every check. For the isolated run, aim for 783,605 tokens with a ceiling of 1,558,933. If you suspect a plugin defect, preserve the input and response and leave the tools unchanged.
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
| Isolated | 977,090 | 1,210,116 | −19.26% | 20.5 / 29 | 345.1 / 254.2 |
| In sequence | 683,102 | 1,543,128 | −55.73% | 17.5 / 35 | 234.2 / 256.6 |

Isolated runs used U236 and U237 for UAI and M03 for MCP. Continuous runs used U263 and U264 for UAI and M11 for MCP.

[All eight tasks](../README.md#tasks) · [How we measured](../README.md#method) · [Run data](../runs.csv)
