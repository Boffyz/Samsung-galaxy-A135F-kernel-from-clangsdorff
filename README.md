# what the hell is this**
- test

**No Overclock & Root Version Features**
- Everything in main version, **except**;
- CPU & GPU overclock.
- Floor under the GPU clock ceiling.
- KernelSU & SUSFS

**Recommendation**
- On One UI ROMs, disabling RAM Plus is recommended for better performance.

**Known Issues**
- Nothing.

# Installation
**Installation — Odin3**
> The `.tar` contains only the kernel. It does not boot without the A14 vendor and odm, flash "_vendor.zip" and "_odm.img" from TWRP first (see below).

1. Download the latest ".tar" from the release.
2. Power off the device.
3. Boot into Download Mode (connect to PC while holding Volume UP + Volume DOWN).
4. Open Odin3 and place the `.tar` into the `AP` slot.
5. Flash and wait for the device to reboot.

**Installation — TWRP**
1. Download the latest kernel ".zip", "_vendor.zip" and "_odm.img" from the release.
2. Boot into Recovery Mode (TWRP).
3. Select `Install` → choose the kernel `.zip` file.
4. Extract "_vendor.zip", select `Install Image` → choose the `.img` and flash it to `Vendor`.
5. Select `Install Image` → choose "_odm.img" and flash it to `ODM`.
6. Format data (once, when coming from stock or an unencrypted build).
7. Reboot.

**Join / Follow**
- Telegram: https://t.me/a14stuffs

**Credits**
- Base kernel: [Gabriel2392](https://github.com/Gabriel2392)
- CPU & GPU Overclock, `${fps_position}` hook, updated sdfat driver: [Gabriel2392](https://github.com/Gabriel2392)
- KernelSU: [tiann](https://github.com/tiann/)

# Download
- [GitHub Releases](https://github.com/clangsdorff/langsdorffkernel-a13/releases/latest)
- `e` / `p`: Enforcing / Permissive SELinux. `n` builds have no overclock and no root.
- `_vendor.zip` and `_odm.img` are needed on first install, kernel updates do not need a vendor or odm flash.

**Device & Notes**
- Device: A135F (Exynos 850)
- Vendor: A145FXXSEDZF2
