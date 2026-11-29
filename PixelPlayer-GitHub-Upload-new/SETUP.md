# PixelPlayer Spotify setup and GitHub Actions upload

## Connect Spotify in the app

1. In the Spotify Developer Dashboard, open the app for the existing Client ID.
2. Add this exact redirect URI and save it: `com.lostf1sh.pixelplayeross://callback`.
3. Confirm the app owner meets Spotify's current Development Mode requirements. New Development Mode apps require the owner to have Premium and can allow up to five users.
4. Install and sign in to the official Spotify app on the Android phone, Chromebook, or other Android device.
5. Build and install the PixelPlayer APK, open the **Spotify** destination, and select **Connect Spotify**.
6. Approve the requested access in Spotify. When upgrading from a previously connected build, choose **Disconnect Spotify**, then connect again once to grant the added saved-track and recent-history permissions.
7. Use Spotify Search, the Connect device selector, queue, recently played, and Spotify favorites from the Spotify screen. Local music remains in the existing Library and Search screens.

No Spotify password is entered into PixelPlayer. The app uses PKCE and does not require a client secret. Do not add a client secret or signing key to the source ZIP or GitHub repository.

## Replace the source ZIP in your private GitHub repository

The existing workflow expects these files at the repository root: `PixelPlayerOSS-Spotify-CI.zip`, `build.gradle.kts`, `SPOTIFY_INTEGRATION_STATUS.md`, `src/main/AndroidManifest.xml`, and `.github/workflows/build.yml`.

1. Download and unzip the updated `PixelPlayer-GitHub-Upload.zip` delivered with this update.
2. Open your **private** PixelPlayer GitHub repository and select **Add file → Upload files**.
3. Upload/replace `PixelPlayerOSS-Spotify-CI.zip`, `build.gradle.kts`, `SPOTIFY_INTEGRATION_STATUS.md`, and `src/main/AndroidManifest.xml`. Keep `.github/workflows/build.yml` in its existing location and do not replace or delete it.
4. Commit the upload to your existing `main` or `master` branch. The workflow starts on a push to either branch.
5. To run it manually instead, open the repository's **Actions** tab, select **Build PixelPlayer APK**, choose **Run workflow**, and run it on `main` or `master`.
6. When the run finishes successfully, open the run, find **Artifacts**, and download **PixelPlayer-APK**. GitHub bundles the APK artifact as a ZIP; extract it before installing the APK.

## What the build does

The existing workflow extracts `PixelPlayerOSS-Spotify-CI.zip`, overlays the supplied module Gradle file, manifest, and integration status into the extracted source, builds `:app:assembleDebug`, then uploads the APK. The workflow file is preserved as-is.

## Spotify platform limits

Spotify playback is remote: PixelPlayer sends commands to Spotify Connect and never handles Spotify audio. A compatible active device is needed for remote playback; some playback and queue operations can depend on the account plan. Spotify does not provide lyrics through this Web API, so lyric display remains for supported local sources. Spotify's API can also limit access, users, and request rates; these controls are managed by Spotify.

Official references: [Redirect URI requirements](https://developer.spotify.com/documentation/web-api/concepts/redirect_uri), [February 2026 Web API changes](https://developer.spotify.com/documentation/web-api/references/changes/february-2026), [Development Mode migration guide](https://developer.spotify.com/documentation/web-api/tutorials/february-2026-migration-guide).

On a fresh install Spotify is the default launch destination. If this app already has a saved launch-tab preference, choose **Settings → Appearance → Default Tab → Spotify** to make Spotify open first. Home, local Search, and Library remain available in the app navigation.
