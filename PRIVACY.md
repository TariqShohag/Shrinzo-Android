# Shrinzo Android 2.0.0 • Privacy notes

Photos are read and processed on your device. Shrinzo does not send photos, filenames, metadata or batch history to Gumroad or GitHub. The Android gallery, cloud photo picker, selected storage provider and apps you share with can sync data under their own settings.

Shrinzo uses files you choose through a picker, a folder, a share action, Open with or drag and drop. Encoding files are temporary. Thumbnails may remain in memory while the app runs. Originals are preserved. New copies omit available camera and GPS metadata by default. Turning this off may include location and camera details.

Preferences, named presets, the selected folder, rename pattern and batch history are kept locally. Clear history resets the history and savings totals. Clearing app storage also removes preferences and the saved license. Manage copies through the gallery or file manager.

## Network access

- The first activation and manual restore need an internet connection. License checks send the Android product ID and the key via HTTPS to Gumroad. An activated plan normally rechecks on opening the app once a day. A failed connection preserves the last confirmed status. The key, plan and verification time are encrypted using a key kept in Android Keystore. Remove license deletes the local receipt and returns to Free.
- Shrinzo checks the public GitHub releases feed on launch, normally once per day. Settings → Updates lets you disable automatic checks. Optional automatic APK download is off by default and limited to unmetered networks on Android 10 or later. Manual downloads use the network you select. Installing requires your confirmation.
- Services receive routine connection data such as IP address and app version. The app requests internet and network-state permissions. No advertising, analytics or billing SDK is included.

Effective 1 January 2027. Published by Tariqul Islam Shohag. For support, use [GitHub Issues](https://github.com/TariqShohag/Shrinzo-Android/issues) without including your key or personal files.
