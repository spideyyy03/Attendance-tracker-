# Release APK signing (Xiaomi GetApps)

The CI workflow now expects a persistent upload keystore. Create it once and keep a private backup. **Do not commit the keystore, its passwords, or the Base64 text to this repository.** Losing the keystore can prevent you from updating an app already published with that signing identity.

## 1. Create your upload keystore

On a trusted computer with Java's `keytool` installed, run:

```sh
keytool -genkeypair -v -keystore attendance-upload.jks -alias attendanceupload -keyalg RSA -keysize 2048 -validity 10000
```

Choose strong passwords when prompted. Keep the keystore file and both passwords in a secure backup. The alias in this example is `attendanceupload`.

## 2. Add four Actions secrets

Open the repository on GitHub:
**Settings → Secrets and variables → Actions → New repository secret**

Create these secrets:

| Secret name | Value |
|---|---|
| `ANDROID_KEYSTORE_BASE64` | Base64 encoding of the complete `attendance-upload.jks` file (one line) |
| `ANDROID_KEYSTORE_PASSWORD` | Keystore password |
| `ANDROID_KEY_ALIAS` | `attendanceupload` (or the alias you chose) |
| `ANDROID_KEY_PASSWORD` | Key password |

To produce the Base64 value:

- macOS/Linux: `base64 -w 0 attendance-upload.jks` (on macOS use `base64 attendance-upload.jks | tr -d '\\n'`)
- Windows PowerShell: `[Convert]::ToBase64String([IO.File]::ReadAllBytes("attendance-upload.jks"))`

Paste the Base64 output into the secret value field. Never paste passwords or keystore contents into chat, issues, commits, or workflow logs.

## 3. Build and verify

Open **Actions → Build APK → Run workflow**. A successful run uploads the artifact **AttendanceTracker-Signed-APK** containing `app-release.apk`. The workflow validates the keystore and runs Android's `apksigner verify --verbose --print-certs` before uploading.

The keystore is a long-term publishing credential. Back it up securely and use the same key for every update to this app. Do not rotate it for an ordinary version update.
