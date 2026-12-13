# Rutabaga source patch

`0001-panvk-report-rutabaga-driver-name.patch` changes PanVK's Vulkan physical-device properties so applications querying `VkPhysicalDeviceDriverProperties` receive the driver name `rutabaga` and a matching driver-info prefix.

The upstream PanVK universal v2.0.0 release records Mesa revision `5a07217f034b3e50d8c7c7794f97a2df1742613b`. This patch was generated from that exact Mesa source file and passes `git apply --check` against it:

```sh
git apply --check patches/0001-panvk-report-rutabaga-driver-name.patch
git apply patches/0001-panvk-report-rutabaga-driver-name.patch
```

The full Mesa tree and Android `mali_kbase` patch stack are now available in the D77-b1 source submodules. faux123's separate 398-patch series remains unpublished, so this source workspace does not reproduce the installed v2.0.0 binary.

Validation performed here covers applying the branding patch to the exact pinned Mesa file and checking the resulting source strings. A Linux Android NDK is not available in the current build environment, so no Android library build or installation test was performed for this source branch.

Do not apply this patch blindly to a source tree that already reports `rutabaga`. Confirm the existing driver name and info first, then carry the string change into that tree without duplicating it.
