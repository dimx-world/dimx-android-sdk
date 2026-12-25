# dimx-android-sdk

[![](https://jitpack.io/v/dimx-world/dimx-android-sdk.svg)](https://jitpack.io/#dimx-world/dimx-android-sdk)

Android SDK for integrating with the **DimensionX**.

---

## 🔧 Installation

### Step 1. Add the JitPack repository to your settings.gradle

```gradle
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
        maven { url 'https://jitpack.io' }
    }
}
```

### Step 2. Add the dependency to your app-level build.gradle

```gradle
dependencies {
    implementation 'com.github.dimx-world:dimx-android-sdk:Tag'
}
```

> 💡 Replace **Tag** with the latest release version.  
> You can check the latest version badge above or visit [JitPack.io](https://jitpack.io/#dimx-world/dimx-android-sdk).

## When a build must update

Every connection the SDK opens begins by telling the platform what this
build is - app, version, version code and the protocol it speaks - and the
platform answers with its verdict on the build, if it has one. Nothing is
sent about the holder, and this happens whether or not telemetry is on.
Nothing waits for it either; the verdict arrives at the one handler the app sets:

```java
Context.inst().setClientUpdateHandler(update -> {
    if (update.isRequired()) { /* stop and say so */ }
    else if (update.shouldPrompt()) { /* a nudge, at your own pace */ update.markPrompted(); }
});
```

`required` is a rare case: the platform has moved past this build. The SDK
refuses every request from then on (`E1003`), and `showARScreen` opens
nothing - it runs the handler set with
`Context.inst().setUpdateRequiredHandler(...)` when the app set one, and
shows its own dialog with the store link when it did not.
`Context.updateStatus()` says where the build stands at any time - `Unknown`
until the platform has answered on this run (offline, or not yet connected),
`None`, `Advisory`, `Required` - `Context.clientUpdate()` is the verdict
itself, or null, and `Context.requireCurrentBuild()` throws
`ClientUpdate.UpdateRequiredException` for code that would rather catch.

## Telemetry

The engine can report to the DimensionX platform: a marker when a session
ends in a crash, its errors, session and frame-rate records - and, when the
platform's operators switch one install to verbose for a while, its full log
stream, ending on its own. It is off unless the app turns it on:

```java
AppConfig config = new AppConfig();
config.setTelemetryEnabled(true, "android-sdk");
Context.initializeWithConfig(getApplicationContext(), config);
```

What is sent is tied to an install id the SDK mints (never a device
identifier) and the signed-in DimensionX account. Nothing is sent while it
is off; the app's own crash reporter is unaffected.

## Push notifications

What DimensionX has to tell a user - a receipt was checked, a prize is
waiting, a venue has news they agreed to hear - can reach the phone while your
app is closed. It is off unless the app turns it on:

```java
AppConfig config = new AppConfig();
config.setPushNotificationsEnabled(true);
config.setNotificationIcon("ic_notification");  // a drawable of yours, one colour on transparent; a bell without it
Context.initializeWithConfig(getApplicationContext(), config);
```

The messages come through Firebase Cloud Messaging, which takes two things more:

1. **The app registered in the DimensionX Firebase project.** Send us its package
   name. You get back a `google-services.json` for your build or, for an app
   without the Google Services plugin, the four values of it that the SDK needs:

   ```java
   config.setPushFirebaseProject(applicationId, apiKey, projectId, senderId);
   ```

2. **Firebase's installation ids switched on**, in the `<application>` of your
   `AndroidManifest.xml`. DimensionX sends to these ids, and not to the
   registration tokens they replace, which Firebase has deprecated:

   ```xml
   <meta-data
       android:name="firebase_messaging_installation_id_enabled"
       android:value="true" />
   ```

From Android 13 on, an app's notifications are off until the user allows them.
The DimensionX page puts Android's question at the first start, after the one
about the location. A signed-in user who refused is reminded by a small card on
the page, a week later and then every 30 days, which leads to Android's question
or to the app's notification settings. If your app backs up its data, leave
the SDK's `Permissions.xml` (domain `sharedpref`) out of the backup:
restored, it says that the question was already answered, and it never comes.
A user who is signed out gets no messages, and nothing is shown while
the app is open. A tap opens the message's page, an `https://go.dimx.world/d/...`
link, in the activity of your app that takes such links, else in the one
`setAppScreenActivity` names. Every message is in the user's wallet too, under
Messages, and one they have read there, or on another phone, is taken off this
one.

### An app with Firebase messages of its own

* Firebase delivers through an app's default Firebase project alone. An app
  whose default project is its own cannot receive the DimensionX messages.
* The switch to installation ids is the whole app's. If your server still sends
  to registration tokens, move it to installation ids first.
* Android hands every message to one service, and yours comes before the SDK's.
  Pass ours on from it:

  ```java
  @Override
  public void onMessageReceived(@NonNull RemoteMessage message) {
      if (PushNotifications.onMessage(this, message.getData())) return;
      // a message of your own
  }
  ```

### What every build carries

The SDK depends on `firebase-messaging` 25.1.3, whose manifest adds the
`POST_NOTIFICATIONS` permission to your app whether or not you turn this on.
With it off, the SDK asks for nothing and shows nothing. An app that has a
Firebase project is also registered with Firebase messaging at its first start,
which the library does by itself; set `firebase_messaging_auto_init_enabled` to
`false` in the manifest to stop that. The SDK needs no such start: it registers
the phone once the user allows notifications.

With push notifications on, the app collects a device identifier - Firebase's
installation id, kept with the signed-in account to send its messages to.
Declare it in Google Play's Data safety form.

## The Live View cover

While the camera starts - a second or two on some phones - the AR screen
shows the engine's Live View cover, the DimensionX animation on white, in
place of a black surface, and the screen that opened Live View cross-fades
into it. The cover fades away with the camera's first frame. Nothing to
configure: the cover ships with the engine.
