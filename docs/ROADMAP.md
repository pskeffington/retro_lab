# Delivery roadmap

Single goal: reproduce OpenEmu on Linux. No generic retro lab features. Schedule by evidence, not calendar promises.

| Phase | Work | Exit gate |
|---|---|---|
| P0 planning | agent roles, task ownership, reference protocol | lead approves task graph; no app code |
| P1 reference | pin upstream commit/release, capture macOS reference screens and interactions, map source dependencies and licenses | reference manifest, screen inventory, rights ledger; missing items marked blocked |
| P2 feasibility | compare Rust UI candidates on representative library screen; map AppKit/Core Data/audio/input/core interfaces; define storage and adapter contracts | measured screenshot and interaction spike, reviewed ADRs, viable core adapter |
| P3 shell | window geometry, toolbar, sidebar, grid/list, selection, focus, menus, empty states | independent per-component screenshot tests |
| P4 library | import, console detection, metadata, collections, search, persistence, error states | reference-equivalent interaction traces and restart tests |
| P5 play | one audited core vertical slice, gameplay window, input, sound, video, pause/reset/save state | legal test fixture runs on Linux, no unverified parity claim |
| P6 breadth | remaining reference cores/platforms, preferences, controller mapping, state management and edge cases | parity ledger for every inventoried feature; unsupported items explicit |
| P7 integration | Wayland/X11, scale factors, performance, accessibility, packaging | clean install and reproducible tests on Arch x86-64 |
| P8 release | independent full review, ARM64 validation, notices and known limitations | no critical defects; exact-pixel claims limited to verified captures |

## Proposed architecture (not yet selected)
Rust workspace with shell/UI, library domain, persistence, core host, platform adapters, and QA harness. Keep native rendering and emulator APIs isolated. Evaluate toolkit choices against reference fidelity before locking dependencies. Core adapters may use C/C++ FFI or subprocesses where appropriate. No new emulator or kernel driver unless necessary for verified parity.

## Dependency chain
P0 -> P1 -> P2 -> P3/P4/P5 (parallel only after interfaces freeze) -> P6 -> P7 -> P8. QA and rights review span all phases. No release by deadline alone.
