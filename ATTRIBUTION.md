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

This fork of `tumourlove/monolith` branches from tag **v0.20.3** (`5913ce8`) and preserves the
upstream `LICENSE` (MIT, © 2026 tumourlove) verbatim. Changes authored here, delineated from
the base:

### `feat/nested-state-machine-ops` — nested state-machine population

Upstream's AnimGraph state ops resolve `machine_name` against **top-level** state machines only
(`FindStateMachineGraphByName` / `FindSMGraphByName` walk `ABP->FunctionGraphs` and match direct
`UAnimGraphNode_StateMachine` nodes). A state machine authored **inside a state's inner graph** —
e.g. a turn-in-place SM nested in a locomotion SM's `Idle` state — was therefore unreachable: the
nested SM *shell* authored fine but could not be **populated** (`add_state_to_machine`,
`add_transition`, `set_transition_rule`, `set_anim_entry_state`, … all returned "State machine
'…' not found in ABP"), and `get_state_machines` reported only the top-level machine.

This addition introduces **context-driven nested resolution**, backward-compatible by
construction — with no nesting context supplied, resolution is byte-for-byte the original
top-level path.

- **`Source/MonolithAnimation/Private/MonolithAnimationActions.cpp`**
  - New helpers `GetStateMachineNodeTitle`, `ResolveParentStateInnerGraph`,
    `ResolveStateMachineGraphEx` (the single resolution chokepoint) and a recursive
    `EmitStateMachineJson`.
  - Two **optional** params — `parent_graph` (the top-level SM containing the nesting state)
    and `parent_state` (the state whose inner graph holds the nested SM) — added to
    `add_state_to_machine`, `add_conduit`, `add_transition`, `set_transition_rule`,
    `get_transition_rule`, `remove_anim_state`, `set_anim_entry_state`,
    `remove_anim_transition`. When `parent_state` is set, `machine_name` names the **nested**
    machine; when absent, behaviour is unchanged.
  - `create_state_machine` gains the same context: with `parent_state`, it spawns a **named**
    state machine into that state's inner graph (a nested shell) rather than the top-level graph.
  - `get_state_machines` now **recurses** into nested SMs; nested entries carry
    `parent_machine` / `parent_state` / `nesting_depth` (top-level entries keep their shape).
- **`Source/MonolithAnimation/Private/MonolithAbpWriteActions.cpp`**
  - `set_state_animation` gains `parent_graph` / `parent_state` (new `ResolveSMGraphNested`) so a
    nested state's animation can be set.
  - `ResolveTargetGraph`'s `state_name` search now recurses (`FindStateByNameRecursive`), so
    `add_anim_graph_node`, `connect_anim_graph_pins`, `set_anim_graph_node_property` and
    `add_variable_get` can target states living inside a nested state machine via their existing
    `state_name` param.

No upstream behaviour changes when the new context params are omitted. `LICENSE` unchanged.
