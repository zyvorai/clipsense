# Install ClipSense

Requires macOS 27 or later on Apple silicon. ClipSense lives in the menu bar. Opening it shows the History window, and it has a Dock icon while a window is open.

## 1. Download and verify

Download [ClipSense-0.3.1.dmg](https://github.com/zyvorai/clipsense/releases/download/v0.3.1/ClipSense-0.3.1.dmg) and its `.sha256` file from the [release page](https://github.com/zyvorai/clipsense/releases/tag/v0.3.1). The DMG is Developer ID signed and notarized by Apple.

```
shasum -a 256 -c ClipSense-0.3.1.dmg.sha256
xcrun stapler validate ClipSense-0.3.1.dmg
```

SHA-256 of this release: `459d48f513a023f0ea0b644b9f5496a4a245ce813a8a7fdb9b737413b17e0fe1`.

## 2. Install

Open the DMG, drag **ClipSense** to Applications and open it. A Welcome window explains what is read and the macOS pasteboard prompt before anything happens.

## 3. Trial key

You do not need a key. 30-day trial key: [sales@zyvor.dev](mailto:sales@zyvor.dev?subject=ClipSense%20trial%20key). Enter it under **Licence…**. See [LICENSING.md](LICENSING.md).

## Uninstall

Quit ClipSense and delete it from Applications. Deleting the app leaves your data in place. To erase everything, also delete:

- `~/Library/Application Support/ClipSense/` (the encrypted history is `history.bin`; a licence key may be stored here too)
- `~/Library/Preferences/dev.zyvor.clipsense.plist` (settings)
- the Keychain item `dev.zyvor.clipsense.history-key` (the history key), and `dev.zyvor.clipsense.licence` if you entered a licence key
