# RMX3869 kernel baseline: firmware 15.0.0.940

Target firmware: RMX3869export_11_15.0.0.940EX01_2025110205230000.zip, project 23707 / MT6877 / k6877v1_64, product RE5C86L1.

The stock boot image kernel banner is:

    6.6.82-android15-8-o-g125f9846e4d8-4k

It was built with Android Clang 18.0.0 based on r510928. All 265 stock vendor_dlkm modules carry the same vermagic. The 940 vendor tree is maintained separately in ikaris375/narzo_70_vendor_tree, branch firmware-15.0.0.940; device configuration is in ikaris375/narzo_70_device_tree, branch firmware-15.0.0.940.

AOSP's public Android 15 6.6 release line for kernel version 6.6.82 is android15-6.6-2025-04. The exact common-kernel source revision corresponding to g125f9846e4d8 must still be pinned and checked against the stock kernel before this is treated as an exact match. The Realme Android B source currently in this repo is 6.6.89 and is not the stock 940 baseline.

Next steps:

1. Pin the exact Android common 6.6.82 commit/source tag and record its full object ID.
2. Use the Realme MT6877/project 23707 module source and configuration from the separate Realme vendor-source checkout; reconcile them against the 6.6.82 common source.
3. Build the GKI kernel and all vendor modules with Clang 18 r510928 and one shared output/configuration.
4. Compare kernel release, exported symbols/CRCs, module dependencies and load ordering to the 940 images before packaging anything for a device test.
5. Keep the 6.6.89 and F.66 6.6.118 work as separate baselines. Do not relabel vermagic or mix their prebuilt modules with 940.

No kernel source was changed by this baseline note; the actual build remains blocked on identifying and pinning the exact g125f9846e4d8 source revision.
