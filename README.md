# LineageOS 18.1 (Android 11) for the Samsung Galaxy S3 mini (GT-I8190, "golden")

Unofficial build. **Beta 2** - 2026-12-07

Android 11 on a 2012 phone with 1 GB RAM and a 3.0 kernel. It runs, but it is slower than
the Android 9 build (https://github.com/dpdlol11-design/golden-lineage-16.0). If you want the most usable
phone, take Android 9; this is for people who want to try Android 11.

## What works
- Display, touch, brightness, screen on/off and wake
- Smooth, correct frames: no more "previous frame" flicker and no tearing (new in Beta 2)
- Auto-rotate and motion sensors, proximity, compass (new in Beta 2)
- USB file transfer (MTP) - choose "File transfer" in the USB notification (new in Beta 2)
- Wi-Fi (internet, browser)
- Sound (speaker, headphones), volume
- Internal storage, adb
- Light games (e.g. Geometry Dash)
- Developer options -> *Display refresh rate*: 60 Hz (default) or 65 Hz (slightly smoother,
  heavier for games; applies after a restart)

## Not working / known issues
- **No mobile network / SIM**: Wi-Fi-only build (planned for a later release)
- **Camera** doesn't work
- The first sound after a quiet period can start ~1 s late (e.g. clock app)
- SELinux is **permissive**
- Low RAM: Android runs in low-RAM mode. Ad-heavy apps/games are much smoother with Wi-Fi off.
- No JIT on this kernel: the core apps are pre-compiled; other apps get compiled while the
  phone is idle and charging, so they become faster after the first night.
- GApps: not tested and not recommended (RAM and system partition are almost full)

## Changes since Beta 1
- Fixed the "jumping between previous and next frame" effect: the old Mali driver reported
  frames as finished too early; SurfaceFlinger now forces the GPU to finish (ST-Ericsson's method)
- Fixed tearing: a screen buffer is only reused once the panel has switched away from it
- Panel refresh 60 Hz (was 65 Hz) to match Android; optional 65 Hz in Developer options
- Auto-rotate / sensors fixed (sensor service permissions)
- USB file transfer (MTP) fixed

## Installation
1. You need **TWRP**.
2. Make a backup in TWRP.
3. Coming from another ROM: *Wipe -> Advanced wipe* Dalvik/ART cache, Cache, System, Data.
4. Flash `lineage-18.1-20261203-UNOFFICIAL-golden.zip` (check it against the `.sha256` file).
5. Reboot. The first boot takes several minutes.

## Building from source
```
repo init -u https://github.com/LineageOS/android.git -b lineage-18.1
mkdir -p .repo/local_manifests
curl -L https://raw.githubusercontent.com/dpdlol11-design/golden-lineage-18.1/main/local_manifests/golden.xml \
     -o .repo/local_manifests/golden.xml
repo sync -c -j4
bash device/samsung/golden/patches-r/apply_patches.sh
. build/envsetup.sh && lunch lineage_golden-userdebug && mka bacon
```
The proprietary Samsung/ST-Ericsson blobs (vendor/samsung/golden) are not included;
extract them from the stock firmware / an existing golden ROM.

## Source
- Device tree: https://github.com/dpdlol11-design/android_device_samsung_golden/tree/lineage-18.1-golden
- Kernel: https://github.com/dpdlol11-design/android_kernel_samsung_golden/tree/r-golden
- All other source changes: `device/samsung/golden/patches-r/`

## Credits
LineageOS, oguzbakir (golden device tree), 3liteking148 (golden kernel / cm-14.1 work),
and everyone who kept the S3 mini alive.
