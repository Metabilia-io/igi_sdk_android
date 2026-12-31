# IGI SDK — Android

Embeds the Metabilia / IGI consumer experience (events, marketplace,
auctions, wishlist, mystery boxes, account history) into a host
Android app as a Jetpack Compose surface. Distributed as an AAR via
Maven Central.

## Requirements

| | |
|---|---|
| `compileSdk` | **37** (the AAR declares `minCompileSdk 37`) |
| `targetSdk` | **36** (tested; your choice) |
| `minSdkVersion` | **29** (Android 10.0) |
| Kotlin | **2.4.x** (the SDK is compiled with 2.4.21) |
| Compose BOM | **2026.09.00** (comes with the SDK through `api`) |
| Android Gradle Plugin | **8.13+**, tested with **9.2.1** (Gradle 9.4.1) |
| Java toolchain | **17** |
| Hilt | **Not required.** SDK runs its own internal DI container; partner hosts can use Hilt or not. |

> **Note:** `4.2.1` raises `compileSdk` to 37 and Kotlin to 2.4; see [What's new in 4.2.1](#whats-new-in-421). Earlier: `4.1.0` raised the `minSdkVersion` floor from 26 → 29 and bumps Kotlin from 2.1.20 → 2.3.0 (with matching Compose Compiler + Compose BOM `2026.03.01`). Hosts targeting API 26–28 cannot upgrade to 4.1.0 — stay on the latest `4.0.x` release until the host bumps. See [the migration / version notes](#whats-new-in-410) below for the rationale.

## Install

The SDK is published to **Maven Central** under
`io.metabilia:igi_sdk`. No authentication, no Personal Access Token,
no per-engineer credential provisioning — `mavenCentral()` is enough.

```groovy
// Project-level build.gradle (or settings.gradle)
allprojects {
    repositories {
        google()
        mavenCentral()
    }
}

// app/build.gradle
dependencies {
    implementation 'io.metabilia:igi_sdk:4.3.0'
    // ...your existing deps (Firebase, Branch, etc.)
}
```

That single line pulls in everything the SDK exposes publicly:
Compose UI, Material 3, Coroutines, Lifecycle-Compose, Navigation,
activity-compose. All internal deps (Retrofit, Moshi, OkHttp,
Pusher, Stripe, Coil, EncryptedSharedPreferences, DataStore) are
declared `implementation` in the SDK's POM and don't appear on
your compile classpath. **No Hilt plugin or annotation processors
required.**

## Initialization

Initialize the SDK exactly once at process start, in your
`Application.onCreate`. The SDK requires an API key, environment,
and subdomain — all three come from Metabilia ops.

```kotlin
import android.app.Application
import com.google.firebase.messaging.FirebaseMessaging
import com.igotitinc.sdk.IGIManager
import com.igotitinc.sdk.config.IGIEnvironment

class MyApp : Application() {

    override fun onCreate() {
        super.onCreate()

        // Captures `applicationContext` for the SDK's internal DI
        // container. Must run before any other `IGIManager.getInstance()`
        // call in this process.
        IGIManager.getInstance().initialize(
            apiKey = BuildConfig.IGI_API_KEY,
            environment = IGIEnvironment.PRODUCTION,
            subDomain = "<SUBDOMAIN_FROM_METABILIA>",
            context = this,
        )

        // Active FCM token fetch — see "Push notifications" below.
        FirebaseMessaging.getInstance().token.addOnCompleteListener { task ->
            if (task.isSuccessful) IGIManager.getInstance().setDeviceToken(task.result)
        }
    }
}
```

Register the Application class in your `AndroidManifest.xml`:

```xml
<application
    android:name=".MyApp"
    ...>
```

The valid `IGIEnvironment` values are:

| Environment | Constant |
|---|---|
| Development | `IGIEnvironment.DEVELOPMENT` |
| Production | `IGIEnvironment.PRODUCTION` |

> **Legacy 3.x parity:** `IGIManager.getInstance()` is parameterless,
> mirroring the legacy Java SDK shape. Code carried over from a
> 3.x integration keeps compiling — only the `manager.initialize(...)`
> bootstrap call is new.

## Hosting the SDK UI

`IGIMainActivity` is the SDK's entry point — a 5-tab shell (events,
wishlist, mystery boxes, account, etc.) with all intra-SDK
navigation handled internally. Launch it via `Intent` from your
host wherever in your flow makes sense (post-login, splash, button
tap, push deep-link receiver — see **Push notifications** below):

```kotlin
import android.content.Intent
import com.igotitinc.sdk.ui.mainTabs.IGIMainActivity

startActivity(Intent(this, IGIMainActivity::class.java))
```

`IGIMainActivity` needs to be declared in your `AndroidManifest.xml`
— the canonical declaration (with the push-deeplink intent-filter)
is in **Required `AndroidManifest.xml`** below. It's a plain
`ComponentActivity` (no `@AndroidEntryPoint`) so it works regardless
of whether your host uses Hilt. Mirrors the iOS `IGIMainTabView`
1:1 — partners shipping both platforms get the same SDK surface on
each.

## Push notifications

When the user taps an IGI push, the SDK opens the right item-detail
screen. How the tap reaches the SDK depends on how the notification
was sent:

- **With `click_action = "IGI_PUSH_DEEPLINK"`.** The IGI backend adds
  this action when it is enabled for your team (your Metabilia
  contact can confirm whether it is) and the team has at least one
  live item. Android delivers the tap as an `Intent` with that action
  and the push payload as extras. Declare a matching intent-filter
  (section 1) and `IGIMainActivity` opens over whatever screen your
  app is showing.
