# app-releases

Release APKs and update manifests for Dan's Android apps.

The source code lives in private repositories. This public repository holds
only finished, release-signed APK files and the JSON update manifests the
apps check to offer in-app updates:

- `nacl-magnum-opus.json` — update manifest for NACL Magnum Opus
- `chemoezspot.json` — update manifest for ChemoEZSpot

The manifests and APKs will appear here on the first publish from each app's
CI pipeline. Each manifest names the latest version, the APK download URL,
and its SHA-256 checksum; the apps verify the checksum before offering an
install, and updates are never forced.

Nothing else belongs in this repository: no source code, no signing keys,
no secrets.
