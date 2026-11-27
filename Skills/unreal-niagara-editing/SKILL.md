---
name: unreal-niagara-editing
description: Edit Niagara systems, emitters, and scripts via UCP. Use when the user asks to create/modify particle effects, manage emitters, configure modules, set module inputs, edit Niagara script graphs, or any Niagara VFX operation.
---

# Niagara Editing

Niagara editing uses three complementary paths: **NiagaraOperationLibrary** for structural operations, **NodeCode** for graph/property reading and writing, and **ObjectOperationLibrary** for detailed UObject property access.

**Prerequisite**: UE editor running with UCP plugin enabled.

## API Overview

### NiagaraOperationLibrary (structural operations)

CDO: `/Script/UnrealClientProtocolEditor.Default__NiagaraOperationLibrary`

UObject path parameters (System, Emitter, Script, etc.) are auto-resolved by UCP — pass the object path as a string and UCP converts it to the UObject pointer.

| Function | Params | Description |
|----------|--------|-------------|
| `AddEmitter` | `System`(path), `SourceEmitter`(path), `Name` | Add emitter to system |
| `RemoveEmitter` | `System`(path), `EmitterName` | Remove emitter from system |
| `ReorderEmitter` | `System`(path), `EmitterName`, `NewIndex` | Reorder emitter |
| `AddUserParameter` | `System`(path), `ParamName`, `TypeName`, `DefaultValue` | Add User parameter |
| `RemoveUserParameter` | `System`(path), `ParamName` | Remove User parameter |
| `AddModule` | `SystemOrEmitter`(path), `ScriptUsage`, `ModuleScript`(path), `Index` | Add module to stack |
| `RemoveModule` | `SystemOrEmitter`(path), `ScriptUsage`, `ModuleNodeGuid` | Remove module |
| `SetModuleEnabled` | `SystemOrEmitter`(path), `ScriptUsage`, `ModuleNodeGuid`, `bEnabled` | Enable/disable module |
| `GetModules` | `SystemOrEmitter`(path), `ScriptUsage` | List modules with name/guid/enabled/scriptPath |
| `SetModuleInputValue` | `SystemOrEmitter`(path), `ScriptUsage`, `ModuleNodeGuid`, `InputName`, `Value` | Set input to literal (Rapid Iteration) |
| `SetModuleInputBinding` | `SystemOrEmitter`(path), `ScriptUsage`, `ModuleNodeGuid`, `InputName`, `LinkedParamName` | Bind input to parameter |
| `SetModuleInputDynamicInput` | `SystemOrEmitter`(path), `ScriptUsage`, `ModuleNodeGuid`, `InputName`, `DynamicInputScript`(path) | Set dynamic input |
| `ResetModuleInput` | `SystemOrEmitter`(path), `ScriptUsage`, `ModuleNodeGuid`, `InputName` | Reset to default |
| `GetModuleInputs` | `SystemOrEmitter`(path), `ScriptUsage`, `ModuleNodeGuid` | List inputs with name/type/mode/value |
| `AddRenderer` | `Emitter`(path), `RendererClassName` | Add renderer |
| `RemoveRenderer` | `Emitter`(path), `RendererIndex` | Remove renderer |
| `MoveRenderer` | `Emitter`(path), `RendererIndex`, `NewIndex` | Reorder renderer |
| `AddEventHandler` | `Emitter`(path) | Add event handler |
| `RemoveEventHandler` | `Emitter`(path), `UsageIdString` | Remove event handler |
| `AddSimulationStage` | `Emitter`(path) | Add simulation stage |
| `RemoveSimulationStage` | `Emitter`(path), `StageIdString` | Remove simulation stage |
| `MoveSimulationStage` | `Emitter`(path), `StageIdString`, `NewIndex` | Reorder simulation stage |
| `AddGraphParameter` | `Script`(path), `ParamName`, `TypeName` | Add parameter to script graph |
| `RemoveGraphParameter` | `Script`(path), `ParamName` | Remove parameter |
| `RenameGraphParameter` | `Script`(path), `OldName`, `NewName` | Rename parameter |
| `CreateScratchPadScript` | `SystemOrEmitter`(path), `ScriptName`, `Usage`, `ModuleUsageBitmask` | Create a ScratchPad (Local Module) script |

### NodeCode (graph + properties reading/writing)

