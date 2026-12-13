# Rutabaga source patch

`0001-panvk-report-rutabaga-driver-name.patch` changes PanVK's Vulkan physical-device properties so applications querying `VkPhysicalDeviceDriverProperties` receive the driver name `rutabaga` and a matching driver-info prefix.

The upstream PanVK universal v2.0.0 release records Mesa revision `5a07217f`. The patch was apply-checked against the local PanVK source snapshot from commit `bacd9893c54286a7c8b4e5742ca1cb6c09c8e86a`, which reports the original `panvk` name. The exact upstream release source is not published, so check the target file before applying it:

```sh
git apply --check patches/0001-panvk-report-rutabaga-driver-name.patch
git apply patches/0001-panvk-report-rutabaga-driver-name.patch
```

This patch contains the branding source change. It does not contain the Mesa tree, the Android `mali_kbase` support series, or faux123's 398 additional patches. The upstream release repository publishes the binary package and build notes, but not those source patches. Consequently, this patch alone does not reproduce the installed v2.0.0 binary.

Validation performed here is limited to patch application and checking the resulting source strings. A Linux Android NDK and a complete source set for the v2.0.0 binary are not available in the current build environment, so no Android library build or installation test was performed for this patch.

Do not apply this patch blindly to a source tree that already reports `rutabaga`. Confirm the existing driver name and info first, then carry the string change into that tree without duplicating it.
