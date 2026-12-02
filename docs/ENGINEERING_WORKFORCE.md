# Linux OpenEmu engineering workforce

Status: proposed specialist expansion, 2026-12-02. Existing AGENTS.md, AGENT_TEAM.md, TASKS.md and ROADMAP.md remain authoritative for dispatch and gates. This document refines their roles, not a claim of deployed agents. Mission: visual and behavioral parity with pinned OpenEmu on Linux, Rust-first, Arch x86-64 first, Wayland/X11, ARM64 subsequently.

## Specialist register

| ID | Specialist | Parent role | Proposed owned boundary | Acceptance evidence |
|---|---|---|---|---|
| ENG01 | Chief engineer | LEAD | integration and task ledger | dependency graph and reviewed gates |
| ENG02 | Reference engineer | REF | reference manifests | pinned source and macOS captures |
| ENG03 | Systems architect | ARCH | ADRs and contracts | reviewed toolkit and core-host spikes |
| ENG04 | Licensing engineer | RIGHTS | provenance ledger | per-component reuse decisions |
| ENG05 | Visual systems engineer | VIS | design tokens and measurements | reference-linked geometry |
| ENG06 | Linux UI engineer | UI | desktop shell | screenshot and interaction diffs |
| ENG07 | Game library engineer | LIB | catalog and import domain | import/search/restart tests |
| ENG08 | Digital asset engineer | VIS | artwork cache and asset pipeline | rights-cleared assets and cache tests |
| ENG09 | Preferences engineer | PREF | settings UI | settings round-trip and reference traces |
| ENG10 | Database engineer | LIB | persistence and migration | transactional recovery and migration tests |
| ENG11 | Emulation core engineer | CORE | core adapters | lawful fixture boot and compatibility ledger |
| ENG12 | FFI/IPC engineer | CORE | ABI and supervised host | handshake, crash and timeout tests |
| ENG13 | Graphics engineer | IO | video transport and presentation | frame pacing and scaling evidence |
| ENG14 | Audio/DSP engineer | IO | audio transport and resampling | underrun and A/V sync measurements |
| ENG15 | Controller engineer | IO | device discovery and mappings | keyboard/gamepad/hotplug evidence |
| ENG16 | Session engineer | CORE | runtime state machine | transition and shutdown tests |
| ENG17 | Save-state engineer | CORE | saves and snapshots | round-trip, mismatch and recovery tests |
| ENG18 | QA engineer | QA | independent parity fixtures | reproducible diffs and regression report |
| ENG19 | Performance engineer | QA | profiling harness | frame-time distribution, latency, CPU/RSS |
| ENG20 | Security engineer | QA | threat model and adversarial tests | parser fuzzing, isolation and dependency findings |
| ENG21 | Linux release engineer | REL | CI and packaging | clean install on target Linux sessions |
| ENG22 | Code maintainer | LEAD | review and documentation | review record, API docs and reproducible commands |

## Architecture target (candidate only)

Rust desktop shell -> application commands/events -> library domain and persistence; application session -> versioned core host -> audited emulator adapters. Frame and audio transport feed platform presentation; input events flow through controller mappings into core host. Keep UI responsive, never block its thread on core operations. Evaluate SDL, PipeWire-compatible audio, Linux controller interfaces and graphics backends through ADRs, not mandatory dependencies. Compare Qt6, GTK4, Slint and custom rendering using identical reference fixtures. Do not rewrite emulator cores unless demonstrated necessary. Consult https://github.com/OpenEmu/OpenEmu and https://github.com/OpenEmu/OpenEmu-SDK; pin exact revisions in R001 before attributing source-level behavior. Audit upstream/core licenses individually, no unauthorized ROMs/BIOS/artwork, no official-affiliation claims.

## Dispatch waves and gates

| Pass | Existing tasks / owners | Deliverable and acceptance | Status |
|---|---|---|---|
| W01 | R001, Q001 / ENG02, ENG18 | immutable upstream revision and fixture schema; capture gaps explicit | READY |
| W02 | R002-R004, L001 / ENG02, ENG04, ENG05 | source mappings, macOS screen corpus, rights ledger; lawful captures at fixed viewport/DPI | NOT STARTED |
| W03 | A001-A002 / ENG03, ENG12-15 | toolkit comparison, core ABI spike, frozen contracts; reviewer signs ADRs | NOT STARTED |
| W04 | U001, D001 / ENG06-10 | shell and library vertical slice; import restart and screenshot diffs | NOT STARTED |
| W05 | E001, I001 / ENG11-17 | first audited core, keyboard/gamepad, video/audio, pause/reset/save/load and crash recovery | NOT STARTED |
| W06 | Q002 / ENG18-20, ENG22 | independent end-to-end parity report; faults recorded, critical defects block progression | NOT STARTED |
| W07 | P001 and subsequent roadmap P6-P8 / ENG21, ENG18 | clean Arch installation, Wayland/X11 evidence, broader platform coverage and ARM64 validation | NOT STARTED |

W04 and W05 may proceed concurrently only after W03 interface freeze. First core candidate NES using rights-cleared homebrew/test ROMs; selection is provisional pending core license/ABI review. Initial release not equivalent to full OpenEmu parity. Additional systems follow verified upstream feature inventory.

## Agent operating rules

Lead issues one bounded task per role with exact paths, dependency IDs, source revision, feature IDs, applicable error codes, acceptance checks and evidence destination. Roles above refine existing parent role authority; no simultaneous ownership of a path. Use separate branches/worktrees; shared interfaces require ADR review. QA/security/maintainer review must be separate from authoring, sequential if only one Codex session exists. No production implementation until P2 exit. For each pass report commit, commands, raw test outputs, capture manifest, known discrepancies and blockers. On failure preserve prior accepted work, log defect, return task to READY/BLOCKED. No invented test results, approvals, installed agents or parity claims. Proposed thresholds must be calibrated and approved against measured reference hardware; record frame-time percentiles, underruns and A/V drift rather than claiming subjective smoothness.

## Next Codex instruction

Read AGENTS.md and all linked docs. Execute R001 and Q001 first. Record upstream tag/commit, source tree inventory and reference fixture schema, then enable L001. If macOS capture host is unavailable mark R004 BLOCKED; perform independent source and rights inventory without bypassing P2. Report evidence before starting application code.
