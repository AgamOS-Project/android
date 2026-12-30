# AgamOS 1.0 · Aqueous

AgamOS is an Android project based on LineageOS 24.0 (Android 17). This branch prepares the shared source and branding ahead of device selection.

## Source manifest

In an Android development environment, initialize the source manifest with:

```sh
repo init -u https://github.com/AgamOS-Project/android.git -b agam-1.0 --git-lfs
```

The manifest redirects the vendor configuration, Settings, LineageParts, Updater, Launcher3, and frameworks/base to AgamOS forks. Other projects follow the upstream LineageOS manifest. Upstream package names, product hooks, copyrights, and license notices are retained.

## Design

The 2023 Figma file defines the About screen, home screen, lock screen, and Quick Settings. The source includes a branded About Phone summary, an analog clock and app row on the default five-column home layouts, and six compact Quick Settings tiles on supported portrait phone widths. The Figma wallpaper and exact notification and brightness styling are pending.

No device or OTA server is configured. The Updater only queries for updates when an HTTPS endpoint is explicitly configured. No ROM artifacts are included.

## Emulator

The existing x86_64 Android Emulator product is `lineage_sdk_phone_x86_64` with the `userdebug` variant. Building a bootable AgamOS image for this product requires a full source checkout and an Android build host. It does not require a physical phone or a device-specific vendor image. The separate design preview app runs on a stock Android 17 emulator.
