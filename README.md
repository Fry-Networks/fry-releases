# Fry Networks Public Releases

Official public release asset repository for **Fry Networks** Android (AOSP / Huawei) applications.

All APKs published here are built for pure **AOSP** compatibility with **zero proprietary mobile-services dependencies**:
- **0 Google Mobile Services (GMS)** (`com.google.android.gms`, Firebase, Play Core)
- **0 Huawei Mobile Services (HMS)** (`com.huawei.hms`)
- **0 AppGallery / AGConnect** (`com.huawei.agconnect`, `agconnect-services.json`)

They install directly on stock Android, de-Googled AOSP devices, and Huawei EMUI / HarmonyOS devices without Play Store or AppGallery.

## Applications

| Application | Package ID | Latest Release | Status |
| :--- | :--- | :--- | :--- |
| **Fry Networks Mobile (`fry-mobile`)** | `com.frynetworks.mobile` | `v0.1.0` | Direct AOSP/Huawei APK published via GitHub Releases |
| **Fry-PoW-MultiMiner** | `com.frynetworks.pow` | `v1.0.3` (upstream) | Release pending |

## Verifying Downloads

Every release includes a `SHA256SUMS.txt` manifest alongside the signed APK. Before installing on a device, verify both the file checksum and the APK signing certificate:

```bash
# 1. Verify APK integrity against the published SHA-256 checksum
sha256sum -c SHA256SUMS.txt

# 2. Verify APK signature and inspect the signing certificate fingerprint
apksigner verify --verbose --print-certs <app>.apk
```

## Installing on Android / Huawei Devices

1. Download the signed `.apk` and `SHA256SUMS.txt` from the corresponding GitHub Release.
2. Verify the SHA-256 digest as shown above.
3. Transfer or open the `.apk` on your device and allow installation from unknown sources / external apps when prompted (no Google Play Store or Huawei AppGallery required).

## License

This repository is licensed under the **MIT + NO assistant License** — see [LICENSE](LICENSE) for full terms.
