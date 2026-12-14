# The Breakout Hub — Android wrapper

This repository packages the Railway-hosted website as an Android app using Capacitor 6 and GitHub Actions.

## App details

- App name: The Breakout Hub
- Android application ID: `com.thebreakouthub.app`
- Website: https://the-breakout-hub-production-b867f262.up.railway.app/
- Build outputs: debug APK and unsigned release AAB

## Project layout

```text
the-breakout-hub-android/
├── package.json
├── capacitor.config.json
├── resources/
│   ├── icon.png
│   └── splash.png
├── www/
│   └── index.html
└── .github/
    └── workflows/
        └── build-android.yml
```

## Build in GitHub

1. Create a new **public or private** GitHub repository named `the-breakout-hub-android`.
2. Upload the contents of this folder to the repository root (not the enclosing folder).
3. Ensure the default branch is named `main`.
4. Open **Actions** and enable GitHub Actions if prompted.
5. Push a commit to `main`, or choose **Build The Breakout Hub Android APK and AAB** → **Run workflow**.
6. When the run succeeds, open it and download the two artifacts:
   - `the-breakout-hub-debug-apk` — install on an Android phone for testing.
   - `the-breakout-hub-release-aab-unsigned` — unsigned Play Store bundle; it is not ready for Play upload.

## Important production and Play Store notes

- The configured Capacitor `server.url` loads the live Railway site. Capacitor documents this remote URL setting primarily for live-reload/development workflows. Before a production Play Store release, review the app architecture and Play policy requirements; a packaged local web build or a properly configured trusted web-content approach may be more suitable.
- The offline page is a local fallback document. It does not make the Railway website or live market data available offline.
- The workflow creates an **unsigned** release AAB. Google Play requires a signed upload bundle. Add a secure signing step using a release keystore and GitHub Actions secrets before publishing. Never commit a keystore or passwords to this repository.
- Verify that you have the rights to display any market data and that the app complies with Google Play financial-services, data disclosure, and privacy requirements.
- The package ID `com.thebreakouthub.app` should be treated as permanent once the app is published.

## Local build (optional)

Requires Node.js 20, Java 17, and Android build prerequisites:

```bash
npm install
npx cap add android
npx capacitor-assets generate --android
npx cap sync android
cd android
./gradlew assembleDebug bundleRelease
```
