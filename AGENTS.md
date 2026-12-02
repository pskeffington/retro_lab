# Agent mandate

The only goal is OpenEmu visual and functional parity on Linux. Reject unrelated work.

## Work order
1. Reference agent: pin upstream tag and commit; inventory screens, controls, states, geometry, typography, colors, assets, interactions and core interfaces. Capture lawful reference screenshots at fixed sizes and scales on macOS; never invent missing references.
2. Licensing agent: inspect upstream license, asset provenance, trademarks and each core license before reuse. Preserve notices; substitute independently created assets where necessary. No bundled unauthorized games, BIOS or artwork.
3. Architecture agent: map Apple frameworks to Linux equivalents. Compare Rust UI stacks using a representative screen and screenshot diffs before selecting. Document decisions.
4. UI agent: implement sidebar, toolbar, library grid/list, inspector, import and empty states, menus, preferences, controller configuration, gameplay window and save states in reference order. Match dimensions, spacing, fonts, colors, shadows, focus, hover, keyboard and accessibility behavior. No creative redesign.
5. Core agent: implement lifecycle, input, audio, rendering, save states and game import using audited upstream components. Isolate platform-specific code.
6. QA agent: maintain per-screen parity ledger and image-diff fixtures with reference version, viewport, DPI, theme and color profile. Compare exact pixels and perceptual metrics; separate platform-rendered chrome and font rasterization differences, never conceal them. Test interactions and emulator behavior. Review independently before merge.
7. Release agent: package Arch Linux x86-64 first; validate Wayland/X11 and ARM64 subsequently. Do not claim parity without evidence.

## Deliverables
Create reference inventory, dependency/license matrix, architecture decision records, screen-by-screen parity ledger, reproducible screenshot harness and functional tests before expanding implementation. Use Git commits and reviewable PRs. Keep all work tied to a named OpenEmu reference feature. No independent driver, benchmarking, preservation or launcher projects unless strictly necessary for parity.

## Required dispatch documents
Read [team operating model](docs/AGENT_TEAM.md), [roadmap](docs/ROADMAP.md), [parity protocol](docs/PARITY_PROTOCOL.md), and [initial task queue](docs/TASKS.md) before dispatching work. Start R001 and Q001, then L001. Planning and reference acquisition precede production code. Where subagents are unavailable, perform role assignments sequentially and preserve independent review artifacts.
