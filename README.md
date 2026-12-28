# Bleed

Low-latency macOS audio router and on-demand virtual device patchbay written in [Blood](https://blood-lang.org).

Targets macOS 14.2+ (Apple Silicon).

## Goals

- **Sub-10 ms direct routing:** Uses Apple's native Core Audio Process Tap (`AudioHardwareCreateProcessTap`) to tap per-app audio and route directly to physical outputs without forcing an unnecessary virtual-device hop.
- **Conditional virtual devices:** Creates and exposes lightweight virtual audio devices/channels only when a route actually needs another app to select them as an input.
- **Zero-glitch buffers:** Lock-free ring buffers with explicit idle-drain and zeroing semantics so restarting playback never leaks stale samples, verified with `@budget(max_heap_allocs: 0)` real-time audio budgets.
- **Vein-canvas native GUI:** GPU-rendered artboard built on Blood's `pkg/ui` where sources sit at the center and branch left and right as live-pulsing veins to physical outputs and on-demand virtual devices.

## Status

Early scaffolding.

## License

Dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option. Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in Bleed is dual-licensed as above, without any additional terms or conditions.

The **Bleed** name, logos, icons, and official visual brand assets are excluded from the code license; see [TRADEMARK.md](TRADEMARK.md).

Bleed is an independent clean-room project written from scratch in Blood using public Apple Core Audio APIs, and is not affiliated with or endorsed by Rogue Amoeba Software or any other audio software vendor.
