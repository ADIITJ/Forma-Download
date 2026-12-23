# Forma for macOS

Forma brings notes, spreadsheets, presentations, project timelines and agent collaboration into a local workspace.

[**Download Forma for Apple Silicon Macs (.dmg)**](https://github.com/ADIITJ/Forma-Download/releases/latest/download/Forma-macOS-arm64.dmg)

[Download page](https://adiitj.github.io/Forma-Download/) · [Release details](https://github.com/ADIITJ/Forma-Download/releases/latest)

This is an early development build for Apple Silicon Macs. It is not signed with an Apple Developer ID or notarized. Open the disk image, drag Forma into Applications, then run this in Terminal, only for a copy downloaded from this repository:

```sh
xattr -dr com.apple.quarantine /Applications/Forma.app
```

Without it macOS may say the app is damaged. See the release for the SHA-256 checksum, and the download page for the full steps.

Updates are published automatically after the private application's tests and macOS build pass. This repository contains the public download and distribution workflow.
