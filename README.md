# Device Tree for Nokia 6.1 (PL2)

The Nokia 6.1 (codenamed _"plate2"_ , TLA _"PL2"_) is a mid-range smartphone from Nokia.
It was released in April 2018.

| Basic                   | Spec Sheet                                                                                                                     |
| -----------------------:|:------------------------------------------------------------------------------------------------------------------------------ |
| CPU                     | Octa-core 2.2 GHz Cortex-A53                                                                                                   |
| Chipset                 | Qualcomm SDM630 Snapdragon 660                                                                                                 |
| GPU                     | Adreno 508                                                                                                                     |
| Memory                  | 3/4 GB RAM                                                                                                                     |
| Shipped Android Version | 8.1                                                                                                                            |
| Storage                 | 32/64 GB                                                                                                                       |
| Battery                 | Non-removable Li-Po 3000 mAh battery                                                                                           |
| Display                 | 1080 x 1920 pixels, 16:9 ratio (~403 ppi density)                                                                              |
| Camera (Back)           | 16 MP, f/2.0, 27mm (wide), 1.0µm, PDAF, Zeiss optics, dual-LED dual-tone flash, panorama, HDR, 2160p@30fps, 1080p@30fps        |
| Camera (Front)          | 8 MP, f/2.0, 1/4", 1.12µm, 1080p@30fps                                                                                         |

![Nokia 6.1](https://cdn2.gsmarena.com/vv/pics/nokia/nokia-6-2018-1.jpg)

```
#
# SPDX-FileCopyrightText: The LineageOS Project
# SPDX-License-Identifier: Apache-2.0
#
```

## Build Instructions (LineageOS 24.0 + Linux 6.18)

```bash
# 1. Create working directory
mkdir -p lineage_pl2_618 && cd lineage_pl2_618

# 2. Initialize LineageOS 24.0 manifest
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs --no-clone-bundle --depth=1

# 3. Add PL2 mainline 6.18 local manifest (pulls Zoro-15/m_* + staging/main kernel)
mkdir -p .repo/local_manifests
curl -fsSL https://raw.githubusercontent.com/Zoro-15/m_android_device_nokia_PL2/lineage-24.0/pl2.xml -o .repo/local_manifests/pl2.xml

# 4. Sync source tree (lower -j if you hit rate limits)
repo sync -c --force-sync --optimized-fetch --no-tags --no-clone-bundle --prune -j$(nproc --all)

# 5. Build
source build/envsetup.sh
breakfast PL2
mka bacon
```
