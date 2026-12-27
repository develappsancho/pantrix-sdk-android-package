# Changelog

The releases of the Pantrix Android SDK, newest first. Versions follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-12-27

The first stable version. What you write against it works with every 1.x.

- **Analytics:** events of your own, screens, sessions, interactions, users.
- **Stability:** crashes, native crashes, ANRs and handled errors, readable from minified builds with the Gradle plugin.
- **Performance:** launch times, CPU, memory, network, the HTTP calls of OkHttp and Ktor, and the size of each version.
- **Privacy:** everything goes to your own server. Secrets are masked on the device, bodies are off until you turn them on,
  and with `autoStart(false)` nothing is collected before the user agrees.
- **For Jetpack Compose:** screens of Navigation and Navigation 3, clicks and scrolls.
- **While you develop:** the inspector, bug reports and a home screen widget, none of them in your release build.

It works from Android 7 (API 24) on. How to set it up: the README.

**Coming from a beta?** The SDK has a new address, `https://maven.pantrixapp.com`. The betas are not there. In
`settings.gradle.kts`, wherever the old one is:

```kotlin
exclusiveContent {
    forRepository { maven { url = uri("https://maven.pantrixapp.com") } }
    filter { includeGroupByRegex("com\\.pantrix.*") }
}
```

Some names have changed as well:

| Before | Now |
| --- | --- |
| `Pantrix.trackScreenView(className)` | `Pantrix.trackScreen(name)` |
| `Pantrix.trackComposeScreenView(className)` | `Pantrix.trackComposeScreen(name)` |
| `Pantrix.unsetUserProperty(key)` | `Pantrix.removeUserProperty(key)` |
| `Pantrix.setCdId(cdId)`, `getCdId()` | `Pantrix.setCustomDeviceId(id)`, `getCustomDeviceId()` |
| `Pantrix.trackException(e, attrs = …)` | `Pantrix.trackException(e, attributes = …)` |
| `Pantrix.trackHttp(url, path, method, …)` | `Pantrix.trackHttp(url, method, …)`; the path is read from the url |
| `com.pantrix.core.config.StorageEncryption` | `com.pantrix.api.StorageEncryption` |
| `com.pantrix.core.processors.event.data.interaction.InteractionType` | `com.pantrix.api.InteractionType` |
| `PantrixOkHttpApplicationInterceptor(collector)` | `PantrixOkHttpApplicationInterceptor()` |
| `PantrixEventListenerFactory(collector, delegate)` | `PantrixEventListenerFactory(delegate)`, or without one |
| `metadata = …` of `trackClick`, `trackClicks`, `trackedClick` | `attributes = …` |
| `PantrixScreenTracking(navController)` | `TrackScreens(navController)` |
| `PantrixScreenNavTracking(backStack)` | `TrackScreens(backStack)` |
| `PantrixFeedback.configure(…)` | `PantrixFeedback.updateConfig(…)` |
| `PantrixInspector.isEnabled()` | `PantrixInspector.isInitialized()` |
