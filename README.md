# DeviceGuard — Custom F-Droid App Repository

Self-hosted, zero-cost **F-Droid repository** for **DeviceGuard** (`com.deviceguard.android`), built automatically with `fdroidserver` via **GitHub Actions** and published over HTTPS on **GitHub Pages** — following the official [F-Droid App Repo Setup Guide](https://f-droid.org/en/docs/Setup_an_F-Droid_App_Repo/).

> **Why GitHub Actions?** The official `fdroidserver` tool runs natively on Linux/macOS (on Windows it requires WSL). Running `fdroid update --pretty` in `ubuntu-latest` GitHub Actions gives you a 100% genuine, cryptographically signed F-Droid repository (`index-v2.json`, `entry.jar`, `index-v1.jar`, `index.jar`, icons, QR code, and landing page) with zero server maintenance or hosting cost.

---

## Repository Contents

```text
.
├── .github/workflows/fdroid-pages.yml   # Automated fdroidserver build + GitHub Pages deploy
├── config.yml                           # F-Droid repo config (zero plaintext secrets)
├── icon.png                             # Repository icon (512x512)
├── metadata/
│   ├── com.deviceguard.android.yml      # F-Droid app metadata YAML
│   └── com.deviceguard.android/en-US/   # Fastlane-format descriptions, icon & changelog
├── repo/
│   ├── com.deviceguard.android_1.apk    # Signed release APK (v1.0.0, versionCode 1)
│   └── icon.png
├── .gitignore                           # Blocks all keystores, secrets & build artifacts
├── LICENSE                              # MIT License
└── README.md
```

---

## One-Time Setup on GitHub Web

### 1. Create a Public GitHub Repository
Create a new **public** repository on GitHub (e.g., `deviceguard-fdroid`), then push this folder:

```powershell
git remote add origin https://github.com/<USERNAME>/<REPO_NAME>.git
git push -u origin main
```

### 2. Add 4 Repository Secrets (Signing Keystore)
Go to **GitHub → Your Repo → Settings → Secrets and variables → Actions → New repository secret** and add:

| Secret Name | Value Source |
| :--- | :--- |
| `FDROID_KEYSTORE_BASE64` | Full single-line text from your local `fdroid-repo-keystore.base64.txt` |
| `FDROID_KEYSTORE_PASS` | Value from your local `fdroid-repo-secrets.txt` |
| `FDROID_KEY_ALIAS` | `deviceguard-repo` |
| `FDROID_KEY_PASS` | Value from your local `fdroid-repo-secrets.txt` |

> **Security:** Keep `fdroid-repo-keystore.p12` and `fdroid-repo-secrets.txt` strictly outside this repository and backed up securely. Losing this keystore means existing F-Droid users cannot verify future updates.

### 3. Enable GitHub Pages
Go to **GitHub → Your Repo → Settings → Pages**:
- Under **Build and deployment → Source**, select **`GitHub Actions`**.

### 4. Run the Workflow
Go to **GitHub → Your Repo → Actions → Build & Deploy F-Droid Repo → Run workflow** (or push any commit to `main`).

Once green, your F-Droid repository is live at:
```text
https://<USERNAME>.github.io/<REPO_NAME>/
```
And the raw F-Droid repo endpoint is:
```text
https://<USERNAME>.github.io/<REPO_NAME>/repo
```

---

## Add to F-Droid on Android

1. Open `https://<USERNAME>.github.io/<REPO_NAME>/` on your phone (or scan the displayed QR code).
2. Tap **Add to F-Droid** (uses the `fdroidrepos://` deep link with your SHA-256 fingerprint).
3. Refresh repositories in F-Droid and install **DeviceGuard**.

---

## Publishing a New App Version Later

1. Drop the new signed APK into `repo/` (e.g., `repo/com.deviceguard.android_2.apk`).
2. Add `metadata/com.deviceguard.android/en-US/changelogs/2.txt`.
3. Update `CurrentVersion` and `CurrentVersionCode` in `metadata/com.deviceguard.android.yml`.
4. Commit and push to `main` — GitHub Actions automatically rebuilds and publishes the signed index!

---

## Notes Before Sharing Publicly

- Update `SourceCode` and `IssueTracker` inside `metadata/com.deviceguard.android.yml` with your real GitHub Android source repository URL.
- Update the APK download button filename inside `.github/workflows/fdroid-pages.yml` when releasing newer versions.
- Note that DeviceGuard connects to the owner's self-hosted Firebase Realtime Database and uses Google Play Services Location for opt-in location sharing. That is transparent and fine for a personal custom F-Droid repo; submission to the **main official F-Droid repo** (`fdroiddata`) requires 100% FLOSS dependencies with zero Google Play Services / Firebase proprietary SDKs.

## License

MIT — see [`LICENSE`](LICENSE).
