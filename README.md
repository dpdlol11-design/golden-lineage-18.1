# LineageOS 18.1 (Android 11) for the Samsung Galaxy S3 mini (GT-I8190, "golden")

Unofficial build. **Beta 4** - 2026-12-08

Android 11 on a 2012 phone with 1 GB RAM and a 3.0 kernel. Since Beta 3 it runs quite well,
but the Android 9 build (https://github.com/dpdlol11-design/golden-lineage-16.0) is still lighter on this
hardware. This is for people who want to try Android 11.

## What works
- Display, touch, screen on/off and wake
- **Brightness slider** (fixed again in Beta 4)
- **Deep sleep with the screen off** (new in Beta 4) - standby battery drain went from ~30 %/hour
  to about 1 % in 10 minutes; alarms still wake the phone
- **JIT** (new in Beta 4) - apps that aren't pre-compiled (e.g. the browser) run faster
- Smooth, correct frames: no "previous frame" flicker and no tearing
- **Camera: photos and video recording** - tested with Open Camera.
  Record at **800x480** (the default): full 30 fps and smooth playback on the phone.
  1280x720 can be selected but records only ~13 fps and plays back choppy on the phone.
- **Video playback** - smooth up to 800x480
- Auto-rotate and motion sensors, proximity, compass
- USB file transfer (MTP) - choose "File transfer" in the USB notification
- Wi-Fi (internet, browser)
- Sound (speaker, headphones), volume
- Internal storage, adb
- Light games (e.g. Geometry Dash)
- Developer options -> *Display refresh rate*: 60 Hz (default) or 65 Hz (slightly smoother,
  heavier for games; applies after a restart)

## Not working / known issues
- **No mobile network / SIM**: Wi-Fi-only build. The modem chip answers but never finishes
  starting, so the SIM side can't come up; left for the upcoming kernel 3.4 work.
- 720p video: recording ~13 fps, playback on the phone drops frames (use 800x480)
- Starting a video recording takes a moment, and the first sound after a quiet period can
  start slightly late (the old audio chip needs time to switch on)
- **WPA3-only Wi-Fi networks can't be joined**: the 2012 Wi-Fi chip doesn't support WPA3.
  Set the router to WPA2 or WPA2/WPA3 (mixed/transition) mode. The chip is 2.4 GHz only.
- SELinux is **permissive**
- Low RAM: Android runs in low-RAM mode. Ad-heavy apps/games are much smoother with Wi-Fi off.
- GApps: not tested and not recommended (RAM and system partition are almost full)

## Changes since Beta 3
- **Battery**: the phone never went to sleep with the screen off (the link to the unused modem
  blocked every sleep attempt) - fixed in the kernel; alarms still work
- **Brightness** slider works again (a missing Android 11 library for the light driver)
- **JIT** switched on - it works on this kernel after all

## Changes in Beta 3
- **Much faster**: Android 11 waited 1 full second every time a program looked up one of the
  phone's drivers (on phones without an enforced VINTF manifest). Removed - apps open much
  faster, sound and video stay in sync, games run smoother.
- **Camera works**: photos and video recording (camera driver loaded inside the media server
  like on Android 9, plus compatibility shims for the old Samsung/ST-Ericsson camera library)
- **Video playback works** (the player crashed the media server before)
- Default video quality for the back camera is now 800x480 (the screen size)

## Changes in Beta 2
- Fixed the "jumping between previous and next frame" effect and tearing
- Panel refresh 60 Hz, optional 65 Hz in Developer options
- Auto-rotate / sensors and USB file transfer (MTP) fixed

## Installation
1. You need **TWRP**.
2. Make a backup in TWRP.
3. Coming from another ROM: *Wipe -> Advanced wipe* Dalvik/ART cache, Cache, System, Data.
4. Flash `lineage-18.1-20261208-UNOFFICIAL-golden.zip` (check it against the `.sha256` file).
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
