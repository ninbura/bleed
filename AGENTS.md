# Working on Bleed

For humans and agents (Claude Code, Codex, and Antigravity all read this file). Keep this file under 8 KiB with zero `file:line` refs or broken paths; query live symbols and docs with `blood map` and `blood show` instead of copying inventories into markdown.

## Blood reference

Read the local Blood checkout (`~/repos/github/blood` by default) before writing or reviewing Blood code:

- Syntax, ownership, idioms, CLI, and `std` signatures: `skills/blood/SKILL.md`
- Style, naming, package layout, and visibility: `docs/style.md`
- Architecture invariants and review bar: `docs/invariants.md`
- Audio, Objective-C FFI, and native GPU UI: `pkg/audio/README.md`, `pkg/objc/README.md`, `pkg/ui/AGENTS.md`

## Maintainer lab notes

Maintainers keep planning, architecture, and workflow notes in `bleed-lab` (and personal machine/hardware notes in a separate private Forgejo repo).

- If a sibling `../bleed-lab/README.md` exists (such as inside a multi-repo T3 Code workspace) or `~/.config/bleed/lab-path` points to it, run `git -C <path> pull --ff-only` and read `<path>/README.md` before starting work. If `~/.config/bleed/private-lab-path` (or a tracked `bleed-lab-private` folder) is also present, pull and read its `README.md` too.
- Never copy lab contents, internal workflows, personal studio hardware details, LAN IPs, hostnames, or signing credentials into this public repo.

## Workflow and gates

Use a separate `--db` per worktree so concurrent branches never contend on a Blood store.

- **Inner loop:** edit and run targeted `blood test` (runs only reaching tests; fast).
- **Finish gate (once before opening a PR):**

```sh
blood check
blood lint
blood test
blood build <entry>   # once an executable package exists
```

## Architecture and Blood invariants

- **macOS-only, Blood-first:** routing engine, DSP/ring buffers, graph state, CLI, UI, tests, and repo tooling live in Blood (`package.blood` / `workspace.blood`), not ad-hoc `.sh` or `.py` scripts. Keep CI YAML thin.
- **Use Blood's batteries first:** check `std` and `pkg/` (`audio`, `objc`, `abi`, `ui`, `gpu`, `shader`, `color`, `config`, `log`, `metrics`, `verify`, `watch`) before hand-rolling helpers.
- **Zero `unsafe` in pure Blood packages:** keep core routing, ring-buffer, and UI state packages `caps: []` with no `std.Unsafe` so they compile and run tests cleanly on any dev host. Isolate Core Audio / Objective-C FFI (`allow_ffi: true`, `std.Unsafe`) strictly into dedicated macOS leaf packages. Keep any C-ABI shim for the optional `coreaudiod` `AudioServerPlugIn` `.driver` bundle minimal and crash-isolated. Never oversell FFI boundaries as sandboxed.
- **Effects at the edges:** keep the routing graph, channel maps, ring buffers, idle-flush logic, and canvas layout math pure. Put Core Audio hardware enumeration, process taps, clocks, virtual-device IPC, persistence, and windows behind typed `needs { ... }` services wired via `provide { ... }` at entry or in tests. Name services by their exact noun (never `*Service`, `*Backend`, or `*Provider`) and layers as `.Live`, `.Memory`, `.Sim`, `.Stub`, `.Null`, or `.Test`.
- **Real-time audio discipline:** Core Audio IOProc callbacks run on real-time threads—zero heap allocations, zero locks/mutexes, zero blocking syscalls, zero logging on the hot path. Explicitly drain/zero ring buffers on stream-idle transitions so playback restarts never emit stale samples.
- **Verify deeply, measure before optimizing:**
  - Stage UI tests headlessly via `ui.FakeShell` and `ui.Tape` before live Metal window tests.
  - Use property-based tests (`std.Tape`) and model checking (`pkg/verify`) for lock-free ring buffers, idle-flush state machines, and dynamic graph mutations.
  - Enforce `@budget(max_heap_allocs: 0)` in private test helpers for real-time audio callbacks and warm vein-canvas frames.
  - Profile with `blood profile` and `blood bench --compare` before optimizing; add no speculative fast paths.
- **Pre-alpha, zero back-compat:** delete superseded APIs and schemas cleanly along with callers, tests, and docs in one commit—no `@deprecated` shims or dead compat layers.
- **One canonical owner & three-round review stop:** extend the owning module instead of mirroring logic locally. If a PR keeps accumulating fixes past review round 3, stop patching and simplify or replace the approach.

## Style and naming

Follow Blood's `docs/style.md` (enforced with `blood-lint.json` `{"lexicon": true}`):

- Write `pub` on exported items and exported `pub struct` fields, and `priv` on hidden items and fields; never leave new helpers bare.
- No trailing `;`, no `let mut`, no `as` casts, no `/* */` comments.
- Declare `needs { ... }` and `fails { ... }` after `-> ReturnType`; avoid runtime-trapping `pub` constructors.
- Make illegal states unrepresentable: flat arenas with typed `Ordinal` IDs (no `Vec<Self>`), `@derive(Copy)` enums (`<= 64` B) over `bool` mode flags, `Option<T>` over sentinels.
- Use `Owner.Companion` naming, drop namespace stutter, and write `///` comments only for contracts the signature omits.

## Commits, PRs, and clean-room rules

- Commit subjects: `area: what changed`, lowercase. No AI `Co-authored-by` or attribution trailers.
- Keep PRs small and focused; one PR per change.
- **Clean-room implementation:** build exclusively from Apple's public Core Audio / `AudioServerPlugIn` / `AudioHardwareCreateProcessTap` documentation and clean-room code. Never reverse-engineer, disassemble, inspect, or copy code/assets from Rogue Amoeba's Loopback/ARK or GPL-licensed virtual audio drivers, and never use third-party trademarks or logos.
