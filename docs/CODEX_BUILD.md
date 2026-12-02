# Codex build directive — Retro Lab

## Objective and authority
Deliver a native Linux application reproducing OpenEmu v2.4.1 library and gameplay experience. Target Arch Linux x86-64 first, Wayland and X11, then ARM64. Rust-first. Reference commit 0c74f7d3cd6675d89b4334b952b333b85b51e2e6. Read root AGENTS.md, TASKS.md, ENGINEERING_WORKFORCE.md, REFERENCE_INVENTORY.md, FIXTURE_CONTRACT.md, FEATURE_PARITY.md, ERROR_HANDLING.md and ROADMAP.md. Existing P1/P2 gates remain binding. Execute locally; do not stop at producing another plan. Do not represent unexecuted tests as successful.

## B00 — checkout and environment (LEAD/REL)
Run from a Linux terminal:
```sh
git clone https://github.com/pskeffington/retro_lab.git
cd retro_lab
git status --short
git rev-parse HEAD
uname -a
cat /etc/os-release
printf 'session=%s\n' "${XDG_SESSION_TYPE:-unknown}"
rustc -Vv
cargo -V
cc --version
pkg-config --version
git --version
```
If checkout already exists, inspect it instead of cloning over it. Preserve local changes; create an isolated worktree/branch from current authorized baseline. On Arch inspect missing prerequisites; suggested base packages are base-devel, git, rustup, pkgconf, cmake, clang. Use distro-approved installation with user permission; do not run unattended privileged upgrades. Install toolkit/audio/graphics development packages only after ADR or bounded spike selection. Pin Rust toolchain and dependency versions after checking compatibility. Record host/GPU/session/toolchain and commands in evidence/B00.md. Never embed credentials or private paths in public logs.

## B01 — reference and rights (REF/RIGHTS/QA)
```sh
git clone --no-checkout https://github.com/OpenEmu/OpenEmu.git ../openemu-reference
git -C ../openemu-reference checkout --detach 0c74f7d3cd6675d89b4334b952b333b85b51e2e6
git -C ../openemu-reference rev-parse HEAD
git -C ../openemu-reference ls-tree -r HEAD
git -C ../openemu-reference show HEAD:.gitmodules
```
Read actual source bodies, XIB layouts, project linkage and SDK contracts, not merely filenames. Produce docs/FRAMEWORK_CROSSWALK.md, docs/REFERENCE_SCREENS.md and docs/LICENSE_MATRIX.md with immutable source links, symbols and license/reuse disposition. Audit nested core dependencies before fetching/building them. Verify R001/Q001 and record independent review. On macOS capture approved empty library, populated grid/list, preferences, controller and gameplay states with exact fixture manifest and PNG hashes. No copyrighted ROMs/BIOS/artwork in repo. If capture host unavailable, mark R004 blocked and continue only independent inventory, rights review and environment work. P1 remains open; no production code.

## B02 — feasibility and contracts (ARCH/VIS/CORE/IO)
After P1 acceptance, compare Qt6, GTK4, Slint and custom rendering against the same reference library fixture. Put isolated throwaway spikes under spikes/; record launch, screenshot, text metrics, keyboard focus/accessibility, Wayland/X11 and build dependency results. Select via reviewed ADR, not preference. Audit NES candidate adapters (pinned Nestopia/FCEU references in inventory); choose one based on license, portable ABI, deterministic test fixture and build evidence. Evaluate supervised core subprocess, versioned bounded IPC and shared frame/audio buffers; subprocess alone is not a sandbox. Define frame stride/format, audio sample format/rate, input events, lifecycle and error contracts; define SQLite transactions and staged import recovery. Produce docs/adr/ and reviewed API contract before P2 acceptance. No production workspace until gate.

## B03 — native workspace (ARCH/LEAD)
After P2 acceptance, create root Cargo.toml (workspace resolver appropriate to selected edition), rust-toolchain.toml, Cargo.lock, .gitignore, and crates: retro-app (binary), retro-ui, retro-domain, retro-library, retro-core-api, retro-core-host, retro-platform, retro-qa. Names are proposed and may be refined via ADR. Keep emulator adapter implementation in cores/<approved-core>; package resources separately. Domain types must not depend on UI; core API must not depend on native toolkit. Avoid cyclic dependencies, global mutable session state, unbounded queues, UI-thread blocking and unnecessary unsafe. Every unsafe FFI boundary documents ownership, lifetime, alignment, thread affinity and error semantics. Create each crate with cargo new --lib or --bin as appropriate and register it in workspace; do not overwrite existing crates. Establish runnable application entry and fake core for transport tests only, clearly labeled non-emulator.

## B04 — shell and library (UI/VIS/LIB/PREF)
Implement reference-driven toolbar, sidebar, library grid/list, empty/populated states, selection, search, collections, file import and settings. Match measured layout and interactions, no redesign. Use local XDG data/config/cache directories; transactional metadata; preserve source media by default. Test duplicate import, invalid file, cancellation, interrupted staging, restart and migration. Store assets with verified provenance; do not silently fetch cover art. Produce screenshot harness and parity ledger tied to actual fixture IDs.

## B05 — first playable core (CORE/IO)
Build one audited portable NES adapter; no dummy gameplay presented as real. Boot rights-cleared homebrew/test ROM with digest. Implement discover/load/start/pause/resume/reset/stop, frame presentation, audio, keyboard and controller mappings, hotplug, battery saves and save-state round trip. Use explicit legal transitions, monotonic timing, bounded queues, generation IDs and supervised shutdown. Verify unsupported state versions, invalid ROMs, crash, timeout, audio device removal and recovery without database or save corruption. Record actual frame/audio timing, underruns and input evidence; calibrate performance thresholds from measured hardware. Do not bundle unapproved BIOS/ROMs.

## B06 — build, test and package (QA/REL)
After workspace exists, run from root:
```sh
cargo fmt --all -- --check
cargo check --workspace --locked
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo test --workspace --locked
cargo build --workspace --release --locked
cargo run --locked -p retro-app --release
```
Adjust package command only if ADR changes names. Generate lockfile before locked checks. Add CI with pinned toolchain and explicit system dependencies; run headless tests separately from physical display/audio/input acceptance. Build Arch PKGBUILD in clean non-root build environment after packaging review; run makepkg --verifysource and makepkg --syncdeps only with approved dependencies, then install in disposable test environment with permission. Verify desktop entry, icons, launch, import, play, shutdown and uninstall behavior on Wayland and X11. ARM64 comes later; do not infer runtime from cross-compile. Log command exit status, commit, toolchain, fixture hashes and artifacts in evidence/; redact secrets. Independent QA and maintainer review required. No release or pixel-perfect claim on partial tests.

## Dispatch and stop conditions
LEAD maps tasks to existing R/Q/L/A/V/U/D/E/I/P IDs; one owner per file, bounded worktrees, reviewable commits. Run independent roles sequentially if no subagent support. On failed gate preserve last accepted state, log defect and next corrective command; never skip gate. Update TASKS.md with actual status and evidence, commit scoped changes, and report branch/commit, changed files, executed commands/results, actual screenshots/runtime, blockers and next executable task. First target is a real playable NES vertical slice from library import to gameplay and persisted save, not full system parity. Expand only after Q002 and phase gates.

Current entry: B00 and B01. R004 remains blocked until macOS capture access and rights clearance; no actual build was performed when this runbook was authored.
