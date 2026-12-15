# D8000-b1 universal Android build

The experimental d8000-universal profile adds per-game MT6878 Wine compatibility with DXVK 2.7.1 async. Enable `PANVK_MT6878_WINE_WSI=1` in affected game containers. Neon Abyss keeps its automatic workaround on MT6878, MT6893 and MT6899. See the [build instructions and test limits](https://github.com/yajun6666/D77-b1-source/blob/83f1d30e762d0bc047b4f1c887168800d5990437/docs/D8000-universal.md). The Mesa submodule stays at 5a07217f. The package metadata and report below describe the earlier D77 build.

# D77-b1

Device validation record and GameHub package metadata for using the upstream Mesa PanVK universal driver on the vivo S17t (V2282A, MediaTek MT6893 / Dimensity 8050, Mali-G77 MC9).

## Driver

The tested implementation is the upstream `faux123/panvk-faux123-driver-rp4pro` universal v2.0.0 release. The release is built from Mesa `5a07217f`, the `zenithblue-oss/panvk-kbase-android` v0.1.0-rc4 series at `5b87b74`, and faux123's patch series. This repository does not claim to contain or modify that implementation.

- Upstream release: https://github.com/faux123/panvk-faux123-driver-rp4pro/releases/tag/v2.0.0
- Android kbase support: https://github.com/zenithblue-oss/panvk-kbase-android
- Mesa source: https://gitlab.freedesktop.org/mesa/mesa
- Upstream release library SHA-256: `31fdc15e5a8becd21e813bcd363eec4fcb50efc7f9df957149b696e72a6b15ba`
- Original package SHA-256: `8f22191c20683d75e83bcd975a9263e1d24467a8ae8cc29df7d6b946ef425f1b`

The GameHub import package uses the display name `rutabaga`. Its metadata is in [`meta.json`](meta.json). The complete self-adaptation source workspace is linked through two Git submodules: `source/panvk-kbase` contains the Android kbase/JM patch stack and the MT6893/G77 profile, while `source/mesa` contains the full Mesa source pinned to `5a07217f034b3e50d8c7c7794f97a2df1742613b`. The source patch in [`patches/`](patches/README.md) records the Vulkan driver identity change.

The exact 398-patch faux123 series is not published, and its maintainer's issue asking for the full source remains open. D77-b1 now carries a separate, complete Mesa PanVK-kbase source base and its pinned patch stack for independent MT6893 adaptation. This source branch is not the source of the installed faux123 v2.0.0 binary and still requires its own Android build and device validation.

## Device test

- Device: vivo S17t / V2282A, Dimensity 8050 / MT6893, Mali-G77 MC9.
- Kernel interface observed: `mali_kbase` JM, uAPI 11.31 during driver load.
- Host: GameHub beta 7.0.0, Steam client, DXVK 2.3.1-async.
- Confirmed: Neon Abyss 2 reached its interactive title/menu screen. PanVK identified GPU ID `0x90800011`, architecture v9, model Mali-G77. The in-game overlay reported PanVK faux123 v2.0.0 and approximately 55 FPS at the observed menu.
- Confirmed: Dave the Diver reached its title menu with the overlay reporting DXVK 2.3.1-async over PanVK faux123 v2.0.0 on Mali-G77. PanVK submission logs continued for at least 20 seconds at approximately 49–57 FPS. The menu remained visible, so this is menu rendering validation and not an in-level gameplay result.
- Not established: sustained in-level gameplay, performance comparison, Vulkan conformance, and compatibility with every game.
- Hollow Knight: Silksong was attempted but did not pass Steam's controller requirement, so no rutabaga rendering result was established.

Use this record as a device-specific test report, not a claim of upstream support or a complete driver port. Mesa is MIT licensed. The kbase interface headers have their own licensing terms. Preserve the upstream notices when redistributing source or binaries.
