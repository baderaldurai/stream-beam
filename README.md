# Stream Beam

A minimal, cinematic IPTV client for Android and Linux that connects to any Xtream Codes provider.

This repository is the **release channel only**: signed APKs, checksums and release
notes. No source code.

## Install

1. Download the newest `Stream-Beam-0.8.1-android.apk` from [Releases](../../releases/latest).
2. Open it on the phone and allow installing from this source when prompted.

Or let [Obtainium](https://github.com/ImranR98/Obtainium) handle updates:

- Add app → `https://github.com/baderaldurai/stream-beam`
- Filter APKs by regex: `^Stream-Beam-\d+\.\d+\.\d+-android\.apk$`
- Grant Obtainium "install unknown apps" to allow background updates

Updates install over the existing app; no uninstall needed.

## Build facts

| | |
|---|---|
| Package | `com.streambear.streambeam` |
| Version | 0.8.1 (versionCode 4) |
| Min / target SDK | 24 / 35 |
| Size | 6.4M, universal () |
| Signature | `CN=Stream Beam, OU=Mobile, O=Stream Beam, L=Unknown, ST=Unknown, C=US` |
| Signing cert SHA-256 | `e6f9d1d2ab2cec8c33c5255fb1bbed9b5e3ea7c1dbe14149934594b988fd3190` |

The current APK's SHA-256:

```
42b813b570a61502a6595030e2d34bb7ab2af0c32f74e8a08c5699ad779babf3  Stream-Beam-0.8.1-android.apk
```

Each release also ships a `SHA256SUMS` file:

```bash
sha256sum -c SHA256SUMS
```
