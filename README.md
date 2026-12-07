# Sonora

A music app for Android built with Kotlin and Jetpack Compose. Sonora combines a Media3 audio player with a custom 5-band equalizer, an offline vault, cloud-synced and collaborative playlists, personalized recommendations, and Gemini-powered features (taste insights and live audio transcription).

> Tagline: *Your soundscape, synced everywhere and cached offline.*

---

## Features

**Playback**
- Background playback through a Media3 `MediaSessionService` with notification and lock-screen controls
- Shuffle, repeat (all / one / off), seek, and queue handling
- Custom 5-band equalizer with presets and preamp, implemented as an ExoPlayer `AudioProcessor`
- Sleep timer with optional fade-out and "extend" support

**Library and playlists**
- Personal playlists synced with Cloud Firestore
- Collaborative playlists shared with an invite code or link
- Public playlists other users can discover
- Liked tracks, play history, and library search / filters

**Offline**
- Offline Vault: download tracks to the device and play them with Offline Mode on
- Download state tracked in a Room database

**Personalization and AI**
- "For You" recommendations and personalized mixes built from your listening habits
- AI taste insights with a headline, summary, and picks (Gemini through Firebase AI Logic)
- Live Transcribe: transcribe the microphone feed or a track's audio, streamed in real time

**Accounts and sharing**
- Sign in with Google (Credential Manager + Firebase Auth)
- Deep links: `sonora://collab/<code>`, `sonora://public/<id>`, and `https://sonora.app/...` equivalents
- Share helpers for social apps

---

## Tech stack

| Area | Technology |
|---|---|
| Language / UI | Kotlin, Jetpack Compose, Material 3 |
| Playback | AndroidX Media3 (ExoPlayer, MediaSession) |
| Local storage | Room (KSP) |
| Backend | Firebase: Auth, Cloud Firestore, App Check (reCAPTCHA / Debug), AI Logic |
| Sign-in | AndroidX Credentials + Google ID |
| Async | Kotlin Coroutines and Flow |
| Tests | JUnit4, Robolectric, coroutines-test, Compose UI test, Firebase rules unit testing |
| Build | Gradle (Kotlin DSL), version catalog |

**Targets:** `minSdk 24`, `targetSdk 36`, `compileSdk 36`. Application ID: `com.aistudio.sonoramusic.xkpqzm`.

---

## Project structure

```
app/src/main/java/com/example/
├── MainActivity.kt            # Entry point, auth gate, deep-link parsing
├── ai/                        # Gemini service, App Check setup
├── audio/                     # Microphone capture (LiveAudioRecorder)
├── data/
│   ├── catalog/               # Built-in track catalog + PersonalizationEngine
│   ├── firebase/              # Firestore repository and error handling
│   ├── local/                 # Room database (offline vault)
│   ├── model/                 # Data classes and UiState
│   └── offline/               # OfflineDownloadManager
├── player/                    # Playback service, controller, equalizer, sleep timer
└── ui/
    ├── SonoraApp.kt           # Scaffold and navigation
    ├── SonoraViewModel.kt
    ├── auth/                  # Sign-in screen
    ├── components/            # Player, EQ sheet, sleep timer, dialogs
    ├── screens/               # Home, Discover, Library, Transcribe, Offline, Playlist
    └── theme/                 # Colors, typography, theme
firestore.rules                # Firestore security rules
firestore.test.js              # Rules tests (emulator)
firebase.json                  # Emulator + rules config
```

---

## Getting started

### Prerequisites
- Android Studio (recent stable) with JDK 11 or newer
- An Android device or emulator running Android 7.0 (API 24) or newer
- A Firebase project (see below)
- Node.js 18+ and the Firebase CLI (only to run the Firestore rules tests)

### 1. Clone and open
```bash
git clone <your-repo-url>
cd fm-music
```
Open the folder in Android Studio and let Gradle sync.

### 2. Configure Firebase
1. Create a Firebase project and add an Android app with the application ID above (or change `applicationId` in `app/build.gradle.kts` to your own).
2. Download `google-services.json` and place it in `app/`.
3. Enable **Authentication → Google**, **Cloud Firestore**, and **Firebase AI Logic**.
4. Create a Firestore database and set its ID in `app/src/main/res/values/firebase_applet_config.xml` (`firestore_database_id`). The default value points to the original project's database.
5. Add your reCAPTCHA site key as `recaptcha_site_key` in the same file, and register the app in **App Check**.
6. Add your debug and release SHA-1 fingerprints to the Firebase Android app so Google Sign-In works. This generates `default_web_client_id`.

Without `google-services.json` the build only warns (`MissingGoogleServicesStrategy.WARN`), but sign-in and cloud features will not work.

### 3. Deploy the security rules
```bash
firebase deploy --only firestore:rules
```

### 4. App Check in debug builds
Debug builds use the App Check debug provider. Pass your debug token as an intent extra named `FIREBASE_APPCHECK_DEBUG_TOKEN`, or register the token printed in Logcat in the Firebase console.

### 5. Run
Select the `app` configuration and run on a device or emulator, or from the command line:
```bash
./gradlew installDebug
```

### Release signing
The release build reads signing details from environment variables:

| Variable | Purpose |
|---|---|
| `KEYSTORE_PATH` | Path to the keystore (defaults to `my-upload-key.jks` in the project root) |
| `STORE_PASSWORD` | Keystore password |
| `KEY_PASSWORD` | Key password (key alias is `upload`) |

```bash
./gradlew bundleRelease
```

Never commit keystores or passwords. `.env` and `debug.keystore` are already git-ignored.

---

## Testing

**Unit tests** (equalizer processor, library search, sleep timer protocol):
```bash
./gradlew testDebugUnitTest
```

**Instrumented tests** (device or emulator required):
```bash
./gradlew connectedDebugAndroidTest
```

**Firestore security rules** (uses the emulator on port 8085):
```bash
npm install --save-dev @firebase/rules-unit-testing
firebase emulators:exec --only firestore "node --test firestore.test.js"
```

---

## Data model (Firestore)

| Collection | Purpose |
|---|---|
| `users/{uid}` | Profile: display name, username, favorite genres, mood, offline mode |
| `users/{uid}/playlists` | Personal playlists |
| `users/{uid}/likedTracks` | Liked tracks |
| `users/{uid}/playHistory` | Listening history |
| `userDirectory/{uid}` | Public username lookup used for invites |
| `collaborativePlaylists/{id}` | Shared playlists with collaborator UIDs |
| `collabInvites/{code}` | Invite codes pointing to a collaborative playlist |
| `publicPlaylists/{id}` | Playlists published for other users |

The rules in `firestore.rules` validate field types, sizes, and allowed update paths for every collection.

---

## Current limitations

- The catalog is a small built-in set of tracks bundled as WAV files in `res/raw`; there is no remote streaming yet.
- "Downloads" copy the bundled audio into app storage to simulate an offline vault.
- Live Transcribe sends microphone audio to Gemini; make sure users understand this before enabling it.
- Release builds currently have code shrinking disabled.

---

## Contributing

1. Fork the repository and create a feature branch.
2. Keep changes focused and add tests where it makes sense.
3. Run `./gradlew testDebugUnitTest` and the rules tests before opening a pull request.

---

## License

Add a license file (for example MIT or Apache-2.0) and state it here.
