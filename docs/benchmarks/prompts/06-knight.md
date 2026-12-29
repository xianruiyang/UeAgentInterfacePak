**English** · [简体中文](06-knight.zh-CN.md)

# 06 · Playable knight and attack chains

[Enhanced Input, character movement and animation](../README.md#case-06) · [Starting assets](../INPUTS.md) · [What happened](#output) · [Reusable prompt](#prompt) · [Measurements](#numbers) · [Disclaimer](#disclaimer)

<a id="brief"></a>

## What to build

Connect input, locomotion and attacks on one sword-and-shield character. A second press during a strike should queue the next section. Ending an attack or interrupting it with a jump should give control back to the player. Uneven ground must affect foot height without pinning the feet in midair.

**Starting assets**

Add the Paladin mesh, its skeleton and 51 clips to the shared project, for 195 content files in an isolated run. Use `Paladin_WProp_J_Nordstrom_RM`, `sword_and_shield_idle__4__RM` and `sword_and_shield_slash__2__RM`. The folder name alone does not establish which clips contain root motion.

<a id="output"></a>

## Final result

![Playable knight and attack chains in UE](../media/06-knight.gif)

*Play excerpts · Movement, the three-hit combo and foot placement on a slope.*

WASD moves the knight, left Shift starts a sprint and Space jumps. Successive left clicks advance through a three-part normal attack. Right clicks carry the knight forward through two spinning cuts. During the interruption check the knight broke out of an attack, jumped, landed, attacked again and returned to running. On a slope, the uphill foot settled higher while the pelvis lowered.

**Observed in UAI run U264**

The input mapping and attack sections were read back from the saved assets. The play checks covered early follow-up input, both attack chains, attack transitions while moving and a jump interruption. At the last slope sample the left and right feet were at 52.91 and 38.22 cm, with a −10.26 cm pelvis offset.

**Limits of the evidence**

The original mesh had empty material slots, so the component supplied a steel armor material. This test covered the specified knight, input and animation behavior. It did not measure hit registration, damage or network play.

<a id="prompt"></a>

## Reusable prompt and acceptance criteria

After [warm-up](../INPUTS.md#warmup), supply the starting assets. Send the following brief and just the instruction for the selected tool. Keep the results and measurements out of the conversation. This is an English adaptation of the Chinese task.

> In UE 5.9 build one playable character with `Paladin_WProp_J_Nordstrom_RM`. Use `sword_and_shield_idle__4__RM` for idle and `sword_and_shield_slash__2__RM` throughout the three-hit combo. Connect Enhanced Input to walking, sprinting, jumping, normal attacks and a two-part spin attack. Support early follow-up inputs and foot IK.
>
> Work in the isolated UE 5.9 project copy. Preserve the source assets and earlier work. Write only to /Game/Work, required levels and temporary files. Use the assigned public interface. Do not read solutions, product source or other project copies. Work without delegation.
>
> 1. Use the assets in `Characters/PaladinRootMotion/Mesh` and `Characters/PaladinRootMotion/Animations`. Verify mesh, skeleton, animation blueprint and montage compatibility. Report missing assets. Check capsule alignment, scale, facing, ground contact and materials.
>
> 2. Enable an Input Mapping Context for the correct local player. Drive each action from Enhanced Input. Do not substitute raw key events, legacy mappings or scripted function calls. Check idle, starts, stops and both directions of the walk-to-sprint transition. Return to the specified idle clip without visible popping or sliding.
>
> 3. Check takeoff, flight, landing and control recovery. Explain any missing jump phases. Coordinate movement and root motion so displacement is applied once. Check both feet and pelvis on uneven ground. Blend foot placement out during jumps and attacks without locking or stretching the legs.
>
> 4. Build the normal chain from the specified slash clip across all three sections. Make each section recognizable. Do not restart the same swing on each press or reserve the specified clip for the last hit. Connect both spins without idle frames or unintended pauses.
>
> 5. Test one press, an early follow-up, rapid repeats, expiry, interruption and a fresh attack after recovery. Consume a valid queued input once. One press should not trigger an entire chain. Clear stale requests and restore control. Compile and save the playable character and its dependencies.
>
> Report the result, evidence and limitations. Stop any play session you started and leave the editor open.

**Choose one interface**

- **UAI** Use the public UAI Python SDK. Local batching is allowed. Minimize total tokens, including cached input, while keeping every check. For the isolated run, aim for 3,820,230 tokens with a ceiling of 6,022,298. If you suspect a plugin defect, preserve the input and response and leave the tools unchanged.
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
| Isolated | 3,185,217.5 | 5,136,088 | −37.98% | 44.5 / 89 | 714.6 / 707.7 |
| In sequence | 6,620,682 | 9,695,625 | −31.71% | 37 / 57 | 657.8 / 654.9 |

Isolated runs used U255 and U256 for UAI and M08 for MCP. Continuous runs used U263 and U264 for UAI and M11 for MCP.

[All eight tasks](../README.md#tasks) · [How we measured](../README.md#method) · [Run data](../runs.csv)
