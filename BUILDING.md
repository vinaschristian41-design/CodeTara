# Building CodeTara

CodeTara is a multi-module Gradle project. Do not compile individual Kotlin source files or import the repository as a single flat Android module in CodeAssist. The project relies on Gradle module wiring, Kotlin Multiplatform source sets, Compose compiler plugins, and the shared IntelliJ PSI/compiler dependencies.

## Requirements
- JDK 25
- Android SDK platforms 36 and 36.1
- Android build-tools 36.0.0
- Gradle wrapper included in this repository

## Build the Android app
From the repository root:

```bash
./gradlew :ide-android:assembleDebug --console=plain --stacktrace
```

The debug APK is written to:

```
app/ide-android/build/outputs/apk/debug/
```

## Build the framework tests
```bash
CI_CORE_ONLY=true ./gradlew test --console=plain --stacktrace
```

The GitHub Actions APK workflow builds the complete Android launcher with the full module graph and uploads the debug APK as a workflow artifact when the build succeeds.
