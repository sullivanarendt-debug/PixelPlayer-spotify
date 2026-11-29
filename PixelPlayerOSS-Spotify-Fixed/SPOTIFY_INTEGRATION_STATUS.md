# Spotify integration status

This source snapshot adds a native Spotify Web API integration to PixelPlayerOSS while leaving the local music player intact.

## Included

- Spotify account authorization using Authorization Code + PKCE (no client secret in the APK).
- Encrypted local storage for access and refresh tokens.
- Spotify catalog search for tracks, albums, artists, and playlists.
- Album/artist/playlist artwork in the Compose screen.
- Play selected tracks, albums, artists, and playlists through Spotify Connect.
- Play, pause, next, previous, and current-track metadata synchronization (polled every five seconds while the Spotify screen is active).
- Spotify account disconnect action.
- Existing local music playback remains unchanged.

## Spotify account and playback requirements

- Install and sign in to the official Spotify app on the Android device.
- Register the exact redirect URI `com.lostf1sh.pixelplayeross://callback` in the Spotify Developer Dashboard.
- Keep the supplied Client ID in `app/build.gradle.kts`; never add a Client Secret to the Android app.
- Spotify Connect playback commands need an active Spotify playback device. Spotify may require Premium for on-demand playback and remote playback controls.
- The app uses Spotify Web API endpoints for playback control, not an embedded audio stream. Spotify remains responsible for all audio playback.

## Android redirect handling

The main activity declares an custom-scheme callback intent filter for the registered redirect URI. The callback is validated using the OAuth `state` value, and the authorization code is exchanged using the PKCE verifier. Tokens are stored using AndroidX EncryptedSharedPreferences.

## Build verification

A Gradle compile was attempted. The Gradle wrapper could not download Gradle 9.6.1 because outbound network/DNS access was unavailable in the build environment. Open the project in Android Studio, allow Gradle sync, and run `:app:assembleDebug` to verify against your local Android SDK.
