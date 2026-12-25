<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/social/clipsense-banner-dark.png">
  <img src="docs/social/clipsense-banner-light.png" width="840" alt="ClipSense: the clipboard that knows what you copied.">
</picture>

[![Release](https://img.shields.io/github/v/release/zyvorai/clipsense?label=release&color=0071e3)](https://github.com/zyvorai/clipsense/releases)
[![License: Zyvor Production Licence v2.0](https://img.shields.io/badge/license-Zyvor_Production_Licence_v2.0-0071e3)](LICENSE)

[Quickstart](#quickstart) &nbsp;·&nbsp; [Documentation](#documentation) &nbsp;·&nbsp; [Website](https://zyvorai.github.io/clipsense/)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/ux/native-history-json-dark.png">
  <img alt="The ClipSense History window with a JSON clip pretty-printed. Invented sample data." src="docs/ux/native-history-json-light.png" width="840">
</picture>

*The real app window, rendered with invented sample data and fake secrets.*

## Quickstart

You need macOS 27 or later on Apple silicon. The app works without a key.

```bash
brew install --cask zyvorai/tap/clipsense
```

Or download the DMG and its `.sha256` file from the [latest release](https://github.com/zyvorai/clipsense/releases/latest), check it, and drag **ClipSense** to Applications. The DMG is Developer ID signed and notarized by Apple. Full steps: [Install](docs/INSTALL.md).

For a 30-day trial key, write to [sales@zyvor.dev](mailto:sales@zyvor.dev?subject=ClipSense%20trial%20key) and enter it under **Licence…**.

## What you get

| Feature | What it does |
|---|---|
| **Recognition** | Stack traces, JSON, kubeconfigs, secrets and JWTs, plus tracking links, Base64, Unix timestamps, terminal colour codes, CSV/TSV tables, e-mail and IP addresses, percent-encoded text and colour values. |
| **Actions** | Redact, pretty-print or minify, decode JWT, Base64 and %XX, clean tracking links, convert times and colours, strip terminal colours, turn CSV into a Markdown table, mask e-mails and IPs, open a kubeconfig context in Terminal on a private copy. |
| **Undo** | Restores the original clip, and History keeps it too. |
| **Concealed clips** | Clips marked concealed by password managers are skipped, never read. |
| **Encrypted history** | AES-256-GCM with the key only in your Keychain. Secret-bearing clips are not written to disk by default. |
| **Checkable privacy** | `codesign -d --entitlements - /Applications/ClipSense.app` shows no entitlements, so no network client. The app is not sandboxed. [Privacy](docs/PRIVACY.md) |

## Limits

- macOS may show "Allow paste from other apps" when ClipSense first reads the pasteboard. If you deny it, ClipSense stops reading.
- Early release: beyond its automated self-tests, the interactive click-through, the pasteboard prompt, VoiceOver and a clean-Mac install have not been tested by us.

## Documentation

| Topic | Pages |
|---|---|
| Install and uninstall | [Install](docs/INSTALL.md) |
| Privacy | [Privacy](docs/PRIVACY.md) · [Security](SECURITY.md) |
| Licence, pricing and trial | [Licensing](docs/LICENSING.md) |
| Questions and changes | [FAQ](docs/FAQ.md) · [Changelog](CHANGELOG.md) |

## Trial and licence

30-day trial key: sales@zyvor.dev. Without a key, or after a trial, no data is lost; up to 3 devices are free for your own internal operations, production included, under the [Free Use Addendum](FREE-USE-ADDENDUM.md); other production use beyond 3 nodes (see the [Free Use Addendum](FREE-USE-ADDENDUM.md)) needs a commercial license. Paid licences: INR 1,499 per Mac, one-time, incl. 18% GST in India and one year of updates (about US$15 excl. tax outside India). Teams of 5 or more Macs: INR 1,249 per Mac (about US$13 excl. tax), minimum 5 Macs (INR 6,245, about US$63), by invoice. Buy: [zyvor.dev/buy](https://zyvor.dev/buy#clipsense). Licensed under the [Zyvor Production Licence v2.0](LICENSE); see [NOTICE](NOTICE) and [docs/LICENSING.md](docs/LICENSING.md).

**The ClipSense source code is private.** This repository holds documentation, website and downloads.

Copyright © 2026 Zyvor AI Labs Private Limited · [zyvor.dev](https://zyvor.dev)

## License

**Free, with no order** ([Clipsense Free Use Addendum](FREE-USE-ADDENDUM.md)): evaluate on any number of nodes for 60 days (no production use), or run up to 3 nodes, production included. This applies where other text here says a paid order is needed.
