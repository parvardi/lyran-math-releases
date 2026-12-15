# Lyran Math — downloads

This repository holds the installers of the Lyran Math apps and nothing else: no source code.

**Download from <https://lyranmath.com/download>** — that page always links the newest version and says what to
know before installing each file.

| File | For |
| --- | --- |
| `Lyran-Math-macOS-universal.dmg` | macOS, Apple Silicon and Intel — signed with a Developer ID and notarized by Apple |
| `Lyran-Math-Windows-x64-setup.exe`, `Lyran-Math-Windows-x64.msi` | Windows 10 and 11, 64-bit — not code-signed yet: SmartScreen warns |
| `Lyran-Math-Linux-x86_64.AppImage`, `Lyran-Math-Linux-amd64.deb` | Linux, 64-bit |
| `Lyran-Math-Android.apk` | Android 7.0 and later — a direct download, signed by Lyran Math |
| `SHA256SUMS.txt` | the SHA-256 checksum of each file above |

To check a download: `shasum -a 256 -c SHA256SUMS.txt` (macOS), `sha256sum -c SHA256SUMS.txt` (Linux), or
`Get-FileHash <file> -Algorithm SHA256` (Windows) and compare.

Help: <https://lyranmath.com/support> · Privacy: <https://lyranmath.com/privacy>