CDO: `/Script/UnrealClientProtocolEditor.Default__NodeCodeEditingLibrary`

| Function | Params | Description |
|----------|--------|-------------|
| `Outline` | `AssetPath` | List available sections |
| `ReadGraph` | `AssetPath`, `Section` | Read section content as text |
| `WriteGraph` | `AssetPath`, `Section`, `GraphText` | Write section content back |

## Section Model

### System Asset (UNiagaraSystem)

| Section | Type | Description |
|---------|------|-------------|
| `[SystemProperties]` | Properties | Warmup, bounds, determinism, scalability, LWC, render defaults |
| `[Emitters]` | Properties | Emitter list with names, enabled state, ObjectPath |
| `[UserParameters]` | Properties | User. namespace exposed parameters |
| `[ScratchPadScripts]` | Properties | Local Module scripts with name, Usage, ModuleUsageBitmask, ObjectPath |
| `[SystemSpawn]` | Graph | System spawn stage module chain |
| `[SystemUpdate]` | Graph | System update stage module chain |

### Emitter Object (UNiagaraEmitter, accessed via ObjectPath from [Emitters])

| Section | Type | Description |
|---------|------|-------------|
| `[EmitterProperties]` | Properties | SimTarget, bLocalSpace, bounds, allocation, inheritance |
| `[ParticleAttributes]` | Properties (read-only) | Compiled particle attributes list |
| `[Renderers]` | Properties | Renderer list with class, ObjectPath |
| `[EventHandlers]` | Properties | Event handler configs |
| `[SimulationStages]` | Properties | Simulation stage list |
| `[EmitterSpawn]` | Graph | Emitter spawn stage |
| `[EmitterUpdate]` | Graph | Emitter update stage |
| `[ParticleSpawn]` | Graph | Particle spawn stage |
| `[ParticleUpdate]` | Graph | Particle update stage |
| `[ParticleEvent:EventId]` | Graph | Event handler graph |
| `[SimulationStage:StageId]` | Graph | Custom simulation stage graph |

### Standalone Script (UNiagaraScript)

| Section | Type | Description |
|---------|------|-------------|
| `[Module]` | Graph | Module script graph |
| `[Function]` | Graph | Function script graph |
| `[DynamicInput]` | Graph | Dynamic input script graph |

## ScriptUsage Values

For system or emitter stack calls, use the stage names accepted by `ScriptUsage`.

`SystemSpawn`, `SystemUpdate`, `EmitterSpawn`, `EmitterUpdate`, `ParticleSpawn`, `ParticleUpdate`, `ParticleEvent`, `SimulationStage`

For standalone scripts, use their actual object paths and sections from `Outline`.

## Parameter Namespaces

| Namespace | Scope | Writable In |
|-----------|-------|-------------|
| `System.` | System-level attributes | System stages |
| `Emitter.` | Emitter-level attributes | Emitter stages |
| `Particles.` | Particle attributes | Particle stages |
| `Module.` | Module input parameters | Module internal |
| `User.` | User-exposed parameters | Runtime settable |
| `Engine.` | Engine values (DeltaTime, etc.) | Read-only |
| `Local.Module.` | Module-local temporaries | Module internal |
| `Transient.` | Cross-module temporaries | Current stage |
| `Constants.` | Rapid iteration parameters | Editor-set values |

## Module Input Setting Methods

The stack can use these input modes.

1. **Literal Value** (`SetModuleInputValue`) — stored as Rapid Iteration Parameter in `Constants.EmitterName.ModuleName.InputName`, no graph nodes
2. **Binding** (`SetModuleInputBinding`) — ParameterMapGet reads another parameter (e.g. `User.MyParam`, `Emitter.SpawnRate`)
3. **Dynamic Input** (`SetModuleInputDynamicInput`) — a DynamicInput script computes the value
4. **Data Interface** — a NiagaraNodeInput provides a data interface object
5. **Default** — module's built-in default, no override

## Read and edit a live system

Start with the real system object path and read its `Outline`, then read `Emitters`. The following request shows the NodeCode entry. Substitute the system path from the project.

```json
{"object":"/Script/UnrealClientProtocolEditor.Default__NodeCodeEditingLibrary","function":"ReadGraph","params":{"AssetPath":"<SystemObjectPath>","Section":"Emitters"}}
```

