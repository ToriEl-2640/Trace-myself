# TRACE

TRACE is an Android "Research & Discovery Engine": it helps people turn everyday problems into structured research and funding opportunities. Application ID `com.aistudio.trace.rdeng`.

## Features

Five tabs (`MainScreen.kt`):
- **Problems Lab**: guided investigation of an everyday problem in six steps (problem statement, existing research, unaddressed gaps, evidence notes, proposed solutions, opportunity summary), with field evidence attached to each problem.
- **Explore**: topic explorer that can hand a topic to the Lab or AI Assist.
- **AI Assist**: Gemini-powered tools via Firebase AI Logic (simplify a research paper into plain language, identify research gaps, and similar prompts in `AiResearchRepository`).
- **Data**: data workspace.
- **Grants**: live funding opportunities from the public Grants.gov search API, cached locally in Room and refreshed in the background by WorkManager every 12 hours.

Also: Google sign-in through Firebase Auth and Credential Manager, a profile screen, and a saved library.

## Stack

Kotlin 2.x, Jetpack Compose (Material 3), Firebase (Auth, Firestore, AI Logic, App Check with reCAPTCHA/debug providers), Room, WorkManager, Retrofit + Moshi + OkHttp, Coil, Secrets Gradle plugin. `minSdk 24`.

## Architecture

`app/src/main/java/com/example/`: `data/model`, `data/repository` (Firestore, AI, Grants), `data/remote` (Grants.gov API), `data/local` (Room), `data/worker`, `ui/screens`, `ui/viewmodel`, `util`.

Firestore layout: `users/{uid}` with subcollections `problems/{problemId}` and `problems/{problemId}/evidence`. Access is locked to the signed-in owner by `firestore.rules` (default deny, field validation); the schema is described in `firebase-blueprint.json`.

## Build and run

1. Install Android Studio and JDK 21 (the CI uses 21).
2. Create or reuse a Firebase project with Auth (Google provider), Firestore and Firebase AI Logic enabled, and put your `google-services.json` in `app/` (git-ignored). Without it the build only warns.
3. Deploy `firestore.rules` to your Firestore database (`firebase.json` references a specific database ID, replace it with yours).
4. Open the project in Android Studio and run the `app` configuration, or with Gradle 9.3.1: `gradle assembleDebug`. Debug builds are signed with `debug.keystore` in the project root (git-ignored; the CI generates one).
5. `.env.example` is the template for the Secrets plugin; copy it to `.env` if you need local values. No key is required by default.

Tests in `app/src/test` include Firestore rule tests that expect the Firebase emulator (ports in `firebase.json`).

## Debug APK

The workflow `.github/workflows/build-debug-apk.yml` builds a debug APK on every push to `main` and publishes it as a GitHub Release. A copy also sits in `APK_DOWNLOAD/`; prefer the Releases page.

## Limitations

- Debug-signed builds only; no release signing is configured in CI.
- Requires a Firebase project and network access; there is no offline mode beyond the cached grants.
