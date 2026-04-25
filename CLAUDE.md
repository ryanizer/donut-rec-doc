# Donut Recursive Documentation Plan

This document describes the plan for recursively documenting the donut
codebase via nested `CLAUDE.md` files. It is a planning artifact — the
per-directory docs described below are not yet written.

## Goal

Produce deep, architecture-level `CLAUDE.md` files at each documented
directory so a future Claude session landing in any directory can orient
itself without re-reading the full source tree. Each doc covers the
directory's role, files, public API, cross-file relationships, and
gotchas.

## Scope

Included:

- `src/` — all subdirectories (`app/`, `core/`, `engine/`, `render/`) down
  to leaves.
- `shaders/` — including `shaders/passes/`.
- `include/donut/` — headers are folded into the paired `src/` (and
  `shaders/`) docs; no separate `CLAUDE.md` is placed inside `include/`.

Excluded (explicitly out of scope):

- `nvrhi/`, `ShaderMake/` (submodules / vendored tools)
- `thirdparty/`
- `scripts/`, `cmake/`, `tests/`, `doc/`
- `include/donut/**/CLAUDE.md` (no CLAUDE.md files under include/)

The root `CLAUDE.md` may briefly mention excluded directories in a single
line each for context, but does not recurse into them.

## Placement

`CLAUDE.md` files live only in `src/` subdirectories, `shaders/`
subdirectories, and the repo root. Headers from `include/donut/<x>/` are
documented inside the paired `src/<x>/CLAUDE.md` (or `shaders/CLAUDE.md`
for shader headers).

## Directory pairing (src ↔ include/donut)

| CLAUDE.md location | Source files | Paired headers |
|---|---|---|
| `src/core/chunk/CLAUDE.md` | `src/core/chunk/*` | `include/donut/core/chunk/*` |
| `src/core/math/CLAUDE.md` | `src/core/math/*` | `include/donut/core/math/*` |
| `src/core/vfs/CLAUDE.md` | `src/core/vfs/*` | `include/donut/core/vfs/*` |
| `src/core/CLAUDE.md` | `src/core/*.cpp` | `include/donut/core/*.h` (top-level) + child summaries |
| `src/app/aftermath/CLAUDE.md` | `src/app/aftermath/*` | (own files; reference `include/donut/app/AftermathCrashDump.h` as public interface) |
| `src/app/dx11/CLAUDE.md` | `src/app/dx11/*` | (own files; reference `include/donut/app/DeviceManager_DX11.h`) |
| `src/app/dx12/CLAUDE.md` | `src/app/dx12/*` | (own files; reference `include/donut/app/DeviceManager_DX12.h`) |
| `src/app/streamline/CLAUDE.md` | `src/app/streamline/*` | (own files; reference `include/donut/app/StreamlineInterface.h`) |
| `src/app/vulkan/CLAUDE.md` | `src/app/vulkan/*` | (own files; reference `include/donut/app/DeviceManager_VK.h`) |
| `src/app/CLAUDE.md` | `src/app/*.cpp` | `include/donut/app/*.h` + child summaries |
| `src/engine/CLAUDE.md` | `src/engine/*` | `include/donut/engine/*` |
| `src/render/CLAUDE.md` | `src/render/*` | `include/donut/render/*` |
| `src/CLAUDE.md` | — | embeds summaries of `app/`, `core/`, `engine/`, `render/` |
| `shaders/passes/CLAUDE.md` | `shaders/passes/*.hlsl` | (own files; cite `#include`s only) |
| `shaders/CLAUDE.md` | `shaders/*.hlsl` + `DonutShaders.cfg` | `include/donut/shaders/*` (all `.hlsli`/`_cb.h`) + passes summary |
| `/CLAUDE.md` | — | top-level project overview; links to `src/` and `shaders/` |

## Build order (bottom-up)

1. `src/core/{chunk,math,vfs}/CLAUDE.md`
2. `src/core/CLAUDE.md`
3. `src/app/{aftermath,dx11,dx12,streamline,vulkan}/CLAUDE.md`
4. `src/app/CLAUDE.md`
5. `src/engine/CLAUDE.md`, `src/render/CLAUDE.md`
6. `src/CLAUDE.md`
7. `shaders/passes/CLAUDE.md`
8. `shaders/CLAUDE.md`
9. `/CLAUDE.md` (replaces this plan document)

## Per-doc template

Every `CLAUDE.md` (except the repo root, which is a project overview)
uses these H2 sections:

- **Overview** — 1-2 paragraphs: directory purpose, role in donut,
  key dependencies.
- **Files** — one subsection per source file and per paired header:
  - Path (e.g. `src/core/chunk/chunkFile.cpp`)
  - Purpose
  - Key types / classes / free functions with brief signatures
  - Public API surface
  - Notable implementation details
- **Cross-file relationships** — how files in the directory
  collaborate (ownership, lifetime, threading).
- **Children** (only for parents) — 1-3 sentence distilled blurbs
  for each child directory, plus a relative link to the child's
  `CLAUDE.md`.
- **Gotchas / conventions** — non-obvious invariants, allocation
  rules, serialization formats, coordinate conventions, register
  layouts, etc. Only included when genuinely present in the code.

Style rules:

- No emojis.
- Cite file paths with line numbers (e.g.
  `src/core/chunk/chunkFile.cpp:42`) for specific claims.
- Do not speculate; document only what is in the code.
- Aim for a document a developer can read cold.

## Execution strategy

- Work on branch `claude/plan-session-LhVC9`.
- Commit after each major section (core, app, engine/render, shaders,
  root) — roughly 5 commits.
- Push to origin at the end.
- No PR unless explicitly requested.
- Parallel subagent execution was attempted first but hit systemic
  `Stream idle timeout` errors (11/11 attempts failed with zero files
  written). Subsequent runs should use **serial main-thread execution**
  — Claude reads each directory's files and writes its `CLAUDE.md`
  directly, one directory at a time in the build order above.

## Decisions captured (from planning conversation)

- **Placement**: only in `src/` and `shaders/` directories.
- **Root doc**: yes — a top-level `CLAUDE.md` aggregating
  `src/`/`include/`/`shaders/`.
- **Shader pairing**: `include/donut/shaders` headers are documented
  only at `shaders/CLAUDE.md`; `shaders/passes/CLAUDE.md` documents
  only its `.hlsl` files and references includes.
- **Depth**: deep (architecture + APIs), not concise or medium.
- **App subdirs without parallel include dirs**: each gets its own
  `CLAUDE.md` documenting its own files.
- **Aggregation**: parent `CLAUDE.md` embeds 1-3 sentence distilled
  child summaries, not just links.
- **Non-src/include/shaders dirs**: not documented; root `CLAUDE.md`
  may mention them in one line.
