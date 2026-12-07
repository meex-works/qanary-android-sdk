<p align="center">
  <a href="https://qanaries.com/developers/sdk"><img src=".github/assets/banner.png" alt="Qanary SDK for Android: measures how testers use your app in a paid test, and records nothing for anyone else" width="100%"></a>
</p>

<p align="center">
  <a href="https://qanaries.com/docs/developer/android-install/"><img src="https://img.shields.io/maven-metadata/v?metadataUrl=https%3A%2F%2Fqanaries.com%2Fmaven%2Fcom%2Fqanaries%2Fsdk%2Fmaven-metadata.xml&label=com.qanaries%3Asdk&color=FFD23F&labelColor=16150F" alt="Latest com.qanaries:sdk on qanaries.com/maven"></a>
  <a href="#requirements"><img src="https://img.shields.io/badge/Android-5.0%2B-FFD23F?labelColor=16150F" alt="Android 5.0 (API 21) or later"></a>
  <a href="#license"><img src="https://img.shields.io/badge/license-free_with_Qanary,_not_open_source-FFD23F?labelColor=16150F" alt="License: free to use with Qanary, not open source"></a>
  <a href="https://qanaries.com/docs/developer/android-install/"><img src="https://img.shields.io/badge/docs-qanaries.com%2Fdocs-FFD23F?labelColor=16150F" alt="Docs"></a>
</p>

<p align="center">
  <a href="https://qanaries.com"><b>qanaries.com</b></a> ·
  <a href="https://qanaries.com/docs/developer/"><b>Docs</b></a> ·
  <a href="https://qanaries.com/developers/sdk"><b>SDK guide</b></a> ·
  <a href="https://qanaries.com/console"><b>Console</b></a> ·
  <a href="https://github.com/meex-works/qanary-ios-sdk"><b>iOS SDK</b></a>
</p>

# Qanary SDK for Android

