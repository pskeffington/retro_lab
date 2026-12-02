# Feature parity review
Reference scope: pinned OpenEmu build to be established by REF. Sources: https://github.com/OpenEmu/OpenEmu/wiki/User-guide%3A-Importing ; https://github.com/OpenEmu/OpenEmu/wiki/User-guide%3A-Save-states ; https://github.com/OpenEmu/OpenEmu/wiki/Release-notes . Inventory is provisional; every row requires actual reference state IDs and source paths.

| Feature ID | Area | Acceptance scenario | Owner |
|---|---|---|---|
| F01 | Shell | window, toolbar, sidebar, resize, focus, scaling | UI |
| F02 | Library views | grid/list, sorting, search, selection, context menus | UI/LIB |
| F03 | Import | drag/drop, files/folders, archive and disc validation, ambiguity resolver | LIB |
| F04 | Collections | create/edit/remove and observed smart collection behavior | LIB |
| F05 | Metadata | artwork, title editing, missing art, offline behavior | LIB |
| F06 | Core management | available/installed states, install/update/failure, system selection | CORE |
| F07 | Gameplay | launch, pause/resume, reset, fullscreen/pop-out where observed, HUD | CORE/UI |
| F08 | Saves | manual, quick and automatic states where observed, load/delete, core compatibility | CORE/LIB |
| F09 | Controls | mapping, device selection, hotplug, keyboard focus | IO/PREF |
| F10 | Preferences | every reference tab, setting, default and persistence | PREF |
| F11 | Media requirements | BIOS checks, disc descriptors and multidisc handling where supported | CORE/LIB |
| F12 | Lifecycle | restart, quit while playing/importing, library relocation, recovery | ARCH/LIB |
| F13 | Accessibility | keyboard traversal, focus visibility, labels and scaling | UI/QA |

Upstream import guide documents duplicate and missing-library files, ambiguous system detection, invalid archives, empty files, broken descriptor references, text/permission/format errors. Save guide documents named states, HUD/library access and core-specific compatibility; reproduce core switching only where validated safe and feasible. Historical release notes document duplicate launches, large import crashes and battery-save loss: use as regression inspiration, not current defect claims. No feature is verified yet. No unrelated additions.
