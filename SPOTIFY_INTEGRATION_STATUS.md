# Spotify integration status

Spotify is a primary streaming destination in the app. The original local music library and playback remain available alongside it.

## Spotify features

- Authorization Code with PKCE; the Android app does not contain a Spotify client secret.
- Encrypted storage for Spotify access and refresh tokens.
- Spotify catalog search for tracks, albums, artists, and playlists (up to 10 results per type, matching Spotify's current development-mode API limit).
- Spotify Connect playback controls and current-track information.
- Available Connect device list and playback transfer when Spotify reports compatible devices.
- Read the Spotify queue and add a searched track to it.
- Read recently played Spotify tracks.
- Read, save, and remove tracks in the Spotify library using the current `/me/library` endpoints for changes.
- Existing local playback, system media session, queue, lyrics, local history, favorites, artwork cache, and responsive layouts remain part of PixelPlayer.

## Spotify setup and limits

- The redirect URI is `com.lostf1sh.pixelplayeross://callback`. Add that exact URI to the Spotify Developer Dashboard app before signing in.
- The existing public Spotify Client ID is kept in `app/build.gradle.kts`. Client IDs identify a Spotify app and are public; never add a Client Secret to the Android app or repository.
- After installing an updated build with the expanded Spotify permissions, disconnect and reconnect Spotify once so the account can grant the added library and listening-history access.
- Audio is played by Spotify's own app/device. PixelPlayer does not stream or download Spotify audio.
- Spotify Connect device switching and remote playback controls depend on available devices and Spotify account/API eligibility. Adding to the Spotify queue may require Premium.
- Lyrics are not supplied by the Spotify Web API. The existing lyrics tools apply to supported local sources.
- Spotify's 2026 Development Mode rules require the app owner to have Premium and limit a new app to five allowed users. Spotify controls access and playback eligibility.

## OAuth callback

The launcher activity handles the custom-scheme callback and validates the OAuth `state` before exchanging the authorization code with the PKCE verifier. Tokens are encrypted on the device. The URI in the dashboard, Gradle BuildConfig, and Android manifest must match exactly.

## Build verification

Run `:app:assembleDebug` from the extracted `PixelPlayerOSS-main` directory with Java 21, Android SDK platform 37, and network access for Gradle dependencies. The previously supplied environment report could not complete Gradle's download because network/DNS access was unavailable. See `SETUP.md` in the upload bundle for the GitHub Actions steps.

## Official Spotify references

- [Redirect URI requirements](https://developer.spotify.com/documentation/web-api/concepts/redirect_uri)
- [Spotify Web API February 2026 changes](https://developer.spotify.com/documentation/web-api/references/changes/february-2026)
- [Spotify Development Mode migration guide](https://developer.spotify.com/documentation/web-api/tutorials/february-2026-migration-guide)

Spotify is the default launch destination on fresh installs. Existing saved launch-tab preferences are kept; select Spotify under Settings → Appearance → Default Tab to switch an existing install.
