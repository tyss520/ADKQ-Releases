# ADKQ Releases

This public repository contains ADKQ release installers and the `latest.json` update manifest only. The ADKQ source code repository remains private.

## Update manifest

The app checks the latest manifest at:

`https://github.com/tyss520/ADKQ-Releases/releases/latest/download/latest.json`

Manifest format:

```json
{
  "windows": { "version": "1.5.31", "url": "https://github.com/tyss520/ADKQ-Releases/releases/download/v1.5.31/ADKQ-Setup-1.5.31.exe", "sha256": "...", "notes": "..." },
  "android": { "version": "...", "url": "...", "sha256": "...", "notes": "..." },
  "ios": { "version": "...", "url": "...", "sha256": "...", "notes": "..." }
}
```

## SHA-256 note

SHA-256 in `latest.json` is used only to check that the downloaded file is complete and matches the manifest value. It is not, by itself, anti-tamper protection or proof of authenticity.

## First release

No installer release has been published yet. The first release will be published after the Windows 1.5.31 installer is built and verified.
