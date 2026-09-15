# Haze3 compatibility branch

- Official upstream: https://github.com/Italink/UnrealClientProtocol
- Fork: https://github.com/fate-apple/UnrealClientProtocol
- Branch: `codex/ue6-compat`
- Upstream base: `7f0a56e27875b40259b46a7f2de33e7de7d2045f`
- Target engine source: UE6 `a18923e114cd9f9a5d7a811d57fa566630e0c062`.

## Local changes

The Editor module keeps KismetCompiler on UE5; on UE6 BlueprintGraph already contains its implementation and the viewport base requires an explicit EditorViewport dependency. MaterialGraphDiffer checks the engine major version as well as the minor version, so UE6.0 uses the shader-platform overload introduced in UE5.7. Generated binaries, intermediate files and Python caches are ignored.

The upstream license and domain skills are preserved. A successful build and a live reflection query cover installation; they do not establish that every graph editor or rendering operation is compatible. Haze3 owns the detailed runtime validation report and pins the tested plugin commit in its submodule entry.

## Updates

Fetch official changes from `upstream`, review and integrate them on a new compatibility change, rebuild against the intended engine, and run the consuming project's checks. Push the verified plugin commit to `origin` before updating Haze3's gitlink. Normal project initialization uses the pinned commit, not the newest branch head.
