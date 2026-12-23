# Development

[← Documentation](README.md)

## Requirements

- JDK 17+
- Android SDK compile **37.2**, targetSdk **36**, minSdk **26**
- NDK and CMake as installed by [`.github/workflows/ci.yml`](../.github/workflows/ci.yml)
- `ANDROID_HOME` set

Inference needs **arm64** hardware. Debug builds also ship `x86_64` native stubs so an
emulator can open the UI; token generation still requires arm64.

## Layout

```
app/                      Kotlin + Compose application
llama-bro-sdk/            JNI wrapper around llama.cpp + mtmd
models.json               downloadable catalog (kept in sync with assets)
app/src/main/assets/      models.json, capabilities.json, benchmark fixtures
scripts/prompt-benchmark/ offline prompt, tool, and inject benchmarks
scripts/fetch-llama-cpp.sh
scripts/gradle-release.sh
scripts/release.sh
docs/                     architecture, testing, development
```

## Build and test

```bash
bash scripts/fetch-llama-cpp.sh
./gradlew :app:assembleDebug
./gradlew test
./gradlew lint :llama-bro-sdk:lint
```

CI runs unit tests, JaCoCo coverage, lint, a debug APK build, APK content checks, and a
benchmark smoke job that keeps `capabilities.json` in sync. CodeQL and Dependabot run on
GitHub.

Gradle resolves Google Maven, then the Google GCS mirror of Maven Central
(`https://maven-central.storage-download.googleapis.com/maven2/`), then Maven Central.
The mirror is there because GitHub-hosted runners can receive HTTP 429 from
`repo.maven.apache.org`.

## Catalog sync

If you change a model or a capability, keep these files aligned:

- `models.json`
- `app/src/main/assets/models.json`
- `app/src/main/assets/capabilities.json`
- `scripts/prompt-benchmark/capabilities.json`

CI fails when the two `capabilities.json` copies differ.

Production prompts live in `PromptProfile.kt`. Mirror model-specific behavior in
`scripts/prompt-benchmark/`.

## Release

Maintainers:

```bash
export LOCALCHAT_KEYSTORE_PASS='…'   # or POCKETAI_KEYSTORE_PASS
bash scripts/gradle-release.sh       # → dist/app-release.apk
bash scripts/release.sh              # local build + GitHub Release
```

Or: GitHub → Actions → Release → Run workflow (`LOCALCHAT_KEYSTORE_PASS` secret).

Do not commit the keystore, passwords, or `local.properties`. See [SECURITY.md](../SECURITY.md).

## Screenshots and demo video

`docs/images/phone_demo.mp4` is a recording of Pocket-AI v1.0.3 on a Galaxy S25 Ultra:
home screen, model catalog, and an on-device Llama 3.2 3B reply. The README landing image is
`docs/images/phone_demo.webp`.

## Coverage

The Codecov badge covers unit-testable Kotlin. Compose UI, `MainActivity`, the JNI bridge,
and the on-device benchmark are excluded in [`codecov.yml`](../codecov.yml). The layered
plan is in [TESTING.md](TESTING.md).
