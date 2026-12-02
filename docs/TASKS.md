# Initial Codex task queue

All tasks queued at plan creation; no reference captures or implementation verified.

| ID | Owner | Task | Prerequisites | Acceptance |
|---|---|---|---|---|
| R001 | REF | Pin OpenEmu release/tag/commit and inspect upstream source tree | none | immutable revision and source links |
| R002 | REF | Map Apple-specific framework and core dependencies | R001 | file-level inventory with evidence |
| R003 | REF | Enumerate screens, states, UI hierarchy and behavior | R001 | stable IDs and source paths |
| R004 | REF | Capture macOS screenshot and interaction corpus | R003, L001 | reproducible fixtures or explicit hardware blocker |
| L001 | RIGHTS | Audit source, assets, fonts, trademarks, core licenses | R001 | component-level reuse ledger |
| Q001 | QA | Define fixture manifest, parity ledger and capture test plan | none | schema and examples clearly synthetic |
| A001 | ARCH | Compare UI toolkits and platform replacements | R002, R004, L001 | representative-screen spike and ADR |
| A002 | ARCH | Define core/UI/library/platform contracts | A001 | reviewed boundaries and test interfaces |
| V001 | VIS | Measure component geometry, typography, colors and assets | R004, L001 | component spec traceable to fixtures |
| U001 | UI | Build library shell and first reference screen | A002, V001 | screenshot diff and interaction tests |
| D001 | LIB | Implement first library import/storage slice | A002, L001 | fixture import and persistence tests |
| E001 | CORE | Integrate first audited emulator core | A002, L001 | legal fixture runs and lifecycle tests |
| I001 | IO | Platform input/audio/rendering adapters | A002 | test harness and device evidence |
| Q002 | QA | Independent first vertical-slice validation | U001, D001, E001, I001 | review evidence and defect list |
| P001 | REL | Arch package and CI plan | A002 | reproducible build/install procedure |
 
Lead starts R001 and Q001; L001 begins once upstream revision is known. Hold production implementation until P2 gate. Expand tickets only from reference inventory. Every task must identify branch, owned paths and test evidence before review.

## W01 evidence update — 2026-12-02
- R001: REVIEW — [pinned reference inventory](REFERENCE_INVENTORY.md), full SHA and complete recursive tree inspected. Independent acceptance pending.
- Q001: REVIEW — [fixture contract](FIXTURE_CONTRACT.md), synthetic example only. Independent acceptance pending.
- R002/R003/L001: READY for preparatory source review; lead confirms R001 before formal acceptance.
- R004: BLOCKED pending rights clearance, macOS capture access and R003. No captures obtained in this session.
- P2 and production coding remain gated. Next pass: source-body/framework decomposition and license ledger.
