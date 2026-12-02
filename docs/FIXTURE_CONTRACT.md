# Q001 — parity fixture contract

Status: schema and capture plan for review; no actual captures or tests executed. Parent: PARITY_PROTOCOL.md. Reference: REFERENCE_INVENTORY.md.

Store manifests under fixtures/manifests/<fixture-id>.json; raw images under local fixture root unless redistribution cleared. Stable IDs: LIB-EMPTY-001, LIB-GRID-001, LIB-LIST-001, PREF-CONTROL-001, PLAY-PAUSE-001 are proposed, not observed states. Every manifest must contain:

| Field | Type / rule |
|---|---|
| fixture_id | unique stable string |
| reference_commit | full upstream SHA |
| candidate_commit | full SHA or null |
| feature_id, screen_state | links to parity inventory; no invented observed state |
| os, architecture, display_server, build | exact capture environment |
| viewport_logical, viewport_physical | positive integer width/height pairs |
| scale, theme, locale, color_profile, fonts | measured capture settings |
| dataset_sha256 | hash of lawful deterministic fixture dataset |
| reference_png_sha256, candidate_png_sha256 | SHA-256 or null until captured |
| rights_status | pending / cleared-local / cleared-public |
| interaction_steps | ordered input and expected observable states |
| comparison_region | full window or declared app-content coordinates; preserve both |
| metrics | changed pixel count/ratio, per-channel MAE, optional named perceptual metric; null before run |
| command, artifact_paths, reviewer, defect_id | evidence and review linkage |
| status | unknown / blocked / implemented / verified / exception pending / exception approved |

Synthetic example (not evidence): fixture_id=LIB-EMPTY-001; reference_commit=0c74f7d3cd6675d89b4334b952b333b85b51e2e6; candidate_commit=null; all capture settings and image hashes=null; rights_status=pending; metrics=null; status=blocked.

## Capture and test sequence
1. On macOS install pinned release and record binary hash, build, OS, locale, display configuration, font versions and capture command.
2. Use a fresh isolated library and redistributable test ROMs; record dataset manifest and digest. Disable nondeterministic animations only if documented consistently.
3. Capture each approved state losslessly; log actions and expected/observed results separately. Hash raw PNGs and keep immutable.
4. On Linux reproduce logical/physical size and equivalent state. Reject dimension mismatch rather than silently resizing. Compare decoded RGBA pixels with fixed color handling; changed ratio = changed pixel count / total pixels; MAE per channel = sum absolute channel differences / pixel count. Record diff/overlay and both full-window and declared content regions.
5. Independently review interaction replay, restart persistence, input hotplug and error paths. Zero changed pixels required for literal exact match; tolerances require later calibration and approval.
6. Never publish restricted captures; retain local paths/hashes and rights decisions. Missing reference capture means BLOCKED, not passed.

Q001 acceptance: schema and synthetic example present, no fabricated metrics, source/rights/interaction linkage and independent review. Machine validation of manifest schema and capture tooling is a later implementation task.
