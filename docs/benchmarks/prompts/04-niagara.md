**English** · [简体中文](04-niagara.zh-CN.md)

# 04 · Lightning orb on impact

[Niagara and collision events](../README.md#case-04) · [Starting assets](../INPUTS.md) · [What happened](#output) · [Reusable prompt](#prompt) · [Measurements](#numbers) · [Disclaimer](#disclaimer)

<a id="brief"></a>

## What to build

Make one reusable cast run from charge to impact. The center of the spell must remain coherent as it passes from the circle to the moving projectile and finally to the surface it hits. The burst should respond to the actual collision, with electrical arcs and particles that fall and react to the ground.

**Starting assets**

Start with the shared project and Niagara enabled. Build the casting effect, projectile, collision target and impact effect. No spell, projectile or finished texture is supplied.

<a id="output"></a>

## Final result

![Lightning orb on impact in UE](../media/04-niagara.gif)

*Play recording · The second camera covers charge, launch and impact.*

A small blue ring grows into a bright upright circle. After about 1.4 seconds, a white core wrapped in flickering blue arcs flies toward the wall, leaving a short dotted trail. At contact the orb disappears. A larger web of lightning flashes over the wall, then the bright fragments spread out, fall, bounce off the floor and dim.

**Observed in UAI run U264**

The projectile swept a sphere with an 18 cm radius. Its last recorded center was near X = 732 cm. The discharge appeared at X ≈ 750 cm on the wall, consistent with the surface hit. The impact event supplied the discharge position.

**Limits of the evidence**

The first view missed 18 samples. The second covered the full sequence. The physical response tested here belongs to the sparks. Force on nearby actors and combat damage were outside the brief.

<a id="prompt"></a>

## Reusable prompt and acceptance criteria

After [warm-up](../INPUTS.md#warmup), supply the starting assets. Send the following brief and just the instruction for the selected tool. Keep the results and measurements out of the conversation. This is an English adaptation of the Chinese task.

> Create a reusable Niagara spell that charges a circle, launches a lightning orb, flies to the first blocking surface and bursts there. A single trigger must drive the entire sequence.
>
> Work in the isolated UE 5.9 project copy. Preserve the source assets and earlier work. Write only to /Game/Work, required levels and temporary files. Use the assigned public interface. Do not read solutions, product source or other project copies. Work without delegation.
>
> 1. Give the circle a clear center, boundary and changing energy. Keep the plane, origin and firing direction consistent. Launch only after charging. The projectile should have a recognizable core, moving arcs and a continuous path with a correctly oriented trail.
>
> 2. Trigger on actual contact. Stop the projectile and place the explosion on the hit surface. Check for early bursts, penetration, disconnected trails, long stray lines, wrong-facing sprites and jumps. Do not substitute a delayed effect at a fixed point.
>
> 3. Combine a visible burst, lightning and outward-moving particles. The fragments should carry momentum, fall under gravity and bounce, slide or settle on the scene. Observe charge, launch, flight, contact, peak and decay in order.
>
> 4. Choose the location, timing, style, number of systems, emitters, renderers and collision owner. A Blueprint may coordinate them. Keep the whole effect editable, reusable and saved. Resolve relevant compile and stack errors and verify parameter changes. No damage or radial impulse is required.
>
> Report the result, evidence and limitations. Stop any play session you started and leave the editor open.

**Choose one interface**

- **UAI** Use the public UAI Python SDK. Local batching is allowed. Minimize total tokens, including cached input, while keeping every check. For the isolated run, aim for 2,929,188 tokens with a ceiling of 4,022,284. If you suspect a plugin defect, preserve the input and response and leave the tools unchanged.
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
| Isolated | 1,751,954 | 2,464,646 | −28.92% | 28.5 / 52 | 469.6 / 516.9 |
| In sequence | 2,194,999 | 4,859,376 | −54.83% | 20 / 46 | 403.0 / 465.1 |

Isolated runs used U246 and U247 for UAI and M06 for MCP. Continuous runs used U263 and U264 for UAI and M11 for MCP.

[All eight tasks](../README.md#tasks) · [How we measured](../README.md#method) · [Run data](../runs.csv)
