**English** · [简体中文](08-enemy.zh-CN.md)

# 08 · Ranged enemy controlled by a Behavior Tree

[Enemy AI, navigation and Behavior Trees](../README.md#case-08) · [Starting assets](../INPUTS.md) · [What happened](#output) · [Reusable prompt](#prompt) · [Measurements](#numbers) · [Disclaimer](#disclaimer)

<a id="brief"></a>

## What to build

Build a reusable ranged opponent that responds to a moving player throughout one encounter. It should notice the player without a scripted target assignment, get close enough to shoot, regain distance if crowded, and return to patrol after losing the player. The running Behavior Tree must make the decisions.

**Starting assets**

Start with the base level, its player and a navigable area. Create the enemy, AI controller, decision tree, patrol route and an encounter with space for approach and retreat. No enemy or shooting system is supplied.

<a id="output"></a>

## Final result

![Ranged enemy controlled by a Behavior Tree in UE](../media/08-enemy.gif)

*Three excerpts from one play session · Detection, fire, retreat and return to patrol.*

A gold marker identifies the patrolling enemy. It travels between two points until it notices the player. It then turns, approaches and fires a red ray with a yellow flash on impact. When the player closes in, it moves backward while still facing them, then shoots again from farther away. As the player leaves, the target clears, the shot count stops increasing and the enemy walks back to its route.

**Observed in UAI run U264**

In one play session the enemy acquired the player at 944.6 cm and first fired at about 546 cm. The firing band was set to 345–620 cm. A close approach triggered retreat at 258.4 cm. The player closed to 219.4 cm before the gap widened to 482.6 cm. Five shots hit, roughly 1.42 seconds apart. The active tree branch and its Blackboard target changed with the encounter.

**Limits of the evidence**

This version used horizontal distance in all directions. The acquisition radius was 945 cm and the loss radius 1,180 cm. The samples bracketed target loss without identifying its exact instant. Occlusion, a separate miss case, damage, groups and multiple targets were not tested.

<a id="prompt"></a>

## Reusable prompt and acceptance criteria

After [warm-up](../INPUTS.md#warmup), supply the starting assets. Send the following brief and just the instruction for the selected tool. Keep the results and measurements out of the conversation. This is an English adaptation of the Chinese task.

> Build a reusable ranged enemy in UE 5.9. Drive patrol, detection, pursuit, range control, fire and disengagement through a real Behavior Tree. Demonstrate all transitions in one uninterrupted play session by moving the player.
>
> Work in the isolated UE 5.9 project copy. Preserve the source assets and earlier work. Write only to /Game/Work, required levels and temporary files. Use the assigned public interface. Do not read solutions, product source or other project copies. Work without delegation.
>
> 1. Connect the enemy, controller and tree. Report the current decision branch, target and distance. Do not let a hidden per-frame script make the decisions, manually assign the player or force transitions.
>
> 2. Patrol between at least two reachable locations without getting stuck. Define the detection range, field of view, occlusion, target memory and delays. Verify natural acquisition of the correct player.
>
> 3. Use a distance band with distinct entry and exit conditions. Navigate closer when too far, hold a firing position in range and retreat or reposition when crowded. Remain oriented toward the target without repeatedly changing direction at a threshold.
>
> 4. Use an observable shot or projectile. Inspect the target, direction, firing interval and hit or miss event. After genuine loss, clear the target, stop shooting and chasing and resume patrol. Confirm the behavior can repeat.
>
> 5. Compile and save the assets. Check for navigation, tree and runtime errors. The detection method, exact distances, attack type and cadence are open. A complete health system, multiplayer, cover tactics and group behavior are outside the task.
>
> Report the result, evidence and limitations. Stop any play session you started and leave the editor open.

**Choose one interface**

- **UAI** Use the public UAI Python SDK. Local batching is allowed. Minimize total tokens, including cached input, while keeping every check. For the isolated run, aim for 2,524,712 tokens with a ceiling of 2,777,183. If you suspect a plugin defect, preserve the input and response and leave the tools unchanged.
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
| Isolated | 2,450,303 | 3,530,496 | −30.60% | 40.5 / 71 | 654.5 / 503.2 |
| In sequence | 4,091,805 | 7,622,472 | −46.32% | 22 / 33 | 425.9 / 426.9 |

Isolated runs used U258 and U259 for UAI and M10 for MCP. Continuous runs used U263 and U264 for UAI and M11 for MCP.

[All eight tasks](../README.md#tasks) · [How we measured](../README.md#method) · [Run data](../runs.csv)