[Qanary](https://qanaries.com) is a marketplace for paid app testing: you order a test, real people use your app and
write a report. This library goes inside the app being tested. It measures how testers use your app during a Qanary
test: where they go, how long they stay, where they get stuck. That's what testers are paid for, and what your
struggle report is built from. For everyone else it does nothing. It records only after your app was opened from the
Qanary app for a test.

Kotlin or Java, Android 5.0 (API 21) and later, no dependencies beyond the Kotlin standard library. Releases are
served from our own Maven repository, `https://qanaries.com/maven`. This repository is its source, public so you can
read exactly what it records.

The Kotlin sources are in [`sdk/src/main/java/com/qanaries/sdk/`](sdk/src/main/java/com/qanaries/sdk/).

| File | What's in it |
|---|---|
| [`Qanary.kt`](sdk/src/main/java/com/qanaries/sdk/Qanary.kt) | The public API, `Qanary`: activities as screens, the token hand-off, the `EditText` watcher |
| [`Capture.kt`](sdk/src/main/java/com/qanaries/sdk/Capture.kt) | Rage taps, crash signatures, the freeze watchdog, device info |
| [`Sessions.kt`](sdk/src/main/java/com/qanaries/sdk/Sessions.kt) | Which session is recording: start, resume, replace, end |
| [`EventQueue.kt`](sdk/src/main/java/com/qanaries/sdk/EventQueue.kt) | Batches, retries and the one network call |
| [`Storage.kt`](sdk/src/main/java/com/qanaries/sdk/Storage.kt) | The SDK's files and sequence numbers, and the move from 0.2.0 |
| [`WindowCallbackWrapper.kt`](sdk/src/main/java/com/qanaries/sdk/WindowCallbackWrapper.kt) | Passes every window callback through, so taps are watched, never changed |
| [`sdk/src/main/AndroidManifest.xml`](sdk/src/main/AndroidManifest.xml) | The one permission it adds: `INTERNET` |
| [`sdk/consumer-rules.pro`](sdk/consumer-rules.pro) | The R8 keep rule your release build picks up |
| [`sdk/src/test/`](sdk/src/test/) | Unit tests, on the plain JVM |
| [`sdk/build.gradle.kts`](sdk/build.gradle.kts) | Builds the same AAR as the one on `qanaries.com/maven` |

## Quickstart

Three steps and a check. You need a [Qanary console](https://qanaries.com/console) account with your app on it.

### 1. Add the repository and the dependency

The SDK is on our own Maven repository, not on Maven Central. In `settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven("https://qanaries.com/maven") {
            content { includeGroup("com.qanaries") }
        }
    }
}
```

The `content` filter means Gradle asks our repository for `com.qanaries` artifacts only. Then in your app module's
`build.gradle.kts`:

```kotlin
dependencies {
    implementation("com.qanaries:sdk:0.2.2")
}
```

Groovy: `maven { url = "https://qanaries.com/maven" }` and `implementation "com.qanaries:sdk:0.2.2"`.

Use `implementation`, not `debugImplementation`: testers install your release build from Google Play, so the SDK has
to be in it.

### 2. Start it

Call `Qanary.init` in your `Application` class's `onCreate`:

```kotlin
import android.app.Application
import com.qanaries.sdk.Qanary

class MyApp : Application() {
    override fun onCreate() {
        super.onCreate()
        Qanary.init(this)
    }
}
```

Java:

```java
import android.app.Application;
import com.qanaries.sdk.Qanary;

public class MyApp extends Application {
    @Override public void onCreate() {
        super.onCreate();
        Qanary.init(this);
    }
}
```

If you don't have an `Application` class yet, add one and name it in `AndroidManifest.xml` with
`android:name=".MyApp"` on the `<application>` element. Call `init` once, on the main thread, in every build type.

There's nothing to add to your manifest for the hand-off. The Qanary app starts your launcher activity with the
session token as the string extra `com.qanaries.sdk.SESSION` (`Qanary.EXTRA_SESSION`). The SDK reads it when an
activity is created on a fresh launch, or resumed because Qanary brought your running app forward, and removes it from
the intent. An activity Android restores from saved state, or one opened from Recents, is ignored, so an ended
session can't start again from an old intent.

### 3. Name your Compose screens

Activities are screens automatically. A Compose or single-activity app names its screens, or the struggle report sees
one screen. With Navigation Compose:

```kotlin
@Composable
fun QanaryScreens(navController: NavHostController) {
    val lifecycle = LocalLifecycleOwner.current.lifecycle
    LaunchedEffect(navController, lifecycle) {
        lifecycle.repeatOnLifecycle(Lifecycle.State.RESUMED) {
            navController.currentBackStackEntryFlow.collect { entry ->
                Qanary.screen(entry.destination.route ?: "unknown")
            }
        }
    }
}
```

Call `QanaryScreens(navController)` next to your `NavHost`. It reports the route again each time the activity
resumes, because the SDK names the screen after the activity at that moment.

### 4. Verify your build

A test opens only once the SDK has reported from your build, because testers are paid for the use it measures.

1. Install your build on a phone or emulator that `adb devices` lists.
2. In the [console](https://qanaries.com/console), choose **Verify the SDK** on your app's card, then
   **Copy command**. The command looks like this, with your package name and a one-day code:

   ```sh
   adb shell 'am start -n $(cmd package resolve-activity --brief -c android.intent.category.LAUNCHER com.example.app | tail -n 1) --es com.qanaries.sdk.SESSION qc_…'
   ```

3. Run it, and use your app for a few seconds.

The console then says *"✓ Your build reported 3 events (SDK 0.2.2): MainActivity. You're ready to order a test."*,
with your own count and screens, and the card reads **SDK verified ✓**. The check uses no paid slot. If your app was
already running, force-stop it first (`adb shell am force-stop com.example.app`) so the code reaches a fresh launch.
Without a computer, the Qanary app on the phone can open your build for the check from **My apps**.

The check counts only for a build of your app: the SDK (0.2.1 and later) sends your application ID with every
batch, and we compare it with the package name on your card. A debug build with an `applicationIdSuffix` is another
package, so it doesn't verify. A build of another app, or an SDK older than 0.2.1, reports but doesn't verify, and the
console says why. The full walkthrough is in [Verify your build](https://qanaries.com/docs/developer/verify/#verify-android).

## Usage in depth

### Screens

Each time an activity resumes, the SDK records a `screen_view` named after its class, like `CheckoutActivity`. The same
name twice in a row counts once. Compose, fragments and other single-activity apps call `Qanary.screen(name)` when the
visible screen changes (step 3 above, or in each fragment's `onResume`). Call it on the main thread. Use route
patterns like `profile/{userId}`, never filled-in values: a route with a real ID or email in it would send that value.

### Text fields

`EditText` fields, Material's `TextInputEditText` included, are counted automatically: focus, how many times each was
edited and cleared, and whether it was left empty after typing. Never the text: the SDK compares lengths only. A field
is named by its view ID's resource name, so `@+id/email` is `email`; a field with no ID is `unnamed_field`. Give your
fields IDs.

Compose text fields aren't `EditText`s, so report each one when it loses focus. Counts only, never the text:

```kotlin
@Composable
fun TrackedTextField(name: String, value: String, onValueChange: (String) -> Unit, modifier: Modifier = Modifier) {
    var edits by remember { mutableIntStateOf(0) }
    var clears by remember { mutableIntStateOf(0) }
    OutlinedTextField(
        value = value,
        onValueChange = { new ->
            edits++
            if (value.isNotEmpty() && new.isEmpty()) clears++
            onValueChange(new)
        },
        modifier = modifier.onFocusChanged { f ->
            if (!f.isFocused && edits > 0) {
                Qanary.field(name, edits, clears)
                if (value.isEmpty()) Qanary.fieldAbandoned(name)
                edits = 0; clears = 0
            }
        },
    )
}
```

`Qanary.field` sends nothing when `edits` is 0. Compose fields get no `field_focus` event.

### Crashes and freezes

Both are recorded automatically while a session records.

- **Crashes:** an uncaught exception on any thread sends its class and the top stack frame (class, method, line),
  like `java.lang.IllegalStateException@com.example.CheckoutActivity.pay:88`. Never the message. It's written to disk
  at once and sent on the next launch, and the crash goes on to your previous handler, such as your crash reporter.
- **Freezes:** the main thread not answering for 5 seconds while your app is in front. It sends the main thread's top
  frame and how long it was blocked, once per freeze.

### Failed requests

Report the status only, never the URL or the body: 500 and up, or `0` when there was no response. With OkHttp, one
interceptor covers every call:

```kotlin
val client = OkHttpClient.Builder()
    .addInterceptor { chain ->
        try {
            chain.proceed(chain.request()).also { if (it.code >= 500) Qanary.requestFailed(it.code) }
        } catch (e: IOException) {
            Qanary.requestFailed(0)   // no response at all
            throw e
        }
    }
    .build()
```

`requestFailed` is safe to call from OkHttp's threads.

### Tasks

Optional. Mark a test task from inside your app, so the report can show it:

```kotlin
Qanary.task("task_1", "done")
```

Task ids are the ones in your report form: `task_1`, `task_2` and so on, in order, once the form is saved in the
console. Our standard form, unedited, uses `signup` and `core`. The state is a short word like `started` or `done`.

### Watch it work

Set `Qanary.debug = true` before `init` (`Qanary.setDebug(true)` in Java), then:

```sh
adb logcat -s Qanary
```

A verify run logs lines like these:

```text
token received from Qanary (check session)
session started from Qanary
sent 3 events
```

Session tokens are never logged. Every message is listed in
[Troubleshooting](https://qanaries.com/docs/developer/troubleshooting/#log-android).

### The whole API

One Kotlin `object`, `com.qanaries.sdk.Qanary`. Every method is `@JvmStatic`, so Java calls it the same way.

| Member | What it does |
|---|---|
| `Qanary.init(application, endpoint = "https://api.qanaries.com")` | Call once, in `Application.onCreate`, on the main thread. Resumes a saved session, otherwise stays dormant. A second call is ignored. |
| `Qanary.screen(name: String)` | Names the screen now in front. Main thread. Cut to 120 characters. |
| `Qanary.field(name: String, edits: Int, clears: Int = 0)` | A field's counts, when it loses focus. Name cut to 60 characters. |
| `Qanary.fieldAbandoned(name: String)` | A field typed in, then left empty. |
| `Qanary.requestFailed(status: Int)` | A failed request's status. Sends whatever you pass. Any thread. |
| `Qanary.task(taskId: String, state: String)` | A task marker. Any thread. |
| `Qanary.isRecording: Boolean` | `true` while a session records. Java: `Qanary.INSTANCE.isRecording()`. |
| `Qanary.debug: Boolean` | Logcat at debug level, tag `Qanary`. Off by default. Java: `Qanary.setDebug(true)`. |
| `Qanary.EXTRA_SESSION` | `"com.qanaries.sdk.SESSION"`, the intent extra that carries the session token. |
| `Qanary.VERSION` | `"0.2.2"`, sent with every batch. |

When nothing is recording, the event calls do nothing. `init` never throws: an endpoint that isn't `https` (plain
`http` is allowed only to `10.0.2.2`, `localhost` or `127.0.0.1`, for testing against a local API) logs an error and
leaves the SDK off. Leave the endpoint out.

### What it sends

Batches of up to 500 events go to `https://api.qanaries.com/v1/sdk/events` as JSON, every 10 seconds and when your app
goes to the background. A batch looks like this:

```json
{
  "sessionToken": "qs_…",
  "sdkVersion": "0.2.2",
  "appId": "com.example.app",
  "events": [
    { "seq": 117417600, "t": 0, "type": "session_start",
      "data": { "device": "Google Pixel 8", "sdkInt": 35, "appVersion": "1.4.0",
                "sdkVersion": "0.2.2", "resumed": false } },
    { "seq": 117417601, "t": 6, "type": "foreground" },
    { "seq": 117417602, "t": 9, "type": "screen_view", "screen": "MainActivity" },
    { "seq": 117417603, "t": 4120, "type": "field_focus", "screen": "MainActivity",
      "data": { "field": "promo_code" } },
    { "seq": 117417604, "t": 9874, "type": "field_edit", "screen": "MainActivity",
      "data": { "field": "promo_code", "edits": 7, "clears": 1 } }
  ]
}
```

- `sessionToken` starts `qs_` for a tester's session and `qc_` for your own check.
- `appId` is your app's package name. We use it only for the check, to confirm the build is your app.
- `seq` only ever goes up within a session: by one per event within a launch, and it can skip numbers between launches
  (they're reserved in blocks of 50). A session with no saved state on the device
  starts from a clock-based number (4 a second since 1 January 2026), not 0. Our server keeps the first event for each
  `seq`, so a batch sent twice is stored once.
- `t` is milliseconds since the session started in this launch. It restarts at 0 on each launch.

The event types:

| `type` | When | `data` |
|---|---|---|
| `session_start` | Each launch with a session | `device` (manufacturer and model), `sdkInt`, `appVersion`, `sdkVersion`, `resumed` |
| `foreground`, `background` | The first activity starts, or the last one stops | |
| `heartbeat` | Every 60 s while one of your activities is started | |
| `screen_view` | An activity resumes, or `screen()` | |
| `rage_tap` | 3 or more taps within 700 ms and 48 dp | `taps`, `region` (`top`, `middle` or `bottom`) |
| `field_focus` | An `EditText` gains focus | `field` |
| `field_edit` | An `EditText` loses focus after edits, or `field()` | `field`, `edits`, `clears` |
| `field_abandon` | A field is left empty after typing, or `fieldAbandoned()` | `field` |
| `error` | A crash, sent on the next launch | `kind: "crash"`, `signature` |
| `error` | A freeze, once per freeze | `kind: "anr"`, `signature`, `blockedMs` |
| `error` | `requestFailed()` | `kind: "network"`, `status` |
| `task_marker` | `task()` | `taskId`, `state` |

What the SDK does with each answer:

| Answer | What the SDK does |
|---|---|
| `200` (`{"accepted": 5}`) | Removes the batch from its file |
| `400`, `413`, `422` | Drops the batch: sending it again can't help |
| `404` (unknown session), `410` (session finished) | Stops recording and clears the saved session |
| Any other `4xx` (`403`, `408`, `429`), a `5xx`, or no answer | Keeps the batch and tries again in 10 seconds |

The full reference, our server's rules included, is in the
[Android SDK reference](https://qanaries.com/docs/developer/android-reference/).

## How a test session reaches the SDK

<p align="center">
  <img src=".github/assets/session.png" alt="Diagram: the tester taps Open in the Qanary app, which starts your app with a session token. Qanary.init(this) picks up the token and starts recording. The SDK sends a batch over HTTPS to api.qanaries.com every 10 seconds and when your app goes to the background. Your console shows reports, active time and the struggle report. Everyone else opens your app as usual: no token, nothing recorded." width="100%">
</p>

Once a session starts, later launches of your app keep recording it, from the home screen too, until it ends: our
server says the tester's work is done (their report is in, the test closed, or their claim expired), 15 days pass, or
a new token from Qanary replaces it.

## What it records, and what it never does

- **When:** only after your app was opened from the Qanary app for a test, or by your own verify command. Your other
  users are never recorded. With no session, the SDK attaches no touch or text watchers.
- **What:** each launch's device manufacturer and model, Android API level, your app's `versionName` and the SDK's
  version; app in front or behind; screens viewed and time on each; rage taps; how many times each field was focused,
  edited, cleared or abandoned (counts only); crashes and freezes; the failed-request statuses and task markers your
  app reports; your app's package name with every batch.
- **Never:** text typed into fields, exception messages, request URLs or bodies, screenshots, contacts, location, the
  Android ID, the advertising ID or any other identifier, or anything outside your app. Our server enforces the field
  rule too: it refuses any field event that carries a `value`, `text`, `input`, `content` or `password` key.

It sends only to `https://api.qanaries.com`, over HTTPS. While a session exists it keeps two small files in your app's
no-backup folder (`Context.getNoBackupFilesDir()/com.qanaries.sdk`): `state.json` (the session token, when it
started, the next sequence number) and one events file. Android leaves that folder out of Auto Backup and
device-to-device transfers, so a session never travels to another phone. Each event is on disk before the call that
records it returns, so a crash or a kill loses nothing. The files go when the session ends. The SDK adds one
permission, `INTERNET`, and no activities, services, receivers or providers. We keep what it sends for 180 days, then
delete it.

## Google Play Data safety

In Play Console, **Policy and programs** → **App content** → **Data safety**, declare the SDK's data like this:

| Category | Data type | What the SDK sends |
|---|---|---|
| App activity | App interactions | Screens and time on each, rage taps, text-field counts, task markers, app in front or behind |
| App info and performance | Crash logs | Crash signatures: the exception class and the top stack frame |
| App info and performance | Diagnostics | Freezes, failed-request status codes, the device model, Android version and your app's version |

For each: collected, not shared (we process it for you as a service provider); encrypted in transit; purposes
Analytics and App functionality; not processed ephemerally (we keep it 180 days, then delete it). The SDK records only
people who chose to join a Qanary test and opened your app from Qanary. A sentence you can adapt for your privacy
policy:

> When you join a paid test through Qanary (qanaries.com), the Qanary SDK in this app records how you use it during
> that test: screens viewed, taps, how many times fields were edited (never what you typed), crashes and freezes. It
> sends this to Qanary so we can see where the app is hard to use. It records nothing unless you opened the app from
> the Qanary app for a test.

This is guidance, not legal advice; your own counsel decides what your disclosures say. More in
[Store declarations](https://qanaries.com/docs/developer/store-declarations/#google-play).

## Good to know

- **It writes on your thread.** Each event is appended to its file on the thread that records it, which can be the
  main thread: a few hundred bytes, let past your app's StrictMode disk policy for that moment. Sending runs on the
  SDK's own daemon thread, `qanary-flush`; the freeze watchdog, `qanary-anr`, runs only while a session records.
- **Minified builds.** The SDK brings its own R8 keep rule. Crash and freeze signatures show your class names as they
  are at runtime, so in a minified release build they're obfuscated.
- **No `stop()`.** Sessions end on their own. There's no call to end one early on Android.
- **Offline.** Unsent events wait on disk. The SDK keeps the newest 5,000 and drops the oldest beyond that, and sends
  up to 10 batches in a row once it's back.
- **Limits.** 500 events a batch. A send gives up after 8 seconds to connect and 8 to read. Screen names are cut to
  120 characters, field names to 60, crash signatures to 200. A session lasts 15 days at most on the device.
- **A local API needs cleartext.** If you point `init` at a local `http` endpoint, Android 9 and later block it
  unless your network security config allows that host, and the log says `send failed (-1); will retry`.
- **Updating from 0.2.0.** The first launch moves a session 0.2.0 kept in its preferences into the no-backup folder,
  once.

## Requirements

- Android 5.0 (API 21) or later. Any compile SDK from 21 up.
- Kotlin 1.9 or newer, or plain Java. Its only dependency is `kotlin-stdlib` 1.9.0; a newer one in your app wins.
- About 87 KB as an AAR, before R8. No other libraries, so it can't clash with yours.

## Building from source

With the Android SDK (`ANDROID_HOME`, or `sdk.dir` in `local.properties`) and JDK 17 or later:

```sh
./gradlew :sdk:testDebugUnitTest                           # the unit tests
./gradlew :sdk:publishReleasePublicationToLocalRepository  # the AAR, in sdk/build/repo
```

Built with this repository's Gradle files, the classes in the AAR match the ones served from
`https://qanaries.com/maven` byte for byte, so what you read here is what your app ships.

Questions: [hello@qanaries.com](mailto:hello@qanaries.com).

## License

Not open source. Copyright © 2026 SHYGUY LLC. All rights reserved. The source is published so developers can read
exactly what the SDK records.

SHYGUY LLC grants you a limited, non-exclusive, non-transferable license to include this SDK in your apps to run
Qanary tests. Don't modify it to collect more than it's designed to collect, and don't redistribute it except inside
your apps. Any other use needs written permission from SHYGUY LLC. Use of the SDK is also subject to the
[Qanary terms](https://qanaries.com/terms). It's provided as is, without warranty of any kind. The full text is in
[LICENSE](LICENSE).
