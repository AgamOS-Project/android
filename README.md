# AgamOS 1.0 · Aqueous

AgamOS is an Android project based on LineageOS 24.0 (Android 17). This branch prepares the shared source and branding ahead of device selection.

## Source manifest

In an Android development environment, initialize the source manifest with:

```sh
repo init -u https://github.com/AgamOS-Project/android.git -b agam-1.0 --git-lfs
```

The manifest redirects the vendor configuration, Settings, LineageParts, and Updater to AgamOS forks. Other projects follow the upstream LineageOS manifest. Upstream package names, product hooks, copyrights, and license notices are retained.

## Design

The 2023 Figma file defines the About screen, home screen, lock screen, and Quick Settings. The first source pass adds a branded About card, the Aqueous version label, and a boot wordmark with the design's navy, coral, and lavender palette. The full Figma layouts and wallpaper are pending.

No device or OTA server is configured. The Updater only queries for updates when an HTTPS endpoint is explicitly configured. No ROM artifacts are included.
