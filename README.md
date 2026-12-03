# TRACE

TRACE ("Research & Discovery Engine") is a native Android app that helps people turn everyday problems into structured research projects. Users log problems and field evidence, get Gemini-generated research guidance, browse curated topics and datasets, and track live U.S. federal grant opportunities pulled from the public Grants.gov API.

> **Status:** portfolio / prototype project. It has not been published to Google Play, and this repository makes no claim of real-world users. The app was scaffolded in Google AI Studio and then built on.
>
> **Not a safety app.** There is no SMS, voice-call, push-notification, location or emergency feature in this codebase. The manifest only requests `INTERNET` and `ACCESS_NETWORK_STATE`.

## Features

The main screen has five tabs (see `MainNavTab` in `ui/screens/MainScreen.kt`), plus Library and Profile screens:

| Tab / screen | What it does |
|---|---|
| Problems Lab | Create and edit "problem investigations" and attach field evidence. Stored per user in Firestore. |
| Explore | Curated, hard-coded research topics. |
| AI Assist | Gemini prompts via Firebase AI Logic: simplify a paper, find research gaps, draft a hypothesis and methodology, generate survey questions, draft an executive summary. |
| Data | Built-in sample datasets for analysis. |
| Grants | Live Grants.gov opportunities (cached offline), plus a hard-coded fallback catalog. Users can track opportunities and move them through stages. |
| Library | Saved reading items with bookmarks and notes. |
| Profile | Display name, interest track, research level. |

Authentication is Google Sign-In (Credential Manager) exchanged for a Firebase Auth credential.

## Tech stack

- Kotlin, Jetpack Compose, Material 3, Coil
- MVVM: `ViewModel` + coroutines/Flow
- Retrofit 2 + OkHttp + Moshi (codegen via KSP) for REST
- Room for the offline grants cache
- WorkManager for periodic background sync
- Firebase: Authentication, Cloud Firestore, App Check (reCAPTCHA provider, debug provider in debug builds), Firebase AI Logic (Gemini)
- Android Credentials API + Google ID
- Tests: JUnit, Robolectric, coroutines-test, Firestore emulator-based rules tests
- `minSdk 24`, `targetSdk 36`, applicationId `com.aistudio.trace.rdeng`, version `1.0`
- Gradle Kotlin DSL with a version catalog (`gradle/libs.versions.toml`)

## Architecture

```
UI (Compose screens)  ->  ViewModels  ->  Repositories  ->  Data sources
                                                            |- Firestore (user data)
                                                            |- Room (cached grants)
                                                            |- Grants.gov REST (Retrofit)
                                                            '- Gemini (Firebase AI Logic)
```

- `TraceRepository` wraps Firestore under `users/{uid}/...` (`problems`, `problems/{id}/evidence`, `library`, `tracked_opportunities`). It also holds the curated topics, datasets and fallback grant catalog, and seeds sample data for a new user.
- `LiveGrantsRepository` is the single source for live grants: it fetches from the API, maps to Room entities, and the UI observes the cache as a `Flow`.
- `AiResearchRepository` builds prompts and returns a sealed `AiResult` (Success/Error) with a timeout.
- `firestore.rules` denies everything by default and validates ownership (`request.auth.uid`), field types and size limits per collection.

## API integration: Grants.gov

`data/remote/GrantsGovApiService.kt` is a Retrofit interface against `https://api.grants.gov/` (no API key):

- `POST v1/api/search2` returns posted/forecasted opportunities, newest first (20 rows).
- `POST v1/api/fetchOpportunity` returns details (synopsis, award floor/ceiling, dates).

`LiveGrantsRepository.syncLiveGrants()`:

1. Searches (optionally by keyword) and checks the API `errorcode`.
2. Enriches the top 6 hits with detail calls in parallel (`async`/`awaitAll`). Per-item failures are tolerated.
3. Strips HTML from synopses, formats award ranges, classifies the category by title keywords.
4. Replaces the Room cache in one DAO call. Failures come back as `Result.failure`; coroutine cancellation is rethrown.

