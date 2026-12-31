<div align="center">

<img src="docs/assets/hero.svg" width="100%" alt="ClipSense: the clipboard that knows what you copied.">

[![Release](https://img.shields.io/github/v/release/zyvorai/clipsense?label=release&color=0071e3)](https://github.com/zyvorai/clipsense/releases)
[![License: Zyvor Production Licence v2.0](https://img.shields.io/badge/license-Zyvor_Production_Licence_v2.0-0071e3)](LICENSE)

[Quickstart](#quickstart) &nbsp;·&nbsp; [Documentation](#documentation) &nbsp;·&nbsp; [Website](https://zyvorai.github.io/clipsense/)

</div>

**Copy something messy or sensitive; paste something clean.**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/ux/native-history-json-dark.png">
  <img alt="The ClipSense History window with a JSON clip pretty-printed. Invented sample data." src="docs/ux/native-history-json-light.png" width="840">
</picture>

*The real app window, rendered with invented sample data and fake secrets.*

> **Mac App Store:** *Zyvor ClipSense* has been submitted to Apple and is awaiting review, so it is not available there yet. The store edition has its own [privacy policy](https://zyvorai.github.io/clipsense/privacy.html).

## Quickstart

You need macOS 27 or later on Apple silicon. The app works without a key.

```bash
brew install --cask zyvorai/tap/clipsense
```

Or download the DMG and its `.sha256` file from the [latest release](https://github.com/zyvorai/clipsense/releases/latest), check it, and drag **ClipSense** to Applications. The DMG is Developer ID signed and notarized by Apple. Full steps: [Install](docs/INSTALL.md).

For a 30-day trial key, write to [sales@zyvor.dev](mailto:sales@zyvor.dev?subject=ClipSense%20trial%20key) and enter it under **Licence…**.

## What you get

<table>
<tr>
<td width="33%" valign="top">

**Recognition**

Stack traces, JSON, kubeconfigs, secrets and JWTs, plus tracking links, Base64, Unix timestamps, terminal colour codes, CSV/TSV tables, e-mail and IP addresses, percent-encoded text and colour values.

</td>
<td width="33%" valign="top">

**Actions**

Redact, pretty-print or minify, decode JWT, Base64 and %XX, clean tracking links, convert times and colours, strip terminal colours, turn CSV into a Markdown table, mask e-mails and IPs, open a kubeconfig context in Terminal on a private copy.

</td>
<td width="33%" valign="top">

**Undo**

Restores the original clip, and History keeps it too.

</td>
</tr>
<tr>
<td width="33%" valign="top">

**Concealed clips**

Clips marked concealed by password managers are skipped, never read.

</td>
<td width="33%" valign="top">

**Encrypted history**

AES-256-GCM with the key only in your Keychain. Secret-bearing clips are not written to disk by default.

</td>
<td width="33%" valign="top">

**Checkable privacy**

`codesign -d --entitlements - /Applications/ClipSense.app` shows no entitlements, so no network client. The app is not sandboxed. [Privacy](docs/PRIVACY.md)

</td>
</tr>
</table>

## Coming in the next version

These are not released yet: they are not in the current download or in the Mac App Store submission that is awaiting review.

- **Pinned clips in the menu.** Pinned clips get their own list in the menu bar, with Option-Command-1 to 5 to copy them.
- **History filters.** Show only pinned clips, or only clips copied from one app.
- **Copy as.** Copy a clip trimmed, on a single line, shell-quoted, as a JSON string, as Base64 or as a Markdown code block. Not offered for clips that contain secrets.
- **Timed pause.** Pause for 5, 15 or 60 minutes. ClipSense resumes by itself, and what you copied during the pause is not read.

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

**The ClipSense source code is private.** This repository holds documentation, website and downloads.

Copyright © 2026 Zyvor AI Labs Private Limited · [zyvor.dev](https://zyvor.dev)

## Licence

**Free** on up to 3 nodes for your own use, production included.\
**Free to evaluate** for 60 days on any number of nodes (not for production).\
**Anything else** needs a paid order: [pricing](https://zyvor.dev/pricing) · sales@zyvor.dev

Covered by the [Zyvor Production Licence v2.0](LICENSE) with the
[Free Use Addendum](FREE-USE-ADDENDUM.md). Those files are the terms; this is a summary.
Earlier releases keep the licence they shipped with.

The app runs without a key; for a 30-day trial key write to sales@zyvor.dev. No data is lost when it ends.
