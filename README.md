# Pantrix Android SDK — Integration Guide

A complete, **self-contained** guide to integrating the **Pantrix Android SDK** — a self-hosted
observability SDK (analytics + performance + crash/ANR + HTTP) that ships as a single fused AAR
plus optional add-ons. Events are uploaded **only to the backend URL you configure** — never to
Pantrix or any third party. This single file is everything you need to integrate.

- **Current version:** `1.0.1`
- **Group id:** `com.pantrix.analytics`
- **Your app needs:** `minSdk` 24 (Android 7) or higher · `compileSdk` 36 · Android Gradle plugin 8.9.1 or later ·
  Kotlin 2.2 or later
- **The SDK brings along** OkHttp 5.4.0, Gson 2.15.0, `androidx.core` 1.18.0 and `androidx.sqlite` 2.7.1. An app that has an
  older one of these gets this version.

> **Important — add-ons need peer dependencies.** The add-on modules (Compose, Navigation, Ktor, the
> widget) declare their third-party libraries as **`compileOnly`**, so that you choose the version.
> That means **your app must already provide those libraries** (Compose, Navigation-Compose, Ktor,
> Glance, …). Each section below lists exactly what to add —
> if a peer is missing, the feature won't compile or simply won't activate.
>
> They work from these versions on: Compose 1.7 (BOM 2024.09.00), Navigation-Compose 2.8, Navigation 3 1.0,
> `lifecycle-runtime-compose` 2.8, Ktor 3.1, Glance 1.1 and SQLCipher 4.7.

---

## Contents

