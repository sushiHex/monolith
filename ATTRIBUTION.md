# Attribution

## Concept Inspiration

**Codeturion** — [unreal-api-mcp](https://github.com/Codeturion/unreal-api-mcp)

The `unreal-api-mcp` project by Codeturion pioneered the concept of exposing Unreal Engine
API documentation and source intelligence through MCP tooling. Monolith's `MonolithSource`
module reimplements this functionality from scratch in C++/Python but credits Codeturion for
the original idea and approach. The original project is licensed under PolyForm Noncommercial
and is not bundled or derived from — only the concept is carried forward.

## Original tumourlove Servers

Monolith consolidates the following original MCP servers and C++ plugins, all authored by
tumourlove and now unified into this single package:

### Python MCP Servers (Replaced)
- `unreal-blueprint-mcp` — Blueprint graph inspection (5 tools)
- `unreal-editor-mcp` — Editor automation and build management (11 tools)
- `unreal-material-mcp` — Material creation and editing (46 tools)
- `unreal-niagara-mcp` — Niagara particle system authoring (70 tools)
- `unreal-animation-mcp` — Animation sequence and montage editing (62 tools)
- `unreal-config-mcp` — Config/INI resolution and search (6 tools)
- `unreal-source-mcp` — Engine source code indexing and search (9 tools)
- `unreal-project-mcp` — Project-wide asset indexing and search (17 tools)

### C++ Plugins (Absorbed)
- `BlueprintReader` — 5 UFUNCTIONs for blueprint graph data extraction
- `MaterialMCPReader` — 13 UFUNCTIONs for material graph inspection
- `AnimationMCPReader` — 23 UFUNCTIONs for animation asset introspection
- `NiagaraMCPBridge` — 39 UFUNCTIONs across 7 classes for Niagara system access

**Total: 231 original tools folded in — and vastly expanded since. Monolith today exposes 1,387 actions through 29 namespace-dispatch MCP tools.**

## Fork Additions (sushiHex)

This fork of `tumourlove/monolith` branches from tag **v0.20.3** and preserves the upstream
`LICENSE` (MIT, © 2026 tumourlove) verbatim. Changes authored here, delineated from the base:

### `fix/batch-retarget-preconditions`
Hardening of `animation.batch_retarget_animations`
(`Source/MonolithAnimation/Private/MonolithAnimationActions.cpp`):

- **Overwrite access-violation fix (load-bearing).** With `overwrite:true` against existing
  outputs, the editor crashed (`EXCEPTION_ACCESS_VIOLATION` in `IKRigEditor`). Root cause:
  Epic's `UIKRetargetBatchOperation::OverwriteExistingAssets` force-deletes the stale output
  package *while the batch run is still iterating* IKRigEditor's asset containers — mutating a
  container mid-`ranged-for` (`SparseArray.h` "Container has changed during ranged-for
  iteration" ensure) and then dereferencing freed memory. The fork deletes stale outputs
  **before** the run and leaves `Context.bOverwriteExistingFiles = false`, so the engine never
  takes its unsafe mid-run force-delete path. A pre-delete that *fails* (output open in an
  editor tab, read-only, or checked out) is surfaced as a structured error rather than
  swallowed, so the run can't silently bake to a uniquified `Name_1` beside the stale asset.
- **Precondition validation.** The target IK Rig's retarget root must be set; the failure
  names the real remediation — recreate the target IK Rig via `create_ik_rig` with its
  `pelvis_bone` parameter, since the retarget root is only settable at rig creation (there
  is no post-creation action that sets it).
- **Static-bake tripwire.** After the bake, each created output is paired to the source that
  produced it and sampled across its full (non-root) bone set; only a *globally* frozen
  output — static while its own source animates — fails loudly. Partial retargets that move
  a subset of bones (e.g. arms-only) still pass. The sampler uses the non-deprecated
  `UAnimPoseExtensions` batched interval path.
- **Docstring.** Documents that a chain *mapping* is not per-chain FK *settings*, and the
  overwrite hazard.

