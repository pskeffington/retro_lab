# W01 — pinned reference inventory

Observed 2026-12-02 via GitHub API. Reference release v2.4.1 (2023-12-30), commit 0c74f7d3cd6675d89b4334b952b333b85b51e2e6; tree 9ea592787819448282992a93ef325da325e984a0. Recursive tree returned 2161 entries, truncated=false. Sources: https://github.com/OpenEmu/OpenEmu/tree/0c74f7d3cd6675d89b4334b952b333b85b51e2e6 and https://openemu.org/rnotes/2.4.1.html. Commit is unsigned according to GitHub; this is a revision pin, not signature verification. Intel binary, macOS 10.14.4+; Apple Silicon requires Rosetta. No reference binary executed in this pass.

## Source-path inventory

Paths verified present in pinned tree; functional mapping below is a preliminary dispatch hypothesis, not body-level analysis.

| Workstream | Source paths |
|---|---|
| Shell | [MainWindowController.swift](https://github.com/OpenEmu/OpenEmu/blob/0c74f7d3cd6675d89b4334b952b333b85b51e2e6/OpenEmu/MainWindowController.swift), [LibraryController.swift](https://github.com/OpenEmu/OpenEmu/blob/0c74f7d3cd6675d89b4334b952b333b85b51e2e6/OpenEmu/LibraryController.swift), [LibraryToolbar.swift](https://github.com/OpenEmu/OpenEmu/blob/0c74f7d3cd6675d89b4334b952b333b85b51e2e6/OpenEmu/LibraryToolbar.swift), [SidebarController.swift](https://github.com/OpenEmu/OpenEmu/blob/0c74f7d3cd6675d89b4334b952b333b85b51e2e6/OpenEmu/SidebarController.swift) |
| Catalog | [LibraryGamesViewController.swift](https://github.com/OpenEmu/OpenEmu/blob/0c74f7d3cd6675d89b4334b952b333b85b51e2e6/OpenEmu/LibraryGamesViewController.swift), [ROMImporter.swift](https://github.com/OpenEmu/OpenEmu/blob/0c74f7d3cd6675d89b4334b952b333b85b51e2e6/OpenEmu/ROMImporter.swift), [OELibraryDatabase.swift](https://github.com/OpenEmu/OpenEmu/blob/0c74f7d3cd6675d89b4334b952b333b85b51e2e6/OpenEmu/OELibraryDatabase.swift), [SQLiteDatabase.swift](https://github.com/OpenEmu/OpenEmu/blob/0c74f7d3cd6675d89b4334b952b333b85b51e2e6/OpenEmu/SQLiteDatabase.swift) |
| Gameplay | [OEGameDocument.swift](https://github.com/OpenEmu/OpenEmu/blob/0c74f7d3cd6675d89b4334b952b333b85b51e2e6/OpenEmu/OEGameDocument.swift), [GameViewController.swift](https://github.com/OpenEmu/OpenEmu/blob/0c74f7d3cd6675d89b4334b952b333b85b51e2e6/OpenEmu/GameViewController.swift), [GameWindowController.swift](https://github.com/OpenEmu/OpenEmu/blob/0c74f7d3cd6675d89b4334b952b333b85b51e2e6/OpenEmu/GameWindowController.swift) |
| Settings | [PreferencesWindowController.swift](https://github.com/OpenEmu/OpenEmu/blob/0c74f7d3cd6675d89b4334b952b333b85b51e2e6/OpenEmu/PreferencesWindowController.swift), [PrefControlsController.swift](https://github.com/OpenEmu/OpenEmu/blob/0c74f7d3cd6675d89b4334b952b333b85b51e2e6/OpenEmu/PrefControlsController.swift), [PrefGameplayController.swift](https://github.com/OpenEmu/OpenEmu/blob/0c74f7d3cd6675d89b4334b952b333b85b51e2e6/OpenEmu/PrefGameplayController.swift), [PrefCoresController.swift](https://github.com/OpenEmu/OpenEmu/blob/0c74f7d3cd6675d89b4334b952b333b85b51e2e6/OpenEmu/PrefCoresController.swift), [PrefBiosController.swift](https://github.com/OpenEmu/OpenEmu/blob/0c74f7d3cd6675d89b4334b952b333b85b51e2e6/OpenEmu/PrefBiosController.swift) |
| Saves and media | [OEDBSaveState.swift](https://github.com/OpenEmu/OpenEmu/blob/0c74f7d3cd6675d89b4334b952b333b85b51e2e6/OpenEmu/OEDBSaveState.swift), [SaveStateViewController.swift](https://github.com/OpenEmu/OpenEmu/blob/0c74f7d3cd6675d89b4334b952b333b85b51e2e6/OpenEmu/SaveStateViewController.swift), [ScreenshotViewController.swift](https://github.com/OpenEmu/OpenEmu/blob/0c74f7d3cd6675d89b4334b952b333b85b51e2e6/OpenEmu/ScreenshotViewController.swift) |
| Graphics/audio | [ShaderControl.swift](https://github.com/OpenEmu/OpenEmu/blob/0c74f7d3cd6675d89b4334b952b333b85b51e2e6/OpenEmu/ShaderControl.swift), [ShaderParametersViewController.swift](https://github.com/OpenEmu/OpenEmu/blob/0c74f7d3cd6675d89b4334b952b333b85b51e2e6/OpenEmu/ShaderParametersViewController.swift), [OEAudioDeviceManager.m](https://github.com/OpenEmu/OpenEmu/blob/0c74f7d3cd6675d89b4334b952b333b85b51e2e6/OpenEmu/OEAudioDeviceManager.m) |
| Core management | [CoreDownload.swift](https://github.com/OpenEmu/OpenEmu/blob/0c74f7d3cd6675d89b4334b952b333b85b51e2e6/OpenEmu/CoreDownload.swift), [CoreUpdater.swift](https://github.com/OpenEmu/OpenEmu/blob/0c74f7d3cd6675d89b4334b952b333b85b51e2e6/OpenEmu/CoreUpdater.swift) |

## Gitlinks (not necessarily shipped cores)

All 30 recorded submodule revisions; licenses and nested dependencies not yet audited. Do not equate source submodules with released system support.

| Path | Revision |
|---|---|
| 4DO | `0756b4de1a5a3480ed837f595022c5fd966ce49c` |
| Atari800 | `d2f745873a84b51d2b476ab9431e4c7858465294` |
| BSNES | `c21062858b35a7a3434e956885faf4351fda9a51` |
| Bliss | `739e0cec44c3cb11fbb697d67c7bbb7d82076dc7` |
| CrabEmu | `3fe5b1a41de6c54a68eeabbcdbabcc51c5a5a2a1` |
| DeSmuME | `42d926603872451f1a1fb8aef16a2e65acdba76f` |
| FCEU | `07de1ad7464a1d2fe9b4bf78105d6d67419772ed` |
| Gambatte | `ef91ce464c450838d245311c1e45a80d0c5ca93f` |
| GenesisPlus | `1d652d0593453a8d477214ba6a53a12d2c15e9e3` |
| JollyCV | `a21316c10c2afe9cfe26b4392d33330dc8050e64` |
| Mednafen | `61f49bcdf9f150e177f8a4dc8c60fedf4a08d0ba` |
| Mupen64Plus | `c84e36fb3398ea397299574a80c0ae2f349e1425` |
| Nestopia | `91f65da7a92a01beab7822bacd11daa21d6e05dc` |
| O2EM | `e92cf384b9ca393f4fb2cc5d5eac14e62edcfa97` |
| OpenEmu-SDK | `3d2214e328668697ce771d657a05076455ddc899` |
| OpenEmu-Shaders | `e0f471f261989c12e04fe3cd603c703689ae3fc3` |
| OpenEmuKit | `2bc0ee982a4ecc1e30952e23972b0702b370b319` |
| PokeMini | `36d31b40324c02a1a00aa683c3364dcabc9ec886` |
| Potator-Core | `a924d43b4bbf40765a0de3bf10fdd58af3d9e2d1` |
| ProSystem | `9a3eeff43986098c7edf443e55066f4623916b0d` |
| Reicast | `42f41c89207bc1228e4bb4022691b343bc33cc26` |
| SNES9x | `6b1495d48bdef85e04cb96f5050601b9c6be3d88` |
| Stella | `2d8636904c69927b719909c740564247b1898a53` |
| VecXGL | `85076b5aed47ae6a6688b2f876964a5356057821` |
| Vendor/UniversalDetector | `4eb832d999628edcd3d134e46bd35357c8c99a85` |
| Vendor/XADMaster | `9d822bfa28bb8882f1b0ce64c1c69476b27c8063` |
| VirtualJaguar | `3789eb77ad314aa84a2e7b9d04f0906872bf406c` |
| blueMSX | `a52d859eb4d732c95bd4d87de38e597203f21a4a` |
| mGBA | `8e956c93d59c6054f9022699a5570a9f01d3c675` |
| picodrive | `a95e8db4efafb646c62f2c34c7505ca94222e34b` |

## Next tasks
R002: read implementation bodies and Xcode linkage; map actual imports, symbols and call paths. R003: map XIB controls and observable states to stable IDs. L001: inspect .gitmodules and license files at exact revisions, including transitive components and artwork. R004: capture on macOS after rights review. Source paths alone cannot establish pixel or behavior parity.
