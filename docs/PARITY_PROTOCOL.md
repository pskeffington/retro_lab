# Visual and functional parity protocol

REF must capture a pinned OpenEmu build on macOS. Record upstream commit, OS version, locale, font family/version, color profile, theme, DPI/scale, viewport, window state, fixture dataset, input state and capture method. Keep raw PNGs immutable with SHA-256 hashes. Never use a web thumbnail as a golden reference. Store only redistribution-cleared screenshots/assets in public Git; otherwise record local fixture paths and hashes.

For each reference screen, assign stable screen/state ID, source path, screenshot and interaction steps. Include empty/populated/error, hover/focus/selection, menus, dialogs, game launch and pause states where observed. Track unsupported/unknown rather than assume behavior.

Capture Linux candidate with identical logical and physical dimensions and equivalent dataset; compare pixel equality, changed-pixel ratio, per-channel MAE and perceptual metric. Preserve raw diff, overlay and coordinates. Report both full-window and separately declared app-content comparison; never silently mask differences. Exact pixel match means zero changed pixels under controlled capture, not merely a close perceptual score. Platform chrome and font rasterization may prevent exact parity: log exception with user approval required for release claims. Calibrate tolerances only after baseline; do not invent thresholds to pass.

Functional tests replay reference interactions, verifying observable states and persistence. Use redistributable homebrew/test ROMs and synthetic metadata, never copyrighted commercial content in public fixtures. Test controller hotplug, failure paths and app restart. QA reviews independently, records machine/OS/build/commands and actual results.

Ledger columns: reference ID, source revision, feature, state, fixture hash, candidate revision, platform, visual metrics, functional test, rights status, reviewer, status, defect ID. Status: unknown, blocked, implemented, verified, exception pending, exception approved. No blanket pixel-perfect claim without verified evidence.