Network behavior: 15s connect, 20s read, 15s write timeouts; OkHttp logging at `BASIC` level.

## Background work

`data/worker/GrantsSyncWorker.kt`:

- `GrantsSyncScheduler.schedulePeriodicSync()` (called from `MainActivity`) enqueues a unique periodic job every **12 hours**, requiring a connected network, with `ExistingPeriodicWorkPolicy.KEEP`.
- `GrantsSyncWorker` (a `CoroutineWorker`) runs `syncLiveGrants()`. It returns `retry()` for `IOException` while `runAttemptCount < 3`, otherwise `failure()`.
- The repository also exposes `isCacheStale()` (6-hour threshold) for foreground refresh decisions.

## Setup, build and run

Requirements: Android Studio (recent), JDK 21, Android SDK 36.

1. Clone the repo and open it in Android Studio.
2. Firebase config (not committed): create your own Firebase project, enable Google sign-in, Firestore and Firebase AI Logic, and place your `google-services.json` in `app/`. Sign-in reads `default_web_client_id`, which the Google Services plugin generates from that file. Without it the build only warns, and sign-in will not work.
3. Environment variables (names only): `GEMINI_API_KEY` is documented in `.env.example` (commented out). The code calls Gemini through Firebase AI Logic, so Firebase project setup is what matters. Copy `.env.example` to `.env` (git-ignored) if you need local values.
4. Release signing uses `KEYSTORE_PATH`, `STORE_PASSWORD`, `KEY_PASSWORD`. These are only needed for a release build.
5. Build and install: `./gradlew assembleDebug` is not available because the Gradle wrapper script is not committed. Use Android Studio or a local Gradle install (CI uses Gradle 9.3.1): `gradle assembleDebug`.
6. Unit tests: `gradle testDebugUnitTest`. The Firestore rules tests expect the Firebase emulator (`firebase.json` configures it on port 8085).

## Download the debug APK

This is a **debug build** signed with a debug key. It is not a Play Store release.

- Latest builds: the **Releases** page. The `Build & Release Debug APK` workflow publishes `app-debug.apk` on every push to `main`.
- A copy is also committed at `APK_DOWNLOAD/app-debug.apk` (about 29 MB).
- You may need to allow installs from unknown sources. Sign-in depends on the Firebase project the APK was built with.

## CI

`.github/workflows/build-debug-apk.yml` builds on push to `main` (and manually): JDK 21, Android SDK 36, generates a debug keystore if none exists, copies `.env.example` to `.env`, runs `gradle assembleDebug`, uploads the APK as an artifact and creates or updates a GitHub Release `v1.0.<run_number>`. CI does not run tests.

## Project structure

```
app/src/main/java/com/example/
  MainActivity.kt        entry point, App Check setup, schedules sync
  data/
    local/               Room database, DAO, cached grant entity
    model/               domain models (profile, problems, library, opportunities)
    remote/              Retrofit GrantsGovApiService + DTOs
    repository/          TraceRepository, LiveGrantsRepository, AiResearchRepository
    worker/              GrantsSyncWorker + scheduler
  ui/{screens,viewmodel,components,theme}
  util/                  App Check and Firestore error helpers
app/src/test/            unit, Robolectric and Firestore-rules tests
firestore.rules, firebase.json, firebase-blueprint.json
```

## Limitations and roadmap

- No Gradle wrapper committed; `google-services.json` is required to run fully.
- The Gemini model name in `AiResearchRepository` should be checked against a model that exists in your Firebase project.
- CI only builds; it does not run tests or lint.
- Much content (topics, datasets, fallback grants) is hard-coded sample data.
- Release builds have minification disabled.
- Ideas: move the APK to Releases only, run tests in CI, add pagination and keyword search UI for the grants feed, add a Gradle wrapper.
- Not implemented: iOS, SMS/voice APIs, push notifications, location, emergency features.
