# Codex team operating model

Mission: OpenEmu pixel-level and functional parity on Linux, exclusively. Lead owns task scheduling; specialists own bounded outputs; independent QA approves evidence, not implementation authors. These are role instructions, not a claim that subagents are installed.

| ID | Role | Exclusive ownership | Deliverable | Depends on |
|---|---|---|---|---|
| LEAD | Program/integration lead | roadmap, task ledger, integration | prioritized tickets, merge plan | none |
| REF | Reference archaeologist | reference manifest, screen/state inventory | pinned source, screenshots, interaction traces | none |
| RIGHTS | License reviewer | license and provenance ledger | reuse decisions per asset/core | REF inventory |
| ARCH | Systems architect | ADRs, interfaces, toolkit spikes | framework map, API contracts | REF, RIGHTS |
| VIS | Visual systems engineer | tokens, assets, component specs | measured geometry, typography and colors | REF, RIGHTS |
| UI | UI engineer | shell and widgets | sidebar, toolbar, grid/list, menus, dialogs | ARCH, VIS |
| LIB | Library engineer | ingestion, catalog, storage | import, metadata, search, collections, migration | ARCH, RIGHTS |
| CORE | Emulation integration engineer | core adapters and lifecycle | core discovery, launch, pause, reset, save/load | ARCH, RIGHTS |
| IO | Linux platform engineer | input, audio, graphics, windowing adapters | controller mappings, frame/audio transport, Wayland/X11 | ARCH |
| PREF | Preferences engineer | settings and controller configuration UI | reference-equivalent preferences | UI, IO |
| QA | Independent parity engineer | fixtures, tests, evidence, defect ledger | screenshot diffs and interaction results | REF; continuous |
| REL | Packaging/release engineer | CI, packages, release manifest | reproducible Arch package and validation | ARCH; final QA |

## Dispatch protocol
Lead assigns task ID, role, exact scope, owned paths, prerequisites, reference IDs, acceptance tests and expected evidence. Specialist reads root AGENTS.md and this document before work; inspect actual repository state and upstream references. Return changed paths, commands/results, unresolved issues, provenance and next dependencies. Never fabricate captures or test results. No two active tasks may own the same file; shared contracts are frozen by ARCH and changed through lead-reviewed ADRs. Use isolated branches/worktrees where supported. Integrate small reviewed commits; do not merge a failed gate or unrelated feature. QA must be separate from implementation, even when a single Codex session must execute roles sequentially. If subagents are available, dispatch bounded parallel tasks; otherwise execute the same role cards sequentially. No autonomous background execution is assumed.

## Role handoff template
Task ID / role / inputs and pinned revisions / owned paths / outputs / commands and results / parity evidence / rights decision / blockers / next task. Record status as queued, active, blocked, review, or accepted. Only LEAD advances phase after QA evidence and rights clearance.

## First wave
Parallel REF upstream source inventory, RIGHTS preliminary license inventory, QA reference fixture schema. Lead records gaps. ARCH can survey alternatives but cannot select toolkit until representative screenshot evidence and rights review. Do not start production application code during planning.