1. Use the returned emitter `ObjectPath` with `GetModules(SystemOrEmitter, ScriptUsage)`. Identify the stage and module GUID, including whether the module is enabled. Read `Renderers` to get the renderer object path and check its position, size, facing, pivot and material. Use the [object skill](../unreal-object-operation/SKILL.md) for detailed property reads.
2. `GetModuleInputs` enumerates the function-node signature and looks up overrides for those entries. A script-backed node can have an empty signature even when the Niagara editor shows inputs. Read the actual stack in that session before editing a missing input. Confirm its type and override mode. Re-read the exposed inputs after changing a static switch.
3. For stack mutations, use the matching API in the table, with the resolved `SystemOrEmitter`, `ScriptUsage`, and `ModuleNodeGuid` when addressing an existing node. For a script graph, preserve node GUIDs and use `ReadGraph` and `WriteGraph` on that script. Check the return value, compiled bindings, and read-back of the changed asset. Save and reopen when persistence matters.

## Verify centers, sprite reach, and rendered light

- **Simulation.** Identify the writer for position, its coordinate space, distribution and any update motion. A filled-disc radius limits the spawn-center positions at spawn. To make a claim about a later frame, measure positions at that simulation age, using a position read-back such as a matching native Niagara Sim Cache.
- **Sprite footprint.** A renderer expands each bound position using size, pivot and rendered orientation. The visible portion depends on the material's opacity, blending and depth. A sprite can display outside a spawn disk even if every center remains inside. Compare at the same simulation age and camera. Hold centers fixed while varying size, or register center positions and the circle to the same rendered frame. Check an actual edge against the same view without the effect. [Epic's Sprite Renderer reference](https://dev.epicgames.com/documentation/unreal-engine/render-module-reference-for-niagara-effects-in-unreal-engine#sprite-renderer)
- **Light.** Keep lighting, exposure, bloom and occluders fixed for a size or material-edge test. A luminous halo can spread beyond the sprite's opacity footprint. If judging light cast on the scene, use an unaffected baseline and a lit consumer frame that shows the receiving surface. Binding read-back or a Sim Cache alone cannot settle either pixel claim.

For a black or unchanged capture, follow the [shared capture diagnostic](../unreal-client-protocol/SKILL.md#verify-what-the-consumer-receives). Check the current system and emitter age, live particle count, enabled renderer and bound material in the intended view. A successful particle read with a blank image establishes simulation data only.

## Node Types in Graph Sections

| Encoded Name | UClass | Description |
|-------------|--------|-------------|
| `FunctionCall:<ScriptPath>` | UNiagaraNodeFunctionCall | Module/function call (asset module) |
| `FunctionCall:ScratchPad:<Name>` | UNiagaraNodeFunctionCall | ScratchPad (Local Module) reference |
| `Assignment` | UNiagaraNodeAssignment | Inline assignment |
| `CustomHlsl` | UNiagaraNodeCustomHlsl | Custom HLSL code |
| `ParameterMapGet` | UNiagaraNodeParameterMapGet | Read from parameter map |
| `ParameterMapSet` | UNiagaraNodeParameterMapSet | Write to parameter map |
| `NiagaraOp` | UNiagaraNodeOp | Math operation (OpName property) |
| `NiagaraNodeInput` | UNiagaraNodeInput | Input node |
| `NiagaraNodeOutput` | UNiagaraNodeOutput | Output node |

### Working with ScratchPad (Local Module) Scripts

Read `ScratchPadScripts` on the source system or emitter. For a local module, use `CreateScratchPadScript(SystemOrEmitter, ScriptName, Usage, ModuleUsageBitmask)` with `Usage` set to `Module` and the source's usage bitmask. Verify the created script's usage and actual object path before copying with `ReadGraph` and `WriteGraph`. Read back the target stage and verify that its `FunctionCall:ScratchPad:<Name>` resolves to the target's local copy.

## Important Notes

- **GUID Preservation**: When editing graphs with WriteGraph, preserve existing node `#guid` values to ensure correct diff matching.
- **Emitters are embedded**: Emitters inside a System are copies, not references. Access them via ObjectPath from the `[Emitters]` section.
- **ParticleAttributes are read-only**: They are derived from compiled scripts. To add/remove particle attributes, add/remove modules that write to `Particles.` namespace.
