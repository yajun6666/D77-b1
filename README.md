# D77-b1

Device validation record and GameHub package metadata for using the upstream Mesa PanVK universal driver on the vivo S17t (V2282A, MediaTek MT6893 / Dimensity 8050, Mali-G77 MC9).

## Driver

The tested implementation is the upstream `faux123/panvk-faux123-driver-rp4pro` universal v2.0.0 release. The release is built from Mesa `5a07217f`, the `zenithblue-oss/panvk-kbase-android` v0.1.0-rc4 series at `5b87b74`, and faux123's patch series. This repository does not claim to contain or modify that implementation.

- Upstream release: https://github.com/faux123/panvk-faux123-driver-rp4pro/releases/tag/v2.0.0
- Android kbase support: https://github.com/zenithblue-oss/panvk-kbase-android
- Mesa source: https://gitlab.freedesktop.org/mesa/mesa
- Upstream release library SHA-256: `31fdc15e5a8becd21e813bcd363eec4fcb50efc7f9df957149b696e72a6b15ba`
- Original package SHA-256: `8f22191c20683d75e83bcd975a9263e1d24467a8ae8cc29df7d6b946ef425f1b`

The GameHub import package uses the display name `rutabaga`. Its metadata is in [`meta.json`](meta.json). The library bytes and all other driver contents are unchanged from the upstream package.

## Device test

- Device: vivo S17t / V2282A, Dimensity 8050 / MT6893, Mali-G77 MC9.
- Kernel interface observed: `mali_kbase` JM, uAPI 11.31 during driver load.
- Host: GameHub beta 7.0.0, Steam client, DXVK 2.3.1-async.
- Confirmed: Neon Abyss 2 reached its interactive title/menu screen. PanVK identified GPU ID `0x90800011`, architecture v9, model Mali-G77. The in-game overlay reported PanVK faux123 v2.0.0 and approximately 55 FPS at the observed menu.
- Not established: sustained gameplay, performance comparison, Vulkan conformance, and compatibility with every game.
- Other game attempts during this session did not establish a rutabaga result. Hollow Knight: Silksong stopped at Steam's controller requirement. Dave the Diver was launched with GameHub's system driver selected.

Use this record as a device-specific test report, not a claim of upstream support or a complete driver port. Mesa is MIT licensed. The kbase interface headers have their own licensing terms. Preserve the upstream notices when redistributing source or binaries.
