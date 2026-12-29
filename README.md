# Agoré Android

Android WebView companion for [Agoré](https://github.com/JJTGG/Agore), the independent social platform. This is a native shell for the existing web service, not a separate social backend.

## What is implemented

- Java activity containing a WebView pointed at the Agoré web application.
- Navigation, OAuth callback handling, file selection, connection recovery and loading indicators.
- Android notification channel and Firebase Messaging dependency; end-to-end push delivery is not established by the dependency alone.

```mermaid
flowchart LR
  A[Android activity] --> W[WebView]
  W --> B[Agoré web service]
  A --> C[OAuth callback and file picker]
```

## Build

Android SDK 36, JDK 17, Gradle 9.6 (as configured in the workflow); minimum Android API 26. Version 0.1.0.

```bash
gradle assembleDebug
```

The [APK build workflow](.github/workflows/android-apk.yml) creates debug APK artifacts for validation. A successful debug build is not a store release or device-level test. Use the workflow's current downloadable artifacts if available; older artifacts may have expired.

[Web app](https://agore.vercel.app)
