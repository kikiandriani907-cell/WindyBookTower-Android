# Windy Book Tower Android package

This package wraps the existing offline HTML game in an Android WebView using Capacitor.

## Build APK with GitHub Actions
1. Create a GitHub repository and upload all contents of this folder to its root.
2. Open **Actions** tab. If prompted, enable workflows.
3. Run **Build Windy Book Tower APK** (or push to `main` to trigger it).
4. Wait for the workflow to finish successfully.
5. Open the successful run, scroll to **Artifacts**, and download `WindyBookTower-debug-apk`.
6. Extract the downloaded ZIP to get `app-debug.apk`, then install on your Android phone.

## Offline / ads
The game assets are bundled locally in `www/index.html`. This package does not add ads, analytics, accounts, or internet-dependent game assets.

## App ID
`com.windybooktower.game`
