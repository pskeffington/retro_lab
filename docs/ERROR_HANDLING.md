# Error handling and recovery design
Preserve reference presentation for reference errors; Linux-specific failures use equivalent dialog style, plain language, and actionable recovery. Do not reproduce crashes or destructive bugs.

| Code | Trigger | Recovery / acceptance |
|---|---|---|
| IMP_DUPLICATE | same content already cataloged | show existing item, no duplicate mutation |
| IMP_MISSING | existing catalog entry points to absent file | offer relink, retain metadata |
| IMP_AMBIGUOUS | multiple systems match | resolver selection; cancel safe |
| IMP_ARCHIVE | unsupported archive, traversal, expansion limit | reject safely, no external writes or partial entry |
| IMP_EMPTY | zero length | reject, original unchanged |
| IMP_DESCRIPTOR | missing track, malformed cue/m3u or invalid text | identify file/line where available, no partial import |
| FS_PERMISSION | unreadable input or unwritable destination | explain path/access; no privilege escalation |
| FS_FULL | disk full during import or save | preserve previous committed data, clean/recover staging |
| DB_MIGRATION | schema or migration failure | preserve backup; no silent reset |
| DB_BUSY | lock contention | bounded retry, cancel or recover |
| CORE_MISSING | adapter absent | audited install path or cancel |
| CORE_BIOS | missing or invalid BIOS | identify requirement; no unauthorized download |
| CORE_ABI | incompatible adapter | reject before execution |
| CORE_CRASH | child exits unexpectedly | supervisor cleanup, library stays available; report unsaved progress |
| CORE_TIMEOUT | startup or stop hangs | bounded cancellation and controlled termination |
| SAVE_INCOMPATIBLE | ROM/core/version mismatch | preserve save; offer compatible core if validated |
| SAVE_WRITE | snapshot fails | atomic replacement and previous save retained |
| INPUT_LOST | controller unplugged or unavailable | notify/reconnect/remap; avoid stuck input |
| GPU_LOST | renderer initialization/device loss | safe stop or tested fallback; no false success |
| AUDIO_LOST | device unavailable | notify and reconnect where safe |
| NET_FAILURE | metadata/core download fails | offline library remains usable; retry on request |
| UPDATE_INVALID | checksum/signature or package failure | reject, preserve last working version |

Typed error envelope: stable code, subsystem, operation ID, severity, retryability, user-safe message, suggested action, source error and sanitized diagnostic context. Internal error details not rendered raw; redact home paths, ROM names/hashes and secrets from exported diagnostics by default. Catch failures at UI command boundaries; no panic/unwrap on external input. Async tasks cancellable, backpressure bounded. Retry only transient idempotent operations with bounded backoff. Do not retry corrupt media indefinitely.

Fault-injection gates: disk full, permission denial, process kill during import/save, crash/hang core, malformed/truncated/oversized media, archive traversal, symlink escape, database lock/migration failure, stale async events, double launch, hot unplug, network offline and renderer loss. Assert UI responsiveness, no source modification, no duplicate catalog rows, previous valid saves intact and deterministic recovery. Fuzz media parsers and IPC decoders; use legal synthetic fixtures. QA must run actual tests before marking verified.

Evidence: upstream import guide https://github.com/OpenEmu/OpenEmu/wiki/User-guide%3A-Importing ; save guide https://github.com/OpenEmu/OpenEmu/wiki/User-guide%3A-Save-states ; historical regression examples https://github.com/OpenEmu/OpenEmu/wiki/Release-notes ; issue reports https://github.com/OpenEmu/OpenEmu/issues (reports, not verified defects). Linux-specific codes above are proposed design requirements.
