# onn. 11 Tablet Pro: manifests and project overview

Manifests and conventions for Android development on the **onn. 11 Tablet Pro**.

| | |
|---|---|
| Model | BOE `100146660` (Walmart onn. 11 Tablet Pro) |
| Codename | `onn11TabletPro` |
| SoC | Qualcomm SM6225 (`khaje`, platform `bengal`), Adreno 610 |
| Kernel | GKI `android13-5.15`, KMI generation 8, boot header v4 |
| Partitions | Virtual A/B, separate `recovery_a/b`, `init_boot`, `vendor_boot` |
| Stock | Android 14, vendor build `049` (vendor API 33) |

## Repositories

| Repository | Path in the source tree | Branches | Contents |
|---|---|---|---|
| [android_manifest](https://github.com/kewb/android_manifest) | `.repo/local_manifests` | `main`, `lineage-23.2`, `twrp-14.1`, `kernel` | this repository |
| [android_device_boe_onn11tabletpro](https://github.com/kewb/android_device_boe_onn11tabletpro) | `device/boe/onn11TabletPro` | `lineage-23.2`, `twrp-14.1` | device tree |
| [android_vendor_boe_onn11tabletpro](https://github.com/kewb/android_vendor_boe_onn11tabletpro) | `vendor/boe/onn11TabletPro` | `lineage-23.2` | proprietary blobs from vendor 049 |
| [android_kernel_boe_sm6225](https://github.com/kewb/android_kernel_boe_sm6225) | `common` (Kleaf) | `lineage-23.2`, `android13-5.15-2026-09`, `android13-5.15-2026-12` | kernel source: Android Common Kernel with full history |
| [onn11tabletpro_firmware_tools](https://github.com/kewb/onn11tabletpro_firmware_tools) | standalone | `main` | host tools for stock firmware, partitions and boot images |

## Branches of this repository

| Branch | Holds | Use |
|---|---|---|
| `main` | this README | overview |
| `twrp-14.1` | `onn11TabletPro.xml` | local manifest for TWRP (minimal-manifest-twrp, `twrp-14.1`) |
| `lineage-23.2` | `onn11TabletPro.xml` | local manifest for LineageOS 23.2 |
| `kernel` | `default.xml` | full Kleaf manifest for the kernel |

## Build

The repositories are private for now. Until they are public, `repo sync` needs GitHub
credentials for them (Git Credential Manager or a token).

### TWRP

```sh
mkdir twrp && cd twrp
repo init -u https://github.com/minimal-manifest-twrp/platform_manifest_twrp_aosp.git -b twrp-14.1 --depth=1
git clone -b twrp-14.1 https://github.com/kewb/android_manifest .repo/local_manifests
repo sync -c -j8 --no-tags
. build/envsetup.sh
lunch twrp_onn11TabletPro-ap2a-eng
mka recoveryimage
```

The device tree's `scripts/build.sh` repacks the result like stock `recovery_b`
(ramdisk-only, header v4). See its README for device notes.

### Kernel

```sh
mkdir kernel && cd kernel
repo init -u https://github.com/kewb/android_manifest -b kernel
repo sync -c -j8
tools/bazel run //common:kernel_aarch64_dist -- --dist_dir=out/dist
```

Every project except `common` is pinned to the commits Google's `kernel/superproject` records
for `common-android13-5.15-2026-12`. Google has no GKI release build of that branch yet, so
there is no Google binary to compare against; the ABI gate (`k1-gate1.sh` in the firmware
tools) still has to pass before a kernel is flashed. The toolchain is Clang/LLVM only
(`LLVM=1`, clang `r450784e`).

### LineageOS 23.2

```sh
mkdir lineage && cd lineage
repo init -u https://github.com/LineageOS/android.git -b lineage-23.2 --git-lfs
git clone -b lineage-23.2 https://github.com/kewb/android_manifest .repo/local_manifests
repo sync -c -j8
```

The local manifest places the device tree at `device/boe/onn11TabletPro`, the vendor tree
at `vendor/boe/onn11TabletPro` and the sm6225 sepolicy and CAF HALs from XiaomiCreek.
Two things are not synced and must exist before `lunch lineage_onn11TabletPro-bp4a-userdebug`:

- the kernel: build it from the `kernel` manifest and stage it into
  `device/boe/onn11TabletPro-kernel` (see the device tree's README);
- `ONN11_AVB_KEY`: the path of your own RSA4096 AVB key, inside the source tree
  (`BoardConfig.mk` stops with an error when it is unset; test keys are never used).

Work in progress: no image from this tree is released yet.

A Lineage tree synced earlier with the working repository's `onn11.xml` local manifest
declares the same XiaomiCreek projects; remove that file before adding this one.

## Conventions

These follow LineageOS and TWRP practice.

- **Repository names:** `android_<type>_<vendor>_<device or soc>`. The vendor namespace is
  `boe` (the manufacturer); `PRODUCT_BRAND` stays `onn`, the brand the device reports.
- **Branches** name the target they build for (`lineage-23.2`, `twrp-14.1`), not features.
  Experiments go on topic branches and are merged or dropped.
- **Commit subjects** start with the area: `onn11TabletPro: Add fastbootd`,
  `sepolicy: Allow init to mount pstore`. Imperative mood, at most about 72 characters, then
  a blank line and a body that says why.
- **Kernel:** history is never squashed or rebased. The upstream
  branches (`android13-5.15-2026-09`, `android13-5.15-2026-12`) are kept unchanged. Upstream updates come in as merges
  (`Merge tag 'android13-5.15-<date>_r<n>' of https://android.googlesource.com/kernel/common`).
  Cherry-picks keep Android's tags: `UPSTREAM:` (verbatim from Linus' tree), `BACKPORT:`
  (adapted), `FROMGIT:` / `FROMLIST:`, `ANDROID:` (Android-only). Device changes use their
  subsystem prefix. Every change has to keep the KMI (symbol CRCs and the STG ABI check).
  Kernel commits carry the author's `Signed-off-by:` (Developer Certificate of Origin).
- **Binaries** are committed only to the vendor repository, as generated by
  `extract-files.py`, byte-for-byte, with one commit per firmware import naming its
  fingerprint. Images, keys, unit-specific data (persist, calibration, MAC, serial) and
  build outputs are never committed anywhere.
- **Authorship:** commits are authored by the person who wrote the change. Imported work
  keeps its original author and says where it came from.
- **Licenses:** the kernel is GPL-2.0 (its `COPYING`). Device trees, tools and manifests are
  Apache-2.0. Vendor blobs belong to their owners.

## GPL

Every kernel or boot image published for this device is built from a public commit of
`android_kernel_boe_sm6225`. The release post links that commit and the defconfig/fragments used.