- **Without it.** The tap opens your app's launcher activity, with
  the push payload as extras. Your launcher activity must pass those
  extras on to `IGIMainActivity` (section 1, "Taps that open your
  launcher activity").

Wire up both, so taps route correctly whichever form a push arrives
in.

Wiring is host-owned across four pieces:

### 1. Tap-routing via intent-filter (cold-start + warm taps)

The simplest path is to declare the intent-filter directly on
`IGIMainActivity` in your `AndroidManifest.xml`:

```xml
<activity
    android:name="com.igotitinc.sdk.ui.mainTabs.IGIMainActivity"
    android:exported="true">
    <intent-filter>
        <action android:name="IGI_PUSH_DEEPLINK" />
        <category android:name="android.intent.category.DEFAULT" />
    </intent-filter>
</activity>
```

`IGIMainActivity.onCreate` inspects `intent.extras` automatically,
calls `IGIManager.getInstance().shouldHandleRemoteMessage(...)` /
`handleRemoteMessage(...)`, and routes to the right screen — no glue
code needed in your host.
The SDK persists the user's auth via `EncryptedSharedPreferences`,
so the launched session resumes without re-prompting.

#### Optional: route through your own activity first

If you need to intercept the tap before launching `IGIMainActivity`
(custom auth check, analytics, conditional routing), declare the
intent-filter on a router activity in your host instead, then
forward the extras:

```kotlin
import android.content.Intent
import android.os.Bundle
import androidx.activity.ComponentActivity
import com.igotitinc.sdk.IGIManager
import com.igotitinc.sdk.ui.mainTabs.IGIMainActivity

class PushTapRouterActivity : ComponentActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val extras = intent?.extras
        if (extras != null) {
            val data = extras.keySet()
                .mapNotNull { key -> extras.getString(key)?.let { value -> key to value } }
                .toMap()
            if (IGIManager.getInstance().shouldHandleRemoteMessage(data)) {
                // ...your custom pre-launch logic (auth check, analytics, ...).
                // Then hand off to the SDK with extras forwarded:
                startActivity(
                    Intent(this, IGIMainActivity::class.java).putExtras(extras)
                )
            }
        }
        finish()
    }
}
```

```xml
<activity
    android:name=".PushTapRouterActivity"
    android:exported="true"
    android:noHistory="true">
    <intent-filter>
        <action android:name="IGI_PUSH_DEEPLINK" />
        <category android:name="android.intent.category.DEFAULT" />
    </intent-filter>
</activity>
```

#### Taps that open your launcher activity

Pushes sent without `click_action` open your launcher activity.
Forward IGI payloads from it to `IGIMainActivity`, in both `onCreate`
(app was not running) and `onNewIntent` (app was in the background):

```kotlin
import android.content.Intent
import android.os.Bundle
import androidx.activity.ComponentActivity
import com.igotitinc.sdk.IGIManager
import com.igotitinc.sdk.ui.mainTabs.IGIMainActivity

class LauncherActivity : ComponentActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        if (forwardIgiPush(intent)) return
        // ...your normal launch flow.
    }

    override fun onNewIntent(intent: Intent) {
        super.onNewIntent(intent)
        forwardIgiPush(intent)
    }

    /** Opens the SDK on the pushed item. Returns true if it was an IGI push. */
    private fun forwardIgiPush(intent: Intent?): Boolean {
        val extras = intent?.extras ?: return false
        val data = extras.keySet()
            .mapNotNull { key -> extras.getString(key)?.let { value -> key to value } }
            .toMap()
        if (!IGIManager.getInstance().shouldHandleRemoteMessage(data)) return false
        startActivity(Intent(this, IGIMainActivity::class.java).putExtras(extras))
        return true
    }
}
```

If your launch flow must finish first (a splash screen that waits for
`initialize`, for example), keep the extras and forward them once it
has.

### 2. `FirebaseMessagingService` subclass (token + foreground delivery)

The intent-filter above handles tap-routing, but partners still
need an FCM service to (a) forward token rotations to the SDK,
and (b) optionally hand foreground push payloads to
`handleRemoteMessage` so the SDK updates internal state when a
push arrives while the app is open.

```kotlin
import com.google.firebase.messaging.FirebaseMessagingService
import com.google.firebase.messaging.RemoteMessage
import com.igotitinc.sdk.IGIManager

class FirebaseMessagingForwarder : FirebaseMessagingService() {

    override fun onNewToken(token: String) {
        IGIManager.getInstance().setDeviceToken(token)
    }

    override fun onMessageReceived(remoteMessage: RemoteMessage) {
        val data = remoteMessage.data
        if (data.isEmpty()) return
        val manager = IGIManager.getInstance()
        if (manager.shouldHandleRemoteMessage(data)) {
            manager.handleRemoteMessage(data)
        }
        // Non-IGI pushes: handle here if your app dispatches its own.
    }
}
```

```xml
<service
    android:name=".firebase.FirebaseMessagingForwarder"
    android:exported="false">
    <intent-filter>
        <action android:name="com.google.firebase.MESSAGING_EVENT" />
    </intent-filter>
</service>
```

A push that arrives while your app is in the foreground is delivered
to `onMessageReceived` and Android shows no notification for it. If `IGIMainActivity`
is open, `handleRemoteMessage` takes the user straight to the item.
Otherwise the SDK holds the item and opens it the next time
`IGIMainActivity` is shown. (iOS shows a banner instead and opens the
item when the user taps it.) To show a notification here, post your
own notification whose tap starts `IGIMainActivity` with the push
data as extras, instead of calling `handleRemoteMessage`.

### 3. Active token fetch on every launch

`onNewToken` only fires when the FCM token genuinely rotates, and
Firebase caches tokens at the Google Play Services layer across app
uninstalls. A fresh dev install on the same emulator can quietly
reuse the previous token without firing the callback. In production
a token rotation that happens while the app process is dead can
leave your host without a fresh value.

Fetch explicitly in `Application.onCreate` (already shown in the
init snippet above). `IGIManager.getInstance().setDeviceToken(...)`
is idempotent and dedup-guarded — calling it on every launch is
cheap.

### 4. `POST_NOTIFICATIONS` runtime permission (Android 13+)

Required for any notification to render. Prompt the user at a
sensible moment in your UX (post-login, post-onboarding, or first
launch). The SDK does **not** prompt — it only consumes the token
once it exists.

```xml
<!-- AndroidManifest.xml -->
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
```

```kotlin
import android.Manifest
import androidx.activity.compose.rememberLauncherForActivityResult
import androidx.activity.result.contract.ActivityResultContracts
import androidx.compose.runtime.Composable
import androidx.compose.runtime.LaunchedEffect
import androidx.core.content.ContextCompat
import android.content.pm.PackageManager
import android.os.Build

@Composable
fun NotificationPermissionPrompt() {
    if (Build.VERSION.SDK_INT < Build.VERSION_CODES.TIRAMISU) return
    val context = LocalContext.current
    val launcher = rememberLauncherForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { /* result ignored — re-prompt next launch if needed */ }
    LaunchedEffect(Unit) {
        val granted = ContextCompat.checkSelfPermission(
            context, Manifest.permission.POST_NOTIFICATIONS,
        ) == PackageManager.PERMISSION_GRANTED
        if (!granted) launcher.launch(Manifest.permission.POST_NOTIFICATIONS)
    }
}
```

## Analytics

The SDK is provider-agnostic. It emits string-keyed events through
an `IGIAnalyticsListener` interface; the host implements that and
forwards to Firebase / Mixpanel / Amplitude / etc. Event names and
payload keys are stable across releases — see
[`analytics/IGIAnalyticsEvents.kt`](src/main/kotlin/com/igotitinc/sdk/analytics/IGIAnalyticsEvents.kt)
for the constants.

```kotlin
import android.os.Bundle
import com.google.firebase.analytics.FirebaseAnalytics
import com.google.firebase.analytics.ktx.analytics
import com.google.firebase.ktx.Firebase
import com.igotitinc.sdk.analytics.IGIAnalyticsListener

class AnalyticsBridge(private val analytics: FirebaseAnalytics) : IGIAnalyticsListener {
    override fun trackEvent(eventName: String, parameters: Map<String, Any>?) {
        val bundle = Bundle().apply {
            parameters?.forEach { (k, v) ->
                when (v) {
                    is String -> putString(k, v)
                    is Int -> putInt(k, v)
                    is Long -> putLong(k, v)
                    is Double -> putDouble(k, v)
                    is Boolean -> putBoolean(k, v)
                }
            }
        }
        analytics.logEvent(eventName, bundle)
    }
}

// Register after manager.initialize(...) succeeds:
IGIManager.getInstance().setAnalyticsListener(
    AnalyticsBridge(Firebase.analytics)
)
```

## Theming

**No SDK-side theme configuration needed.** `IGIMainActivity` reads
the launched activity's Android XML theme — your host's
`<application android:theme="@style/AppTheme">` (or per-activity
override) — and bridges it into Compose's Material 3 `ColorScheme`
automatically. Whatever colors you've declared in `themes.xml` /
`colors.xml` for your own activities flow through to SDK screens.

This matches the legacy Java IGI SDK's behavior: partners declare
team branding in standard Android theme attributes, every screen
(host's and SDK's) inherits from the same source.

### What attributes get picked up

```xml
<style name="AppTheme" parent="Theme.AppCompat.Light.DarkActionBar">
    <item name="colorPrimary">@color/team_primary</item>      <!-- → MaterialTheme.colorScheme.primary -->
    <item name="colorAccent">@color/team_accent</item>        <!-- → MaterialTheme.colorScheme.secondary (AppCompat fallback) -->
    <item name="android:colorBackground">@color/team_bg</item>  <!-- → MaterialTheme.colorScheme.background -->
</style>
```

For richer mappings (Material 3's `onPrimary` / `surface` /
`onSurface` / `error` / etc.), use a `Theme.Material3.*` parent and
declare the corresponding M3 attributes — the SDK reads all of them.
Slots not declared in your theme fall back to the IGI default
palette (Navy + Gold) — same fallback the SDK shipped before the
bridge.

### Light/dark detection

The bridge reads `?android:isLightTheme` and returns a
`lightColorScheme` or `darkColorScheme` accordingly. Hosts on a
DayNight theme parent get auto-switched alongside the system; hosts
on a fixed `Theme.AppCompat.Light.*` stay light regardless of the
system dark-mode setting.

### Cross-platform parity

Android `MaterialTheme.colorScheme` slots map to the same role
names as the iOS `IGI_KEY_*_COLOR` theme dictionary keys (primary,
secondary, onPrimary, background, etc.). Both SDKs source from the
same product palette per team — declared in
`themes.xml` / `colors.xml` on Android, in the
`IGIManager.themeDictionary` on iOS.

## Required `AndroidManifest.xml`

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />

<application
    android:name=".MyApp"
    android:label="@string/app_name"
    android:theme="@style/AppTheme"
    ...>

    <!-- SDK entry point. `exported="true"` + the intent-filter let
         the OS deliver tapped IGI push notifications here directly
         (see "Push notifications" above). If your host doesn't ship
         IGI push deep-linking, drop the intent-filter and set
         `exported="false"`. -->
    <activity
        android:name="com.igotitinc.sdk.ui.mainTabs.IGIMainActivity"
        android:exported="true">
        <intent-filter>
            <action android:name="IGI_PUSH_DEEPLINK" />
            <category android:name="android.intent.category.DEFAULT" />
        </intent-filter>
    </activity>

    <!-- FCM forwarder — see "Push notifications" #2 above. -->
    <service
        android:name=".firebase.FirebaseMessagingForwarder"
        android:exported="false">
        <intent-filter>
            <action android:name="com.google.firebase.MESSAGING_EVENT" />
        </intent-filter>
    </service>
</application>
```

## What's new in 4.3.0

Mystery boxes get a scratch-off reveal, bids get vibrations, and the receipt and tab bar are tidier. Toolchain and setup are the same as `4.2.x`. Coming from `4.1.3` or earlier, read [What's new in 4.2.1](#whats-new-in-421) first.

```diff
- implementation 'io.metabilia:igi_sdk:4.2.2'
+ implementation 'io.metabilia:igi_sdk:4.3.0'
```

### Check before you upgrade

- **New permission: `VIBRATE`.** The SDK's manifest declares it, so it merges into your app. Android never prompts users for it.
- **Removed from `IGIItemDetailViewModel` and `ReceiptViewModel`:** the old mystery-box state and handlers, for example `onMysteryRevealTapped` and `onShipConfirmed`. They served only the SDK's own screens. The mystery-box calls on `IGISdk`, including `shipMysteryBox(requestId)`, keep their signatures.

### Instant mystery boxes

- **Scratch-off reveal.** Buying an instant mystery box, or tapping "Reveal Mystery" on its receipt, opens a full-screen card the buyer scratches with a finger, with sound and vibration. There is a mute button, and "Reveal now" for anyone who would rather not scratch.
- **Golden Ticket.** If the box won one, the ticket is scratched next and both prizes are shown side by side.
- **Shipping address.** Before a box ships, the buyer sees the address it is going to and can change it.
- **Other audio.** The scratch sound doesn't interrupt audio that is already playing, and stays off when the phone is on silent or vibrate.

### Bid vibrations

One blip when the user's bid is accepted, two when they are outbid, three when they win. Outbid and won play only while that item's page is open.

### Receipt

- Shipping and payment details are in compact cards, SKU is one line, and Size is gone.
- "Report Problem" stays at the bottom of the screen.
- Credit and discount are listed only when they apply, and tracking only once there is a number.

### Tab bar and controls

- The bottom tab bar is flatter and shorter, with the selected tab in your theme's `colorPrimary`. If that color would be hard to see on the bar, the text color is used.
- The shortcut row, the switcher on Current and History, and the Sort/Filter bar match the iOS SDK.
- The "Exit" button on Collections is unchanged for partner apps.

## What's new in 4.2.2

A bug-fix release. No API, toolchain or setup changes from `4.2.1`. Coming from `4.1.3` or earlier, read [What's new in 4.2.1](#whats-new-in-421) first.

```diff
- implementation 'io.metabilia:igi_sdk:4.2.1'
+ implementation 'io.metabilia:igi_sdk:4.2.2'
```

- **First bid on an auction** starts at the starting price, as on iOS. Before, the app added the bid increment, so a $10 auction opened at $12.
- **Account History** shows a new purchase the next time the user opens it. Before, it kept the old list until the user pulled to refresh.
- **Search** keeps the title bar and results visible while the keyboard is open. Before, they slid off the top of the screen.

## What's new in 4.2.1

`4.2.1` lines the SDK up with the FanReach "Dingo" toolchain and brings address autocomplete back. `4.2.0` was never published to Maven Central, so everything since `4.1.3` ships here.

```diff
- implementation 'io.metabilia:igi_sdk:4.1.3'
+ implementation 'io.metabilia:igi_sdk:4.2.1'
```

### What your host app must do

1. **Compile with Android SDK 37.** The AAR declares `minCompileSdk 37`; a host on `compileSdk 36` or lower fails `checkAarMetadata`. `targetSdk` doesn't have to change (the SDK is tested at 36) and `minSdk` stays at 29.
2. **Kotlin 2.4.** The SDK is compiled with Kotlin 2.4.21, so Kotlin hosts need a compiler that reads 2.4 metadata: use 2.4.x. Java-only hosts are unaffected.
3. **Compose 1.12 / Material3 1.4 come with the SDK** (Compose BOM 2026.09.00, through `api`). Gradle picks the higher of your versions and ours. A host using Compose must apply the Compose compiler plugin matching its own Kotlin version.
4. **AGP 8.13 or newer.** The AAR is built with AGP 9.2.1 / Gradle 9.4.1 and verified against an AGP 9.2.1 host. Older AGP versions that support `compileSdk 37` should work but aren't tested.

The SDK doesn't depend on Firebase, protobuf or ConstraintLayout Compose. A host with Firebase BOM 35.0.2 (Firestore, Messaging) and `constraintlayout-compose` 1.1.2 resolves `protobuf-javalite` 4.36.1, `constraintlayout-core` 1.1.2 and `kotlin-stdlib` 2.4.21.

No call was removed or renamed: `IGIManager.getInstance()` / `initialize(...)`, `IGISdk`, `IGIMainActivity` and `IGIMainTabs` are used as in 4.1.3.

### Behavior changes you may notice

- **An "Exit" button on Collections.** Hosts that launch `IGIMainActivity` see "Exit" at the top left of Collections, as on iOS; it closes the activity. Set `IGIManager.getInstance().isWhiteLabel = true` to hide it when the SDK is your whole UI. Hosts embedding `IGIMainTabs` get no button unless they pass `IGIMainTabsCallbacks(onExitTapped = …)`.
- **Analytics values match iOS.** `trackPurchase`, `trackBid`, `trackPromotion`, `trackAddPayment` and `trackAddShipping` now fire from the SDK's own screens. `itemId` is the item's SKU (it was the listing id), points items report their price in points with currency `"POINTS"`, and `bidType` uses the iOS labels (`"Normal Flash Auction"`, `"Dutch Auction"`, …) instead of `"bid"`.
- **`IGIManager.initialize` calls back later.** The optional callback fires once company settings and the signed-in user's profile have loaded, on the main thread, as on iOS. Its error is the company-settings error, if any. `IGIEventSDKIntialized` moved to the same point. Hosts that pass no callback see no change.
- **Text scales with the system font only up to 120%**, so large font settings no longer break layouts.

### Address autocomplete works again

The shipping-address form's suggestions came from HERE, called directly from the SDK, and that service is no longer available. 4.2.1 asks the Metabilia backend instead, which uses Google. Nothing to set up on your side. Suggestions appear after a 300 ms pause in typing once Address Line 1 has 4 or more characters, and only for signed-in users. Picking one fills the street, city, state, zip and country. If a suggestion can't be loaded, the form keeps what the user typed.

### Heads-up: Firebase Messaging 26 deprecations (host side)

Firebase BOM 35 brings `firebase-messaging` 26, which deprecates `FirebaseMessaging.getInstance().token` and `FirebaseMessagingService.onNewToken`: the two calls the push recipe above uses to forward the FCM token. They still compile and work. Don't switch to `FirebaseMessaging.register()` / `onRegistered(installationId)` yet: that gives you a Firebase installation ID, not an FCM token, and our backend sends pushes to FCM tokens.

### Other changes since 4.1.3

- **Payment holds:** buy, bid and other actions show an "update your card" sheet when the account's payment is on hold. The last saved card can be removed again.
- **Card sheet** preselects the backend's default card.
- **Signed in after relaunch:** the SDK restores the user's profile from the saved token at start-up.
- **Winner pushes** (`winner_auction`, `winner_bid`, `winner_raffle`) open the won item.
- **Item screens:** opening a second item (for example from a push while one is open) no longer replaces the first; Back returns to it.
- **Receipt:** a revealed mystery box shows its prize; "Report Problem" wording and a "Pickup from Venue" line for venue pickups.
- **Store-credit notice** on purchase and bid confirmations, for buyers with store credit.
- **Item lists skip unknown item types** instead of failing the whole list.
- **Push tokens:** blank or placeholder FCM tokens (under 100 characters) are no longer uploaded.
- **Team settings:** ads follow the backend's `is_show_ads` flag; leaderboard and marketplace stay hidden when the flag is missing.
- **Report Problem** emails the team's own support address, and web pages (rules, privacy, terms, FAQs) open in an in-app browser tab.
- **Layout:** the tab bar is opaque and its labels stay on one line; item-card titles, login fields and Settings no longer clip at large font sizes. Autocorrect is off on the address form's State field.
- **New public API (additive):** `IGISdk.isWhiteLabel`, `IGIManager.isWhiteLabel`, `IGIMainTabsCallbacks.onExitTapped`.

## What's new in 4.1.3

`4.1.3` is an analytics-parity patch. No public API changes; drop-in replacement for `4.1.2`.

```diff
- implementation 'io.metabilia:igi_sdk:4.1.2'
+ implementation 'io.metabilia:igi_sdk:4.1.3'
```

### `IGIAnalyticsListener.trackEvent` now receives `user_id` on every event

Previously the Android SDK dispatched named events with an empty attribute map. `4.1.3` auto-attaches `{"user_id": <current user id>}` to every `trackEvent` call at the `IGIAnalyticsManager` layer — mirrors iOS's behavior since inception. Your listener will now see:

```kotlin
override fun trackEvent(eventName: String, attributes: Map<String, Any>) {
    // attributes["user_id"] is present on every event.
    // "" (empty) for guest / not-yet-authenticated sessions.
}
```

Attributes you pass explicitly (via the two-arg `trackEvent(eventName, attributes)` overload) still win on key collision — the SDK doesn't overwrite caller-supplied `user_id`.

### Seven events now ship rich attributes (matching iOS)

These events previously fired with `{}`; they now match iOS's payload shape:

| Event | Attributes shipped |
|---|---|
| `IGIEventItemTradableClaimed` | `user_id`, `item_id`, `event_item_id` |
| `IGIEventItemOfferedForSale` | `user_id`, `item_id`, `event_item_id`, `offer_price`, `currency` |
| `IGIEventItemIssueReported` | `user_id`, `source`, `source_id`, `issue_type` |
| `IGIEventMysteryBoxShipped` | `user_id`, `request_id` |
| `IGIEventMysteryBoxRevealed` | `user_id`, `request_id`, `item_id` (best-effort from reveal response) |
| `IGIEventMysteryBoxRedeemedForCredit` | `user_id`, `request_id` |
| `IGIEventMysteryBoxComponentsViewed` | `user_id`, `item_id` |

For partners with a Firebase / Mixpanel / Amplitude bridge that keys on `user_id` for funnels: no code change on your side — the field just starts appearing.

## What's new in 4.1.2

`4.1.2` is a partner-integration UX patch. No public API changes; drop-in replacement for `4.1.1`.

```diff
- implementation 'io.metabilia:igi_sdk:4.1.1'
+ implementation 'io.metabilia:igi_sdk:4.1.2'
```

### Collections shortcut for single-event partners

Partner integrations that expose a single event through the SDK (e.g. a team app with one live drop) previously briefly showed the Collections screen on cold launch and let users tap the Collections bottom-bar to reach a nearly-empty list. `4.1.2` treats a single-event fetch as the tab-root content directly:

| Fetch state | Rendering |
|---|---|
| Loading | Centered `CircularProgressIndicator` while `/events` is in flight |
| `events.size == 1` (non-promotion) | `IGIItemsExploreScreen(source = Event(...), hideBackButton = true)` rendered inline as the Collections tab root — no back, no push, no way to reach a Collections screen |
| Otherwise | Existing Collections screen (mini-tiles + event grid + search top-bar), unchanged |

Tapping the Collections bottom-bar in single-event mode keeps the user on the items list. Behavior mirrors the legacy Java SDK's single-event flow and iOS 4.1.1's Collections fix.

### Auth-state refresh bug on Current + History tabs

Fixed a bug where entering the SDK as an unauthenticated user (guest / logged-out flow), tapping the Current or History tab, then completing an in-tab login would leave the user stuck on "Login Required" — even though other tabs (e.g. Settings) correctly reflected the logged-in state. Root cause was a `loadIfNeeded()` flag that flipped to `true` on the logged-out screen mount and blocked the subsequent login-transition observer from firing.

Partner-side impact: no code change. Login → data now renders immediately on Current and History regardless of what tab the login happened on.

### `demosdk` build variant now includes a demo launcher

Reference-only — matters if you're consuming the reference `IGISampleApp_android` module for integration testing rather than depending on the AAR directly. The `demosdk` product flavor now boots into a `DemoLauncherActivity` with three partner-integration entry paths (Login / Host App User / Logged Out User), matching iOS's `DEMO_SDK` target. The `igi` production flavor is unaffected.

## What's new in 4.1.1

`4.1.1` is a patch release fixing a crash-on-launch on **Android 16 / Pixel 7 Pro** when upgrading from `4.0.x` in-place. No public API changes; drop-in replacement for `4.1.0`.

**Symptom in 4.1.0:** App crashes at splash with `javax.crypto.AEADBadTagException` on the first read of the encrypted token store. Trace bottoms out at `EncryptedSharedPreferences.create(...)` with a `KeyStoreException: Signature/MAC verification failed`. Affects partners whose users upgraded from `4.0.x` over the top (the path almost all real partners take); fresh installs of `4.1.0` are unaffected.

**Root cause:** `androidx.security:security-crypto` stores its Tink keyset in a SharedPreferences file encrypted under a master key in Android Keystore. On certain Android-version transitions (including the OS-level Keystore2 changes shipping in Android 16), the on-disk keyset and the Keystore master key can fall out of sync — the AEAD tag check fails on first decrypt and the throw kills the app. `androidx.security.crypto` is a deprecated AndroidX library and Google has signalled this class of crash will not be fixed upstream.

**Fix in 4.1.1:** Both internal `EncryptedSharedPreferences`-backed stores (`IGITokenStore`, `IGIDeviceTokenStore`) now catch the decrypt failure, wipe the corrupt prefs file, and rebuild from scratch. Users are signed out (the access token is in the wiped file) and re-authenticate normally; the FCM token re-derives from Firebase on next launch. **No crash, no manual recovery.**

**Defense-in-depth changes:**

- The reference host app's manifest excludes both SDK prefs files from Android Auto Backup + device-transfer (`data_extraction_rules.xml` + `backup_rules.xml`). This avoids the backup-restore variant of the same bug — restoring a SharedPreferences file from cloud backup onto a device where the Keystore master key wasn't restored alongside.

If you're embedding the SDK, mirror the host's `data_extraction_rules.xml` + `backup_rules.xml` files (one-line snippets per file; copy from the sample app). Optional but recommended.

```diff
- implementation 'io.metabilia:igi_sdk:4.1.0'
+ implementation 'io.metabilia:igi_sdk:4.1.1'
```

## What's new in 4.1.0

`4.1.0` is a toolchain-alignment release:

- **Kotlin 2.3.0** (up from 2.1.20). Matching **Compose Compiler 2.3.0** and **KSP 2.3.0** (KSP 2.x adopted a unified version scheme that tracks Kotlin directly — no more dual `<kotlin>-<ksp-patch>` format).
- **Compose BOM 2026.03.01** (up from 2025.12.01).
- **`minSdkVersion` 29** (up from 26). **Breaking change for hosts on API 26–28** — those hosts cannot upgrade to 4.1.0; stay on the latest `4.0.x` release.
- **`targetSdkVersion` 36** (unchanged from 4.0.x).

**No public API surface changes.** A `4.0.x` integration that meets the new `minSdkVersion 29` floor upgrades to `4.1.0` with a single `implementation` line bump:

```diff
- implementation 'io.metabilia:igi_sdk:4.0.2'
+ implementation 'io.metabilia:igi_sdk:4.1.0'
```

### Why bump?

Kotlin's stdlib + Compose runtime versions are determined by Gradle's highest-wins resolution across the full dependency graph. When a partner integration's other dependencies pull in `kotlin-stdlib:2.3.0` (Kotlin 2.3 era libraries are increasingly common), our SDK has to compile against the same Kotlin major to stay binary-compatible at the bytecode + IR level. Compose Compiler + KSP must match the Kotlin compiler version exactly (they're built against a specific compiler), so a Kotlin bump cascades through both.

The `minSdkVersion` raise is driven by transitive dependency requirements introduced in the new Compose BOM and Kotlin stdlib — Compose runtime APIs no longer maintain support for API 26–28.

### Kotlin 2.3.0 source-level changes (advisory)

If your host code reads or extends our model types in advanced Kotlin Concurrency contexts (`Task` blocks, custom `CoroutineScope`s touching SDK types from multiple dispatchers), you may see new warnings flagged by Kotlin 2.3's tighter null inference. These are advisory — not errors. Existing 4.0.x integrations don't need code changes for the bump.

## Migrating from 3.x to 4.x

The 4.x release line replaces the Java + XML SDK that 3.x clients
shipped against with a Kotlin + Jetpack Compose rewrite. The
public API surface deliberately keeps the legacy 3.x entry-point
shapes — `IGIManager.getInstance()` is still parameterless, the
`initialize(apiKey, sdkMode: String, subDomain, context, callback)`
overload still works with the same string-mode constants, and the
`IGIAnalyticsListener` interface kept the same set of methods.
Most call sites need only an import-package update + a small
`IGIManagerCallback` syntax tweak.

### Quick checklist

- [ ] Update Maven dependency: `com.github.Metabilia-io:igi_sdk_android:3.x.x` → `io.metabilia:igi_sdk:4.x.x`. **Repository changed too** — drop the `maven { url "https://maven.pkg.github.com/..." }` block and use `mavenCentral()` instead. The GitHub Personal Access Token is no longer needed.
- [ ] Remove `gpr.user` / `gpr.key` (or any GitHub PAT credentials) from `~/.gradle/gradle.properties` if they were only used to download the SDK — `4.x.x` doesn't need them. Safe to keep them if other dependencies still pull from GitHub Packages.
- [ ] Update Kotlin imports: `igi_sdk.*` → `com.igotitinc.sdk.*`. Specific sub-packages too: `igi_sdk.activities.IGIMainActivity` → `com.igotitinc.sdk.ui.mainTabs.IGIMainActivity`, `igi_sdk.fragments.IGIManagerCallback` → `com.igotitinc.sdk.IGIManagerCallback`, `igi_sdk.model.IGIAnalyticsListener` → `com.igotitinc.sdk.analytics.IGIAnalyticsListener`.
- [ ] Same path update in your `AndroidManifest.xml` for the `IGIMainActivity` declaration if you have one.
- [ ] Replace `IGIManagerCallback(function = { ... })` constructor calls with bare SAM lambdas: `IGIManagerCallback { ... }`. The error parameter type is now `Throwable?` instead of `Error?`.
- [ ] If you implement `IGIAnalyticsListener`, replace placeholder `p0`/`p1` parameter names with the typed names + drop the `?` from primitives (legacy was `String?`/`Double?`/`Int?`; 4.x.x is non-nullable). The `trackEvent` method's payload type changed from `Bundle?` to `Map<String, Any>`.
- [ ] If you use `IGIManager.getInstance().privacyStatus` (Java property access) or `IGI_PRIVACY_STATUS.IGI_PRIVACY_STATUS_OPT_IN` constants, switch to the `getPrivacyStatus()` / `setPrivacyStatus(IGIPrivacyStatus.OptIn)` method + enum form.
- [ ] If you use `IGIManager.getInstance().isIGIPayload(extras)` (took a Bundle), it was removed. Project the Bundle to `Map<String, String>` and call `shouldHandleRemoteMessage(map)` instead — see code snippet below.
- [ ] Bump your host's `compileSdk` / `targetSdk` to **36** and `minSdkVersion` to **26**.
- [ ] If your `app/build.gradle` doesn't already exclude `META-INF/versions/9/OSGI-INF/MANIFEST.MF`, add the `packaging { resources { excludes += [...] } }` block. okhttp 5 + jspecify 1 ship duplicate copies; AGP 8 won't merge them automatically.
- [ ] No Hilt-related changes — the SDK no longer requires `@HiltAndroidApp` on your `Application`. If your host uses Hilt for its own concerns, keep it; the SDK is independent.

### Source-level diffs

#### 1. Maven coordinate + repository

```diff
  // app/build.gradle
- implementation 'com.github.Metabilia-io:igi_sdk_android:3.4.2'
+ implementation 'io.metabilia:igi_sdk:4.x.x'
```

(Use the latest `4.x` published on Maven Central — see
**Install** above for the current version.)

```diff
  // Project-level build.gradle
  allprojects {
      repositories {
          google()
          mavenCentral()
-         maven {
-             url = uri("https://maven.pkg.github.com/Metabilia-io/igi_sdk_android")
-             credentials {
-                 username = project.findProperty('gpr.user') ?: System.getenv('GITHUB_ACTOR') ?: ''
-                 password = project.findProperty('gpr.key') ?: System.getenv('GITHUB_TOKEN') ?: ''
-             }
-         }
      }
  }
```

Three changes here:

- **groupId** moves from `com.github.Metabilia-io` (a JitPack-style
  coordinate that GitHub Packages also accepted) to `io.metabilia`
  (Sonatype-verified namespace owned by Metabilia, Inc.).
- **artifactId** moves from `igi_sdk_android` (legacy Java) to
  `igi_sdk` (canonical Kotlin).
- **Repository** moves from GitHub Packages (`maven.pkg.github.com`)
  to Maven Central (`mavenCentral()`). The GitHub Personal Access
  Token previously required for download is no longer needed.

The GitHub repo name `Metabilia-io/igi_sdk_android` stays the same —
only the published-artifact coordinate moves.

#### 2. Repository credentials (security)

Maven Central downloads are anonymous — there are no credentials to
configure on the consumer side. Drop the entire
`maven { url = ... credentials { ... } }` block from your project's
`build.gradle`. If you previously hardcoded a GitHub PAT in the
credentials block, rotate it via GitHub → Settings → Developer
Settings → Personal access tokens → Revoke, and remove the block in
the same commit.

#### 3. Imports

```diff
- import igi_sdk.activities.IGIMainActivity
- import igi_sdk.fragments.IGIManagerCallback
- import igi_sdk.model.IGIManager
- import igi_sdk.model.IGIAnalyticsListener
- import igi_sdk.model.IGIManager.IGI_PRIVACY_STATUS
+ import com.igotitinc.sdk.IGIManager
+ import com.igotitinc.sdk.IGIManagerCallback
+ import com.igotitinc.sdk.ui.mainTabs.IGIMainActivity
+ import com.igotitinc.sdk.analytics.IGIAnalyticsListener
+ import com.igotitinc.sdk.privacy.IGIPrivacyStatus
```

The legacy package was the root-level `igi_sdk` (no domain prefix
— unconventional for Android). The new package uses the standard
`com.igotitinc.sdk` root. Sub-packages also reorganized: model
types moved under `data.model`, UI surfaces under `ui.<feature>`,
privacy types under `privacy`. Your IDE's "organize imports" /
find-replace handles this in one pass per file.

#### 4. Initialization

The same five-arg signature continues to work. The only edit is
the `IGIManagerCallback` construction syntax + the error type:

```diff
  IGIManager.getInstance().initialize(
      apiKey,
      IGIManager.IGI_SDK_PRODUCTION_MODE,
      subDomain,
      this,
-     IGIManagerCallback(function = { _, error: Error? ->
-         if (error != null) Log.e("IGI", error.localizedMessage!!)
-     })
+     IGIManagerCallback { _, error ->
+         if (error != null) Log.e("IGI", error.localizedMessage ?: "unknown")
+     }
  )
```

`IGIManagerCallback` is now a Kotlin `fun interface`, so the
named-arg `function = { ... }` constructor call shape goes away in
favour of a bare SAM lambda. The error parameter type changed
from the legacy SDK's `Error` class to standard `Throwable?` —
existing `error.localizedMessage` access keeps working since
`Throwable` exposes that too. The `IGIManager.IGI_SDK_*_MODE`
string constants are preserved on `IGIManager`'s companion in
4.x specifically so legacy call sites compile unchanged. New
code can switch to the typed `IGIEnvironment.PRODUCTION` enum
(also accepted by an overload of `initialize`).

#### 5. `IGIAnalyticsListener`

The interface keeps the same set of methods (`trackPurchase`,
`trackBid`, `trackPromotion`, `trackAddPayment`,
`trackAddShipping`, `trackItemListSelection`, `trackItemSelection`,
`trackEvent`). Three signature-level changes:

```diff
  class AnalyticsManager : IGIAnalyticsListener {
-     override fun trackPurchase(
-         p0: String?, p1: String?, p2: String?, p3: String?,
-         p4: String?, p5: Double?, p6: Int?, p7: Double?, p8: String?,
-     ) { ... }
+     override fun trackPurchase(
+         transactionId: String,
+         userId: String,
+         itemId: String,
+         itemName: String,
+         itemCategory: String,
+         price: Double,
+         quantity: Int,
+         total: Double,
+         currencyCode: String,
+     ) { ... }
      // ...same shape change for trackBid / trackPromotion / etc.

-     override fun trackEvent(eventName: String?, attributes: Bundle?) { ... }
+     override fun trackEvent(eventName: String, attributes: Map<String, Any>) { ... }
  }
```

Three things changed:

1. **Typed parameter names.** Legacy showed `p0..p8` because the
   Java `.class` file lost parameter names; Kotlin sees the
   actual names now.
2. **Non-nullable types.** Every `String` / `Double` / `Int`
   argument is non-null in 4.x. The SDK guarantees these are
   populated before dispatching, so no defensive null-checks
   needed in the listener.
3. **`trackEvent` payload type.** `Bundle?` → `Map<String, Any>`.
   Convert to a Bundle inside the method if your provider needs
   one (Firebase Analytics does):
   ```kotlin
   val bundle = Bundle().apply {
       attributes.forEach { (k, v) ->
           when (v) {
               is String -> putString(k, v)
               is Int -> putInt(k, v)
               is Long -> putLong(k, v)
               is Double -> putDouble(k, v)
               is Boolean -> putBoolean(k, v)
           }
       }
   }
   ```

#### 6. Privacy status

Property → method, Java-style constants → typed Kotlin enum:

```diff
- val privacyStatus = IGIManager.getInstance().privacyStatus
- IGIManager.getInstance().privacyStatus =
-     IGI_PRIVACY_STATUS.IGI_PRIVACY_STATUS_OPT_IN
+ val privacyStatus = IGIManager.getInstance().getPrivacyStatus()
+ IGIManager.getInstance().setPrivacyStatus(IGIPrivacyStatus.OptIn)
```

`IGIPrivacyStatus` is a two-value enum (`OptIn` / `OptOut`)
matching iOS naming.

#### 7. Cold-start push handling: replacing `isIGIPayload(Bundle)`

> **Already on `IGISdk.shouldHandleRemoteMessage(data)`?**
> That static-form call shape is preserved in 4.x as
> `IGIManager.shouldHandleRemoteMessage(data)` (added in 4.0.2),
> so legacy 3.x call sites compile against 4.x with just a class
> rename:
>
> ```diff
> - IGISdk.shouldHandleRemoteMessage(data)
> + IGIManager.shouldHandleRemoteMessage(data)
> ```
>
> Java callers go through
> `IGIManager.Companion.shouldHandleRemoteMessage(data)`. If your
> 3.x integration is on `isIGIPayload(extras)` (`Bundle`-based),
> keep reading — the migration is below.

Legacy SDK exposed `IGIManager.getInstance().isIGIPayload(extras)`
which took a `Bundle` — partners called it from the activity that
caught the cold-start tap intent. The 4.x SDK exposes
`shouldHandleRemoteMessage(data: Map<String, String>?)` instead
(matches iOS `shouldHandleRemodeMessage`); the `Bundle` overload
is gone.

The simpler 4.x path: declare the
`<action android:name="IGI_PUSH_DEEPLINK" />` intent-filter
**directly on `IGIMainActivity`** in your manifest. `IGIMainActivity`
inspects its own intent extras in `onCreate` and calls
`shouldHandleRemoteMessage` / `handleRemoteMessage` internally — no
glue code needed in your host. See **Push notifications** above for
the canonical wiring.

If you still need a router activity (custom auth check, analytics,
etc.), update the legacy call site to project the Bundle to a Map
and use `shouldHandleRemoteMessage` first:

```diff
- if (IGIManager.getInstance().isIGIPayload(extras)) {
+ val data = extras.keySet()
+     .mapNotNull { key -> extras.getString(key)?.let { value -> key to value } }
+     .toMap()
+ if (IGIManager.getInstance().shouldHandleRemoteMessage(data)) {
      val i = Intent(this, IGIMainActivity::class.java)
      i.addFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP or Intent.FLAG_ACTIVITY_SINGLE_TOP)
      i.putExtras(extras)
      startActivity(i)
  }
```

#### 8. AndroidManifest.xml — IGIMainActivity path

If you declared a `<activity>` for `IGIMainActivity` in your
manifest (typical when using `tools:replace` to override the
SDK's default theme on this activity), update the
fully-qualified name:

```diff
  <activity
-     android:name="igi_sdk.activities.IGIMainActivity"
+     android:name="com.igotitinc.sdk.ui.mainTabs.IGIMainActivity"
      android:label="Metabilia"
      android:theme="@style/AppTheme"
      tools:replace="android:theme"
      android:launchMode="singleTask"
      android:screenOrientation="portrait" />
```

#### 9. `app/build.gradle` packaging exclude

Required for hosts on AGP 8.x — the new SDK's transitive deps
(okhttp 5 + jspecify 1) ship duplicate
`META-INF/versions/9/OSGI-INF/MANIFEST.MF` files that AGP refuses
to merge automatically:

```diff
  android {
      // ...

+     packaging {
+         resources {
+             excludes += [
+                 "META-INF/versions/9/OSGI-INF/MANIFEST.MF",
+             ]
+         }
+     }
  }
```

### Validation reference

A complete worked migration from a real 3.x integration is in
[`IGISampleApp_android/`](./IGISampleApp_android/) — sample app
shipped alongside the SDK in this repo, consuming
`io.metabilia:igi_sdk:4.1.0` via Maven Central (the same way
partner hosts integrate). Files modified —
`IGISampleApplication.kt`, `MainActivity.kt`, `MainFragment.kt`,
`AnalyticsManager.kt`, `MyFirebaseMessagingService.kt`,
`AndroidManifest.xml` — plus the `packaging { ... }` block + the
`io.metabilia:igi_sdk` dependency line in `app/build.gradle` and
the `mavenCentral()`-only repo block in the root `build.gradle`.
Cover every change in this guide.

## Reporting issues

For SDK-level bugs / feature requests, file an issue on
`Metabilia-io/igi_sdk_android`. For credentials, environment
access, or API-key provisioning, contact Metabilia ops directly.
