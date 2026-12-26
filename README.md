# lxc-android-plugins-dist

**Distribution only.** This repository holds the signed plugin packages
that the LxcAndroid app downloads at runtime — `index.json` plus
`dist/<plugin-id>-<version>.apk` and its `.sig` (ECDSA P-256 signature
over the exact APK bytes, produced by the distributor with
`lxc-android-plugins/tools/publish.py`).

The app verifies the sha256 in the index and the signature against its
pinned public key before loading anything; unsigned or corrupt packages
are refused. Source code lives in the private `lxc-android-plugins`
repository — nothing here is available to build from, by design: binaries
are public so the app can fetch them anonymously, trust comes from the
signature, not from secrecy.

Layout:

- `index.json` — one entry per plugin version (id, version, description,
  capabilities, min host version, file, signature, sha256, size)
- `dist/` — the signed plugin APKs and their signatures
