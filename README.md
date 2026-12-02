# retro_lab

A Linux-native reimplementation of OpenEmu. Our sole mission is pixel-level visual fidelity and behavioral parity with the reference application. No unrelated retro gaming tools or redesigns.

Reference: https://github.com/OpenEmu/OpenEmu. Pin a reference release and capture macOS screenshots before implementation. Reproduce the library, sidebar, toolbar, grid/list views, preferences, controller mapping, import flows, play window, save states and core management.

Rust-first; Arch Linux x86-64 first, then ARM64. Support Wayland and X11. Select the UI toolkit by measured fidelity. Reuse audited emulator cores. Preserve required upstream notices, audit assets and core licenses, and maintain distinct project identity without claiming official affiliation.

Every screen requires a reference fixture, reproducible Linux capture, image diff and functional test. Record scaling, fonts, color profile, window size and theme. Report discrepancies; do not claim pixel parity until demonstrated.

See AGENTS.md for execution rules.
