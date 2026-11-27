---
name: unreal-client-protocol
description: Call reflected Unreal Engine functions from the bundled TCP client. Use for UCP connection, request and response handling, version-sensitive reflection, and directing Unreal work to the relevant domain skill.
---

# UnrealClientProtocol

UCP sends JSON requests to a running Unreal process. Use an editor session with the UCP editor module enabled for authoring. Check that the listener belongs to the intended process and project on a shared machine.

## Call the editor

Run the bundled [UCP.py](scripts/UCP.py) next to this skill. It accepts one JSON object as a command-line argument or on stdin. Set `UE_HOST`, `UE_PORT`, and `UE_TIMEOUT` for the active session. Defaults are `127.0.0.1`, `9876`, and 30 seconds. From a project checkout containing the plugin, start with a read-only request in PowerShell.

```powershell
$client = 'Plugins/UnrealClientProtocol/Skills/unreal-client-protocol/scripts/UCP.py'
@'
{"object":"/Script/UnrealClientProtocol.Default__ObjectOperationLibrary","function":"FindObjectInstances","params":{"ClassName":"/Script/Engine.World"}}
'@ | python -B $client
```

- `object` takes a full UObject path. Call static functions on `/Script/<Module>.Default__<Class>` and instance methods on the actual object path. Pass UObject parameters as full path strings.
- `function` and `params` use the reflected UFunction name and parameter names. Omit out-only parameters and any context parameter marked `autoWorldContext` by reflection. Functions with `FLatentActionInfo` are rejected. Use `DescribeObject` or `DescribeObjectFunction` from the [object skill](../unreal-object-operation/SKILL.md) when a signature may vary by build.
- The CLI unwraps the top-level result. It retains reflected `ReturnValue` and out fields, and can print `error`, `expected`, and `log`. Check any inner result returned by the library, including JSON encoded as a string. CLI exit zero alone does not establish that the editor accepted or applied a call.
- On the wire, each JSON message has a four-byte little-endian length prefix. UCP assigns an `id` to handled requests and the CLI omits it. For guarded editor undo, follow the [transaction read-back](../unreal-object-operation/SKILL.md#safe-undoredo-pattern). A deferred UCP response keeps the socket open until completion or timeout. A request may set `log_level` to `all`, `log`, `display`, `warning`, or `error`.

For repeated operations or structs with native-only storage, batch the steps in the same engine context. With the editor's Python Script Plugin enabled, `ExecutePythonCommand` on `/Script/PythonScriptPlugin.Default__PythonScriptLibrary` can run a prepared script. Check its reflected signature and `ReturnValue` before relying on that route.

## Locate domain operations

- [Object reflection, property access and transactions](../unreal-object-operation/SKILL.md)
- [Asset discovery and persistence](../unreal-asset-operation/SKILL.md) and [actor editing](../unreal-actor-editing/SKILL.md)
- [Material graphs](../unreal-material-editing/SKILL.md) and [Blueprint graphs](../unreal-blueprint-editing/SKILL.md)
- [Niagara systems and render verification](../unreal-niagara-editing/SKILL.md) and [modeling with GeometryScript](../unreal-modeling/SKILL.md)
- [PIE and SIE](../unreal-pie-control/SKILL.md) and [Live Coding](../unreal-live-coding/SKILL.md)

## Verify what the consumer receives

Read back the affected object, its binding, and any saved asset in the intended world. A successful call establishes execution at the bridge. A property read establishes that value. A visual finding needs an active rendering RHI, the intended camera, and a rendered frame from the actual consumer.

For a blank frame, compare a known visible object and an empty frame through the same capture path. Check the world, camera and render target, then allow the intended tick or render to complete. If the control is visible, check target activation and visibility, capture inclusion and show flags, culling, and material output. With a SceneCapture, check its primitive list separately from the ordinary viewport. When the target image matches the empty control, keep any successful data read-back and mark the visual result unobserved. Recheck in the normal rendering viewport if visual evidence is required.