1. [Artifacts](#1-artifacts)
2. [Step 1 — Add the repository](#2-step-1--add-the-repository)
3. [Step 2 — Add the SDK](#3-step-2--add-the-sdk)
4. [Step 3 — Initialize](#4-step-3--initialize)
5. [`PantrixConfig` reference](#5-pantrixconfig-reference)
6. [API reference (`Pantrix`)](#6-api-reference-pantrix)
7. [Automatic data collection](#7-automatic-data-collection)
8. [HTTP tracking — OkHttp](#8-http-tracking--okhttp)
9. [HTTP tracking — Ktor](#9-http-tracking--ktor)
10. [HTTP tracking — other clients](#10-http-tracking--other-clients)
11. [Compose interaction tracking](#11-compose-interaction-tracking)
12. [Navigation-Compose screen tracking](#12-navigation-compose-screen-tracking)
13. [Navigation 3 screen tracking](#13-navigation-3-screen-tracking)
14. [Debug add-on — Inspector](#14-debug-add-on--inspector)
15. [Debug/QA add-on — Feedback](#15-debugqa-add-on--feedback)
16. [Debug add-on — Widget](#16-debug-add-on--widget)
17. [Storage encryption](#17-storage-encryption)
18. [R8 / ProGuard](#18-r8--proguard)
19. [Privacy & collected data](#19-privacy--collected-data)
20. [Recommended build-variant setup](#20-recommended-build-variant-setup)
21. [Troubleshooting](#21-troubleshooting)
22. [License](#22-license)

---

## 1. Artifacts

Everything shares one version (`1.0.1`). The **fused SDK** is the only required
dependency; the rest are opt-in add-ons. The right-hand column lists the **peer libraries you must
also have** (they're `compileOnly` in the SDK).

| Artifact | What it is | Typical wiring | You must also provide |
| --- | --- | --- | --- |
| `pantrix-sdk` | **Fused AAR** — the whole SDK (analytics + performance + crash/ANR + OkHttp tracking + native bridge). | `implementation` | — |
| `pantrix-inspector` | Debug-only on-device QA overlay. | `debugImplementation` | — |
| `pantrix-inspector-noop` | No-op twin of the inspector for release. | `releaseImplementation` | — |
| `pantrix-feedback` | Debug/QA bug-report UI (screenshot + annotate + email). | `debugImplementation` | — |
| `pantrix-feedback-noop` | No-op twin of feedback for release. | `releaseImplementation` | — |
| `pantrix-widget` | Debug-only home-screen App Widget (Glance) — glanceable counts, tap opens the inspector. | `debugImplementation` | Jetpack Glance |
| `pantrix-widget-noop` | No-op twin of the widget for release. | `releaseImplementation` | — |
| `pantrix-ktor` | Ktor `HttpClient` plugin → `Pantrix.trackHttp`. | `implementation` | Ktor client + engine |
| `pantrix-compose` | Compose interaction helpers (`Modifier.trackClick`, …). | `implementation` | Jetpack Compose |
| `pantrix-compose-navigation` | Auto screen tracking for Navigation-Compose. | `implementation` | Compose + Navigation-Compose |
| `pantrix-compose-navigation3` | Auto screen tracking for Navigation 3. | `implementation` | Compose + Navigation 3 |
| OkHttp tracking | **Built into `pantrix-sdk`** (no separate artifact). | — | — |
| `com.pantrix.gradle` | Gradle plugin: uploads the R8 mapping, so that crashes of a minified build are readable, and reports the size of each version ([§18](#18-r8--proguard)). | `plugins { }` | — |

---

## 2. Step 1 — Add the repository

The SDK comes from `https://maven.pantrixapp.com`, which needs no login. Add it in `settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        // The Pantrix SDK
        exclusiveContent {
            forRepository { maven { url = uri("https://maven.pantrixapp.com") } }
            filter { includeGroupByRegex("com\\.pantrix(\\..*)?") }
        }
    }
}
```

`exclusiveContent` works both ways: whatever is called `com.pantrix` comes from this address and from nowhere else, and
Gradle asks it for nothing else.

For the Gradle plugin ([§18](#18-r8--proguard)) Gradle looks in a second list; add the same block there, next to
`gradlePluginPortal()`, `google()` and `mavenCentral()`:

```kotlin
pluginManagement {
    repositories {
        gradlePluginPortal()
        google()
        mavenCentral()
        exclusiveContent {
            forRepository { maven { url = uri("https://maven.pantrixapp.com") } }
            filter { includeGroupByRegex("com\\.pantrix(\\..*)?") }
        }
    }
}
```

---

## 3. Step 2 — Add the SDK

The fused SDK is the only thing required to start collecting:

```kotlin
// build.gradle.kts (app)
dependencies {
    val pantrix = "1.0.1"

    // Required.
    implementation("com.pantrix.analytics:pantrix-sdk:$pantrix")

    // Recommended — debug-only QA overlay; release links the no-op twin.
    debugImplementation("com.pantrix.analytics:pantrix-inspector:$pantrix")
    releaseImplementation("com.pantrix.analytics:pantrix-inspector-noop:$pantrix")
}
```

Add-ons (HTTP / Compose / feedback) are wired in their own sections below, **each with the peer
dependencies you must add**. There's no version catalog assumption here — substitute your own
versions for the peer libraries (Compose, Navigation, Ktor, OkHttp).

---

## 4. Step 3 — Initialize

Initialize once in `Application.onCreate()`. It's cheap — storage and export run on background
threads; nothing heavy runs on the main thread.

```kotlin
class App : Application() {
    override fun onCreate() {
        super.onCreate()

        Pantrix.init(
            context = this,
            config = PantrixConfig(
                token = "px_your_project_token",
                url = "https://ingest.your-backend.example.com",
            ) {
                enableLogging(BuildConfig.DEBUG)
            }
        )

        // Debug-only QA overlay (no-op in release via the noop twin).
        PantrixInspector.init(this, InspectorConfig(showFloatingButton = true))
    }
}
```

Identify the user once known:

```kotlin
Pantrix.setUser("user-123", mapOf("plan" to "pro"))
```

### Apps with more than one process

The SDK works in the app's **main process** only: the one named like the package, or as `android:process` of
`<application>` says. `Application.onCreate` also runs in the process of every service or receiver with an
`android:process` of its own; there `Pantrix.init` and all other calls do nothing, so you need no check around
them. Events and crashes of such a process are not recorded.

### Waiting for consent

`autoStart` defaults to **true**, so collection begins at `init`. To wait for the user's consent, set
`autoStart(false)` and call `Pantrix.start()` when you have it:

```kotlin
Pantrix.init(context = this, config = PantrixConfig(token = "px_…", url = "https://…") { autoStart(false) })
if (consent.isGiven) Pantrix.start()   // on every launch; and once more right when the user agrees
```

- Until `start()` the SDK collects **nothing**: no session, launch, crash, event or HTTP call is recorded,
  no install id or database is created, and no request is sent. What happened before is not recovered later.
- `Pantrix.stop()` stops it all again. What was already recorded stays on the device and is sent after the
  next `start()`.
- The SDK does not remember the choice across launches; your app does. An app with `autoStart(true)` that
  called `stop()` collects again on its next launch.
- `setUser`, the user properties and `setCustomDeviceId` are values you set, not collected ones: they are kept on the
  device even before `start()`, so that the events after it carry them.

### A server in your own network

If your Pantrix server is on the internet, skip this. An app with `targetSdk` 37 or higher needs the user's permission on
Android 17 and later to talk to an address of the local network: `192.168.…`, a name that ends in `.local`, or `10.0.2.2`,
the computer an emulator runs on. The SDK does not ask for it, the app does:

```xml
<uses-permission android:name="android.permission.ACCESS_LOCAL_NETWORK" />
```

It is a runtime permission of the group *Nearby devices*, so it is requested like the one for the camera. Until it is
granted, the events stay on the device; they are sent once it is.

---

## 5. `PantrixConfig` reference

`PantrixConfig` is built with the Kotlin DSL or the Java-friendly `PantrixConfig.Builder` —
`token` and `url` are required, every other option is optional:

```kotlin
// Kotlin DSL
val config = PantrixConfig(token = "px_…", url = "https://…") {
    trackHttpBody(true)
}

// Java-friendly Builder (equivalent)
val config = PantrixConfig.Builder("px_…", "https://…")
    .trackHttpBody(true)
    .build()
```

| Field | Type | Default | Purpose |
| --- | --- | --- | --- |
| `token` | `String` | — | Your project/ingest token. **Required** (Builder arg). |
| `url` | `String` | — | Your self-hosted ingestion endpoint, `https://host` or `https://host/path`; the SDK adds `/api/v1/sdk/…`. **Required** (Builder arg). |
| `enableLogging` | `Boolean` | `false` | Verbose SDK logcat output. |
| `autoStart` | `Boolean` | `true` | Begin collecting at `init`; `false` collects nothing until `start()` — see [Waiting for consent](#waiting-for-consent). |
| `screenBlocklist` | `List<String>` | `[]` | Screen names to never track. |
| `httpUrlBlocklist` | `List<String>` | `[]` | URL substrings to never track. |
| `httpHeadersBlocklist` | `List<String>` | `[]` | Header names to drop (on top of sensible defaults). |
| `trackHttpHeaders` | `Boolean` | `false` | Capture request/response headers. |
| `trackHttpBody` | `Boolean` | `false` | Capture request/response bodies (review privacy first). |
| `storageEncryption` | `StorageEncryption` | `NONE` | Encryption-at-rest mode — see [§17](#17-storage-encryption). |
| `collectDeviceId` | `Boolean` | `true` | Read `ANDROID_ID` as `device.deviceId`; `false` uses `installId` only. |
| `retentionDays` | `Int` | `30` | Delete data older than N days; `0` keeps everything. |
| `maxStoredEvents` | `Int` | `50000` | Cap stored events (sent ones pruned first); `0` is no cap. |
| `keepSentEvents` | `Boolean` | `false` | Whether sent events stay on the device; `true` lets the inspector show them. |
| `enableRemoteConfig` | `Boolean` | `true` | Take over the settings made in the console — see [below](#settings-made-in-the-console). |
| `redactionKeys` | `List<String>` | `[]` | Extra names whose values are [masked](#masking) wherever they are recorded. |
| `eventTypeBlocklist` | `List<String>` | `[]` | Event **types** to drop (e.g. `"interaction"`). |
| `eventNameBlocklist` | `List<String>` | `[]` | Event **names** to drop (e.g. `"cpu_usage"`). |
| `allowInsecureConnection` | `Boolean` | `false` | Allow an `http://` address, for a test server only; without it the SDK stays off. Android asks for `usesCleartextTraffic` in the manifest as well. |
| `enableCrashReporting` | `Boolean` | `true` | Record crashes, native ones included. Turn it off when another crash reporter does that; `trackException` still works, and how the app ended (`app_exit`) is still told. Not a setting of the console. |
| `enableAnrReporting` | `Boolean` | `true` | Record ANRs. Not a setting of the console. |
| `inAppIncludes` | `List<String>` | `[]` | Extra packages whose crash frames are the app's own (`inApp`), on top of the app's id and its `Application` class's package. |

### Settings made in the console

Thirteen of the settings can also be made in the console, for all installations at once: `enableLogging`,
`collectDeviceId`, `redactionKeys`, `trackHttpBody`, `trackHttpHeaders`, `retentionDays`, `maxStoredEvents`,
`keepSentEvents` and the five blocklists.

- **What is saved in the console replaces the app's own value**, in either direction. Only the blocklists add up: the
  console can add to what the app blocks and never unblock it.
- While nothing is saved in the console, the app's settings apply.
- An open app takes a change over within about 15 seconds, one in the background when it comes to the front, one that is
  closed at the next start. It applies to new events.
- `enableRemoteConfig(false)` leaves the console out: the app's settings are final.

### Masking

Secrets are replaced with `***REDACTED***` on the device, before an event is stored. The name stays, the value goes.

- **By name:** `password`, `token`, `secret`, `otp`, `jwt`, `api_key`, `access_key`, `private_key`, `authorization`,
  `credential`, `credit_card`, `card_number`, `cvv`, `ssn` and the like, however they are written (`accessToken`,
  `X-Access-Token`), and the names you add with `redactionKeys`.
- **By shape:** a JWT, and what follows `Bearer` or `Basic`.
- **Where:** HTTP bodies, URLs and headers, the link the app was opened with, attributes, user properties, and the
  messages of crashes and errors. Headers such as `Authorization` and `Cookie` are not recorded at all.

It recognizes names and a few shapes, not meanings: a password in an attribute called `note`, or an e-mail address, is
sent as you give it.

---

## 6. API reference (`Pantrix`)

All methods are static (`@JvmStatic`), can be called before `init`, where they do nothing, and never throw. `StorageEncryption`
and `InteractionType` are in `com.pantrix.api`, like `Pantrix` itself.

```kotlin
// Lifecycle
Pantrix.init(context, config)
Pantrix.start()
Pantrix.stop()
Pantrix.shutdown()   // for good: until the app is started again nothing is recorded, and init does nothing

// Custom events
Pantrix.trackEvent("checkout_started")
Pantrix.trackEvent("checkout_started", mapOf("cart_size" to 3, "currency" to "USD"))
// Attributes: up to 25 (first 25 by key), keys ≤ 40 chars, string values cut at 100 chars,
// numbers and booleans as they are; anything else is dropped. The same for trackInteraction and trackException.
// Without null: from Java, too, a call with null does nothing and says so in Logcat.

// UI interactions — a first-class `interaction` category (filter via eventTypeBlocklist(listOf("interaction")))
Pantrix.trackInteraction(InteractionType.CLICK, mapOf("target" to "buy_button"))
// InteractionType: CLICK, LONG_CLICK, SCROLL, HOVER, FOCUS, DRAG

// Screens — automatic for Activities/Fragments; manual for custom flows
Pantrix.trackScreen("Checkout")
Pantrix.trackComposeScreen("Checkout")   // the same for a screen made with Compose

// Users
Pantrix.setUser("user-123", mapOf("plan" to "pro"))
Pantrix.setUserProperty("plan", "enterprise")
Pantrix.setUserProperties(mapOf("plan" to "enterprise", "region" to "eu"))
Pantrix.removeUserProperty("plan")
Pantrix.clearUser()   // at sign-out: forgets the user and all properties

// Handled exceptions (unhandled crashes/ANRs are captured automatically). The map goes out under
// the event's `attributes` key — string keys; string, number or boolean values.
runCatching { riskyOperation() }
    .onFailure { Pantrix.trackException(it, mapOf("module" to "checkout")) }

// An id of your own for the device
Pantrix.setCustomDeviceId("device-42")
Pantrix.getCustomDeviceId()
```

**Manual HTTP** (for clients other than OkHttp/Ktor):

```kotlin
Pantrix.trackHttp(
    url = "https://api.example.com/v1/users",
    method = "GET",
    startTime = SystemClock.elapsedRealtime(),   // use elapsedRealtime to avoid clock skew
    endTime = SystemClock.elapsedRealtime(),
    statusCode = 200,
    error = null,
    // requestHeaders / responseHeaders / requestBody / responseBody only when needed
    client = "my-http-client",
)
```

---

## 7. Automatic data collection

Once initialized, the SDK collects with **no extra code**: sessions (foreground/background),
Activity & Fragment screen views, cold/warm/hot launch timings, CPU & memory usage, crashes, ANRs, how
the app ended, and device/build/network context attached to every event. The fields are listed in
[§19](#19-privacy--collected-data).

- Events are stored on the device first and sent every 10 seconds, compressed. Without a connection, or while your
  server does not take them, they wait.
- A **crash** is stored on the spot and sent before the app is gone, then what led up to it. The app closes up to two
  seconds later for that; what is not out by then arrives with the next start.
- A crash in **native code** (C, C++) is recorded on Android 12 and later and arrives with the next start. If the app
  crashed that way within its first five seconds, the next `Pantrix.init` waits until the report is out, two seconds at the
  most: an app that crashes at every start would never get one out otherwise. No other start waits.
- An **ANR** is sent only if Android itself says that the app does not respond, which can take half a minute, or until
  the next start.

---

## 8. HTTP tracking — OkHttp

OkHttp tracking is **built into `pantrix-sdk`** — no extra artifact. To write the lines below your app
declares **OkHttp itself**, which it almost certainly does already:

```kotlin
dependencies {
    implementation("com.squareup.okhttp3:okhttp:<your-version>")
}
```

Add the interceptor to your client:

```kotlin
val client = OkHttpClient.Builder()
    .addInterceptor(PantrixOkHttpApplicationInterceptor())
    .eventListenerFactory(PantrixEventListenerFactory())   // optional
    .build()
```

- The interceptor is enough. The event listener adds what only OkHttp knows: DNS, proxy, and the sizes on the network
  where the server does not say them. If you have an event listener factory of your own, hand it over:
  `PantrixEventListenerFactory(yourFactory)`.
- The client can be built at any time, also before `Pantrix.init`; its calls are recorded while the SDK is collecting.
- Add the interceptor last, so that it sees the headers your other interceptors add. When one of those asks again, for
  example to renew a token, each attempt is an event of its own; with the event listener they are one.

Each call emits one HTTP event (method, url, status, duration, sizes). Headers/bodies are captured
only when `trackHttpHeaders` / `trackHttpBody` are on; sensitive headers and secret body/URL values
are redacted.

---

## 9. HTTP tracking — Ktor

Add the `pantrix-ktor` add-on **plus your own Ktor client core and an engine** (the add-on declares
Ktor `compileOnly`):

```kotlin
dependencies {
    implementation("com.pantrix.analytics:pantrix-ktor:1.0.1")

    // Peer dependencies you must provide:
    implementation("io.ktor:ktor-client-core:<your-ktor-version>")
    implementation("io.ktor:ktor-client-okhttp:<your-ktor-version>")  // or any other Ktor engine
}
```

Install the plugin on your `HttpClient`:

```kotlin
val client = HttpClient(OkHttp) {
    install(PantrixKtor)   // forwards each call to Pantrix.trackHttp
}
```

Body capture follows `PantrixConfig.trackHttpBody` automatically. The plugin never reads a response ahead of
the app: it copies the first 32 KB as the app reads them, and leaves alone what the SDK does not record.
Tested with Ktor 3.1 to 3.6. With Ktor before 3.3 and its OkHttp engine, bring the rest of OkHttp to the version of the SDK
as well, or the release build stops with `Missing class okhttp3.internal.Util`:
`implementation(platform("com.squareup.okhttp3:okhttp-bom:5.4.0"))`.

---

## 10. HTTP tracking — other clients

For any other client, call `Pantrix.trackHttp(...)` from your interceptor/listener — signature in
[§6](#6-api-reference-pantrix). No add-on or peer dependency needed.

---

## 11. Compose interaction tracking

Add `pantrix-compose` **plus Jetpack Compose** (the module declares Compose `compileOnly`):

```kotlin
dependencies {
    implementation("com.pantrix.analytics:pantrix-compose:1.0.1")

    // Peer dependencies you must provide (use a Compose BOM to align versions):
    implementation(platform("androidx.compose:compose-bom:<your-bom>"))
    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.foundation:foundation")
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-core:<your-version>")
}
```

Each helper emits an `interaction` event:

```kotlin
// A clickable modifier that also tracks the click (label + optional attributes + onClick):
Box(modifier = Modifier.trackClick("buy_button") { onBuy() }) {
    Text("Buy")
}

// Or wrap an existing click handler:
Button(onClick = trackedClick("buy_button") { onBuy() }) { Text("Buy") }

// Track a scroll/list state, or an interaction source, by name:
TrackScroll("feed", scrollState)             // ScrollState or LazyListState
TrackInteractions("buy_button", interactionSource)
```

---

## 12. Navigation-Compose screen tracking

Add `pantrix-compose-navigation` **plus Compose and Navigation-Compose** (declared `compileOnly`):

```kotlin
dependencies {
    implementation("com.pantrix.analytics:pantrix-compose-navigation:1.0.1")

    // Peer dependencies you must provide:
    implementation(platform("androidx.compose:compose-bom:<your-bom>"))
    implementation("androidx.compose.ui:ui")
    implementation("androidx.navigation:navigation-compose:<your-version>")
    implementation("androidx.lifecycle:lifecycle-runtime-compose:<your-version>")
}
```

Attach the tracker to your `NavController` so every destination is reported as a screen view —
both helpers are `@Composable`, call them inside your composition:

```kotlin
// Option A — observe an existing controller:
val navController = rememberNavController()
TrackScreens(navController)

// Option B — the same, in one line where the controller is made:
val navController = rememberNavController().withPantrixNavigationListener()
```

> Without `androidx.navigation:navigation-compose` on your classpath this module **will not
> compile** — it's the peer the add-on builds on.

---

## 13. Navigation 3 screen tracking

Add `pantrix-compose-navigation3` **plus Compose and Navigation 3** (declared `compileOnly`):

```kotlin
dependencies {
    implementation("com.pantrix.analytics:pantrix-compose-navigation3:1.0.1")

    // Peer dependencies you must provide:
    implementation(platform("androidx.compose:compose-bom:<your-bom>"))
    implementation("androidx.compose.ui:ui")
    implementation("androidx.navigation3:navigation3-runtime:<your-version>")
    implementation("androidx.navigation3:navigation3-ui:<your-version>")
}
```

Hook the tracker into your Nav3 back stack:

```kotlin
TrackScreens(backStack)   // reports each top destination as a screen view
```

---

## 14. Debug add-on — Inspector

An on-device QA overlay. Wire `debugImplementation(pantrix-inspector)` +
`releaseImplementation(pantrix-inspector-noop)` (no extra peer dependencies — it brings its own
Compose UI), then:

```kotlin
PantrixInspector.init(this, InspectorConfig(showFloatingButton = true))
// open programmatically:  PantrixInspector.show()
// and in PantrixConfig, so that it also shows what was already sent:  keepSentEvents(BuildConfig.DEBUG)
```

`InspectorConfig` (all optional):

| Field | Default | Purpose |
| --- | --- | --- |
| `enableShakeGesture` | `true` | Shake the device to open the inspector. |
| `shakeThreshold` | `2.5f` | Shake sensitivity (lower = more sensitive). |
| `showFloatingButton` | `false` | Draggable floating bubble + quick panel. |
| `showNotification` | `true` | Ongoing notification that opens the inspector (Android 13+ asks `POST_NOTIFICATIONS`). |
| `maxEventsInMemory` | `10000` | How many events it reads at the most, the newest first. |
| `debugOnly` | `true` | Stay inert in non-debuggable builds even if wired in by mistake. |

It reads what the SDK has on the phone, and changes nothing. Four tabs:

| Tab | What is in it |
| --- | --- |
| **Stream** | Everything that happened, session by session, the newest first. Search, a filter for each kind of event, export as CSV or JSON. CPU and memory measurements are one line until you open it. |
| **Network** | Every request with its status and time; the failed and the slow ones (one second and more) are one tap away. Headers and bodies if you record them, share as cURL, text, JSON or HAR. |
| **Crashes** | What closed or froze the app, and below it the errors the app caught. The same crash is listed once, with how often it came. For each: the stack with your own lines, what happened before it, the threads. |
| **Tools** | CPU, memory and launch times, what is known about the app and the device, `SharedPreferences` (secrets hidden), Logcat, and the SDK's database, read only. |

On a tablet the list and what you chose in it stand side by side. The floating button shows the number of crashes; a tap on it
says how the last session ended and what happened a moment ago, without leaving the app.

---

## 15. Debug/QA add-on — Feedback

A standalone bug-report flow: the tester writes what happened, draws on the screenshot (pen, highlighter, five colours) and hands
it to an app of their choice, usually the one for e-mails. App, version, device and Android version are added, and the form says
so. Wire
`debugImplementation(pantrix-feedback)` + `releaseImplementation(pantrix-feedback-noop)` (brings its
own Compose UI — no extra peers):

```kotlin
// Application.onCreate
PantrixFeedback.init(this, FeedbackConfig(recipientEmail = "qa@example.com"))

// From a screen — captures the current screen, then opens the form:
PantrixFeedback.show(activity)
```

The form is in English, and in Turkish on a phone that is set to Turkish; the report itself is always in English.

`FeedbackConfig`: `debugOnly` (default `true`), `recipientEmail` (without one the tester chooses who gets it), `subjectPrefix`
(default `"[App Feedback]"`), `enableShakeGesture` (default `false` — shake opens the feedback form
with a screenshot), `shakeThreshold` (default `2.5f`).

> If you enable shake on **both** the inspector and feedback, one shake triggers both — turn one off
> (e.g. `InspectorConfig(enableShakeGesture = false)`).

---

## 16. Debug add-on — Widget

A debug-only **home-screen App Widget** (Jetpack Glance). It says whether the app crashed, how many events, requests and sessions
there are, how much waits to be sent, and what was done last, and it **opens the Inspector when tapped**. It follows the light or
dark theme of the phone and can be resized down to two by two. It reads the SDK's on-device DB directly (read-only).

Wire `debugImplementation(pantrix-widget)` + `releaseImplementation(pantrix-widget-noop)` **plus
Jetpack Glance** (the module declares Glance `compileOnly`):

```kotlin
dependencies {
    debugImplementation("com.pantrix.analytics:pantrix-widget:1.0.1")
    releaseImplementation("com.pantrix.analytics:pantrix-widget-noop:1.0.1")

    // Peer dependency you must provide (debug only — release links the no-op twin):
    debugImplementation("androidx.glance:glance-appwidget:<your-version>")
}
```

There's **no init call** — the widget is declared in the merged manifest, so once the debug build is
installed it appears in the launcher's widget picker. Add it to the home screen: the tiles populate
from a running session, the **Refresh** button reads them again, and tapping the body opens the inspector.
Force a refresh from code with `PantrixWidget.refresh(context)`.

> Tapping opens the inspector, so keep `pantrix-inspector` wired ([§14](#14-debug-add-on--inspector)).
> If the inspector isn't initialized the widget still shows counts — the tap just won't open
> anything. An encrypted store (`storageEncryption` other than `NONE`) cannot be read by the widget, and it says so; the
> inspector can read it.

---

## 17. Storage encryption

Data is stored app-private (already OS-sandboxed); encryption is **defense-in-depth**.

| Mode | Encrypts | You must also provide |
| --- | --- | --- |
| `NONE` (default) | nothing | — |
| `DATABASE` | the SQLite DB (events, stack traces, captured bodies) via SQLCipher | `net.zetetic:sqlcipher-android` |
| `FULL` | `DATABASE` + sensitive preference values via an Android Keystore AES-GCM key | `net.zetetic:sqlcipher-android` |

```kotlin
PantrixConfig(token = "px_…", url = "https://…") {
    storageEncryption(StorageEncryption.DATABASE)
}
// + implementation("net.zetetic:sqlcipher-android:<your-version>")
```

SQLCipher is `compileOnly` in the SDK. If the mode asks for it and the library is missing, the SDK stays off
and says why in Logcat; the app is not affected.

An update of your app can change the mode. Between `DATABASE` and `FULL` nothing is lost. Between `NONE` and one of them the
SDK starts a new database, since the old file cannot be read in the other form: events that were not sent yet are lost, also a
crash among them. The `installId`, the user and the user's properties stay.

If the phone loses the Keystore key, or the file is damaged, the SDK starts a new database and goes on
recording. The unsent events in the old one are lost.

### Android backup

What the SDK stores belongs to one installation. An app that is installed again, or restored to another
phone, starts with a new `installId` and without a user, whatever `allowBackup` says:

- The event database is in `noBackupFilesDir`, which Android never backs up.
- Two preferences files, `pntrx_prefs.xml` and `pntrx_secure.xml`, do go into the backup of an app that has
  it on. The SDK drops them when they come back. They hold the `installId`, the user id, the user properties and
  the last known state of the phone, such as its network and language (all but the `installId` encrypted with
  `FULL`). Only the app can keep them out of the backup itself:

```xml
<!-- res/xml/data_extraction_rules.xml, android:dataExtractionRules in the manifest (Android 12 and later) -->
<data-extraction-rules>
    <cloud-backup>
        <exclude domain="sharedpref" path="pntrx_prefs.xml" />
        <exclude domain="sharedpref" path="pntrx_secure.xml" />
    </cloud-backup>
    <device-transfer>
        <exclude domain="sharedpref" path="pntrx_prefs.xml" />
        <exclude domain="sharedpref" path="pntrx_secure.xml" />
    </device-transfer>
</data-extraction-rules>
```

```xml
<!-- res/xml/backup_rules.xml, android:fullBackupContent in the manifest (Android 11 and earlier) -->
<full-backup-content>
    <exclude domain="sharedpref" path="pntrx_prefs.xml" />
    <exclude domain="sharedpref" path="pntrx_secure.xml" />
</full-backup-content>
```

If your app keeps its sign-in across a restore, call `Pantrix.setUser` at the start, not only at sign-in.

---

## 18. R8 / ProGuard

- The SDK **ships its own consumer keep rules** inside each AAR (`proguard.txt`) — JNI bridge,
  serialization models, capability detection survive minification with **no setup on your side**.
- **Readable screen names under R8.** A screen is named after its class. Activities keep their names through the
  manifest, and the SDK's rules keep those of your Fragments and Navigation 3 keys (names only; unused classes are
  still removed). `Pantrix.trackScreen("Checkout")` does not depend on any class.
- **The SDK itself is minified.** In a stack trace its classes are `com.pantrix.sdk.internal.…`. Send us such a stack as it
  is, with the version of the SDK: we can read it.
- **Inspector in a minified build** (e.g. a `qaTest` variant that wires the real inspector with
  `isMinifyEnabled = true`) works out of the box.

### Readable crashes from a minified build

R8 renames your classes, so a crash of a release build arrives as `a.b.c(:1)`. The Gradle plugin uploads R8's mapping
while you build, and the console shows class, method and line again. Without it the crashes are still recorded, but not
readable.

```kotlin
// app/build.gradle.kts
plugins {
    id("com.android.application")
    id("com.pantrix.gradle") version "1.0.1"
}

pantrix {
    apiKey.set(providers.environmentVariable("PANTRIX_CI_KEY"))   // a CI key from the console, not the app's token
    apiUrl.set("https://ingest.your-backend.example.com")         // the url you give PantrixConfig
}
```

| Option | Default | Purpose |
| --- | --- | --- |
| `apiUrl` | — | Your backend, the same address the app sends to. Needed to upload. |
| `apiKey` | — | A **CI** key (`px_…`). Keep it out of the project: an environment variable, or `~/.gradle/gradle.properties`. |
| `autoUpload` | `true` with an `apiKey` | `false` uploads nothing, for example on a developer's machine. |
| `uploadNativeSymbols` | `true` | Upload the app's native libraries too, so that crashes in native code are readable. |
| `uploadAppSize` | `true` | Report how large the version is, see below. |
| `failOnUploadError` | `true` | Whether a failed upload fails the build. A size that could not be sent never does. |
| `variantFilter { }` | — | `enabled`, `apiUrl`, `apiKey` and `autoUpload` for one variant, by its `name`. |

- It works on minified variants, by itself with `assembleRelease` or `bundleRelease`; look for `Pantrix: mapping committed`
  in the build log.
- **Upload to the backend the variant sends its crashes to**, or the mapping is not found:
  `variantFilter { apiUrl = if (name == "release") "https://prod.example.com" else "https://test.example.com" }`.
- It uploads the mapping and native libraries of your app, no source code and nothing of your users.

### How large your app is

With the same plugin and key, the console shows for each version what a user downloads, how large the file is that you built,
and what the app takes on the phone, with the change since the version before.

- The plugin measures the APK after `assemble` and the AAB after `bundle`, in every variant that is not debuggable, and sends
  the numbers only; look for `Pantrix: size of` in the build log. For an AAB it is the download of a 64-bit Arm phone, because a
  store gives each phone only its own parts.
- The size on the phone comes from the SDK, once per session: the installed APK and its splits, without your app's data.

---

## 19. Privacy & collected data

Pantrix is **self-hosted** — data goes only to your `PantrixConfig.url`. You must disclose the
collection in your own privacy policy. In particular the SDK reads **`Settings.Secure.ANDROID_ID`**
(sent as `device.deviceId`) unless you set `collectDeviceId(false)`.

| Group | Fields (examples) |
| --- | --- |
| **Identifiers** | `deviceId` (ANDROID_ID), `installId` (UUID, resets on reinstall), `cdId` (custom, optional) |
| **User-supplied** | `userId`, `userProperties`: what you pass to `setUser`; a property with a secret's name is masked |
| **Device** | brand, model, manufacturer, OS version & SDK, locale, time zone, screen size/density, carrier, `isPhysical`, `isRooted`, `isFoldable`, NFC |
| **App / build** | applicationId, app name, versionName/Code, `isDebuggable`, buildId, the size of the installed app |
| **Network** | connection type, up/down kbps, signal strength, carrier (no IP address) |
| **Activity** | screen views & names, activity/fragment lifecycle, launch timings, foreground/background, the link the app was opened with (secrets masked) |
| **Performance** | CPU & memory usage, trim-memory level |
| **Stability** | crashes & ANRs — exception messages, stack traces, thread dumps |
| **HTTP** (opt-in) | method, url, status, timings, sizes; headers/bodies only when enabled (redacted) |
| **Custom** | event name + attributes you pass to `trackEvent` |

**Permissions.** The SDK adds one to your manifest: `ACCESS_NETWORK_STATE`, which is granted without asking the user and
gives the **Network** row above. Without it (`tools:node="remove"`) every event says `not_connected`. `INTERNET` is yours
to declare: your app needs it to reach your backend.

**Controls:** `screenBlocklist`, `httpUrlBlocklist`, `httpHeadersBlocklist` (+ defaults), [masking](#masking)
of secrets (built-in names + your `redactionKeys`), `trackHttpBody` off by default,
`storageEncryption`, and device-id opt-out (`collectDeviceId(false)`).

---

## 20. Recommended build-variant setup

```kotlin
Pantrix.init(
    context = this,
    config = PantrixConfig(
        token = "px_your_project_token",
        url = "https://ingest.your-backend.example.com",
    ) {
        enableLogging(BuildConfig.DEBUG)
        // Keep everything in debug (for the inspector); prune in release.
        retentionDays(if (BuildConfig.DEBUG) 0 else 30)
        maxStoredEvents(if (BuildConfig.DEBUG) 0 else 50_000)
        keepSentEvents(BuildConfig.DEBUG)
    }
)
```

| Variant | SDK | Inspector / Feedback / Widget |
| --- | --- | --- |
| `debug` | real, keep-everything | real (`debugImplementation`) |
| `release` | real, pruned | **noop** (`releaseImplementation`) |
| `qaTest` (optional) | real, pruned, minified | real (`qaTestImplementation`) |

---

## 21. Troubleshooting

| Symptom | Cause / fix |
| --- | --- |
| Nothing comes from a service or receiver | It runs in a process of its own (`android:process`), where the SDK does not work; see [Apps with more than one process](#apps-with-more-than-one-process). |
| Nothing is collected | `Pantrix.init` not called, or `autoStart(false)` without `start()`. Look in Logcat for `Pantrix is disabled:` (tag `Pantrix`): it names a wrong `url` or `token`, also with logging off. Set `enableLogging(true)` to see the other SDK logs. |
| Events are collected but do not arrive | With `enableLogging(true)`, Logcat says why (tag `Pantrix`): `Failed to export batch …: the server answered 401: it does not accept the SDK key`, for example. The events wait on the device and are sent once the server takes them. |
| The build says that a module was compiled with an incompatible version of Kotlin | The app's Kotlin is older than 2.2. |
| `2 files found with path 'META-INF/versions/9/OSGI-INF/MANIFEST.MF'` | An add-on of OkHttp 5 that your app uses (`logging-interceptor`, `okhttp-sse`) and `jspecify` both have this file, and an older Android Gradle plugin (8.9.1, for example) does not choose. In `android { }`: `packaging { resources.excludes += "META-INF/versions/9/OSGI-INF/MANIFEST.MF" }`. |
| `Missing class okhttp3.internal.Util` in a release build | A part of OkHttp in your app is still version 4, often through Ktor before 3.3: add `implementation(platform("com.squareup.okhttp3:okhttp-bom:5.4.0"))`. |
| A Compose/Navigation/Ktor/Widget feature won't compile | Missing peer dependency — add the libraries listed in that add-on's section (they're `compileOnly` in the SDK; e.g. the widget needs `androidx.glance:glance-appwidget`). |
| OkHttp calls are not recorded | `PantrixOkHttpApplicationInterceptor()` is not in the client that makes them; see [§8](#8-http-tracking--okhttp). |
| A setting of the app has no effect | The console has a value for it, which replaces the app's; see [Settings made in the console](#settings-made-in-the-console). |
| Logcat says that `storageEncryption` requires SQLCipher | The library is missing — add `net.zetetic:sqlcipher-android`. |
| HTTP bodies are not recorded | `trackHttpBody` is off by default. When on, up to 32 KB are recorded of JSON, XML, text, HTML and forms, and of a response only what the app reads. |
| Crashes of a release build show `a.b.c` | The mapping was not uploaded, or to another backend; see [§18](#readable-crashes-from-a-minified-build). |
| An `http://` address does not work | It needs `allowInsecureConnection(true)` and `android:usesCleartextTraffic="true"`; for a test server only. |
| Nothing arrives from Android 17, and your server is in your own network | See [A server in your own network](#a-server-in-your-own-network). |
| Release build pulls in the debug inspector UI | You used `implementation` instead of `debugImplementation`; pair it with `releaseImplementation(pantrix-inspector-noop)`. |

---

## 22. License

The Pantrix SDK is proprietary, all rights reserved. You may use it in your own applications, in the
compiled form it is published in; you may not redistribute it on its own, modify it or reverse engineer
it. The full text is in `LICENSE`, and the attributions of the open-source parts in
`THIRD-PARTY-NOTICES.txt`; both are in this repository and inside the `pantrix-sdk` package.
