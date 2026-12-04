---
title: Release notes  |  Android Developers
url: https://developer.android.com/about/versions/18/release-notes
source: html-scrape
---

* [Android Developers](https://developer.android.com/)
* [Essentials](https://developer.android.com/get-started)
* [Releases](https://developer.android.com/about/versions)

# Release notes Stay organized with collections Save and categorize content based on your preferences.



### Beta 1

|  |  |
| --- | --- |
| **Release date** | December 3, 2026 |
| **Builds** | DP21.261120.006 |
| **Emulator support** | x86 (64-bit), ARM (v8-A) |
| **Security patch level** | 2026-11-05 |
| **Google Play services** | 26.41.31 |

## Android 18 Beta 1 (December 2026)

[Android 18 Beta 1](/blog/posts/the-first-beta-of-android-18) is available with features and system
changes to try with your apps. This release is suitable for development,
testing, and general use. However, Android 18 is still in active
development, so the Android system and apps running on it *might not always work
as expected*.

Android 18 (API level 38) is an annual major
SDK release that includes planned behavior changes. In some cases, these changes
can affect apps until they're updated to support Android 18, so you
might see impacts ranging from minor issues to more significant limitations. In
general, most apps work as expected, as do most APIs and features.

The Android 18 Beta program is planned to run on a biweekly update
cadence in parallel with the conclusion of the Android 17 QPR3 Beta program. If
your device runs Android 17 QPR3 Beta and you want to receive the stable Android
17 QPR3 release without wiping data, don't install the Android 18 Beta
1 update. Instead, opt out on the
[Android Beta program](https://www.google.com/android/beta) site, ignore the downgrade OTA
update, and wait for the stable Android 17 QPR3
release. To report issues or share feedback on Beta 1, see
[Feedback and issues](/about/versions/18/feedback).

### What's new in Beta 1

Android 18 Beta 1 extends the platform's memory management foundation,
expands Android Runtime (ART) concurrency and verification improvements, adds
customization and format conversion capabilities to Photo Picker, introduces
AppSearch and system I/O APIs, and strengthens privacy and adaptive UI support.

#### Memory and performance

* **Soft memory limits for background services**: Android 18 rolls
  out per-process soft memory limits in stages across Beta builds when an app
  process runs a background service with no visible UI. Limits are scaled by
  service role and device RAM. Crossing a soft limit doesn't terminate an app
  on its own; instead, the kernel evicts cold file-backed pages from RAM and
  compresses idle private heap pages into swap (zRAM).
  + **Covered roles**: Applies to most [foreground service types](/develop/background-work/services/fgs/service-types)
    (such as [`dataSync`](/reference/android/content/pm/ServiceInfo#FOREGROUND_SERVICE_TYPE_DATA_SYNC),
    [`mediaPlayback`](/reference/android/content/pm/ServiceInfo#FOREGROUND_SERVICE_TYPE_MEDIA_PLAYBACK), [`location`](/reference/android/content/pm/ServiceInfo#FOREGROUND_SERVICE_TYPE_LOCATION),
    [`connectedDevice`](/reference/android/content/pm/ServiceInfo#FOREGROUND_SERVICE_TYPE_CONNECTED_DEVICE), and
    [`specialUse`](/reference/android/content/pm/ServiceInfo#FOREGROUND_SERVICE_TYPE_SPECIAL_USE)) and persistent system-bound services
    such as [`NotificationListenerService`](/reference/android/service/notification/NotificationListenerService).
    When a process holds multiple active roles, the most generous limit
    applies.
  + **Exemptions**: Processes displaying visible UI (including split-screen
    and Picture-in-Picture), along with real-time capture and communication
    service types ([`camera`](/reference/android/content/pm/ServiceInfo#FOREGROUND_SERVICE_TYPE_CAMERA), [`microphone`](/reference/android/content/pm/ServiceInfo#FOREGROUND_SERVICE_TYPE_MICROPHONE),
    and [`phoneCall`](/reference/android/content/pm/ServiceInfo#FOREGROUND_SERVICE_TYPE_PHONE_CALL)), remain exempt.
  + **Developer actions**: If your background service experiences memory
    pressure, [decode bitmaps](/topic/performance/memory/guide/bitmaps) to display sizes,
    [release hidden UI caches](/topic/performance/memory/manage-app-memory#release) in
    [`Activity.onStop`](/reference/android/app/Activity#onStop())
    ([`TRIM_MEMORY_UI_HIDDEN`](/reference/android/content/ComponentCallbacks2#TRIM_MEMORY_UI_HIDDEN) isn't dispatched while
    an active foreground or system-bound service keeps your process
    running), and call [`Service.stopSelf`](/reference/android/app/Service#stopSelf()) when
    background work finishes. Move large downloads to
    [`WorkManager`](/develop/background-work/background-tasks/persistent) or
    [user-initiated data transfer jobs](/develop/background-work/background-tasks/uidt), and consider isolating
    long-lived UI-free services in a
    [lightweight worker process](/topic/performance/memory/guide/process-splitting).
  + **Testing and related tools**: Inspect active limits with
    `adb shell am memory-limiter status` and
    `adb shell dumpsys meminfo PACKAGE_NAME`, or test deterministically with
    `adb shell am memory-limiter manual -p PID SIZE_MB`. These soft limits
    build on [App Memory Budgets](/topic/performance/memory/app-memory-budgets)
    ([`MemoryBudgetManager`](/reference/android/app/MemoryBudgetManager) and
    [`PackageManager.getMemoryBudgets`](/reference/android/content/pm/PackageManager#getMemoryBudgets(android.content.pm.ApplicationInfo))),
    [`ApplicationExitInfo`](/reference/android/app/ApplicationExitInfo) reasons
    ([`REASON_MEMORY_LIMITER`](/reference/android/app/ApplicationExitInfo#REASON_MEMORY_LIMITER),
    [`REASON_ANOMALY`](/reference/android/app/ApplicationExitInfo#REASON_ANOMALY), and
    [`getAnrInfo`](/reference/android/app/ApplicationExitInfo#getAnrInfo())), [`ProfilingManager`](/topic/performance/tracing/profiling-manager/overview)
    triggers ([`TRIGGER_TYPE_OOM`](/reference/android/os/ProfilingTrigger#TRIGGER_TYPE_OOM) and
    [`TRIGGER_TYPE_ANOMALY`](/reference/android/os/ProfilingTrigger#TRIGGER_TYPE_ANOMALY)), Jetpack
    [`MemorySnapshot`](/reference/kotlin/androidx/core/os/MemorySnapshot), and in-process memory-safe software
    audio decoders
    ([`MediaCodecInfo.SECURITY_MODEL_MEMORY_SAFE`](/reference/android/media/MediaCodecInfo#SECURITY_MODEL_MEMORY_SAFE)).
    For more information, see
    [Elevated process memory limits](/about/versions/18/features-and-changes#elevated-process-memory-limits) and
    [App memory budgets](/about/versions/18/features-and-changes#app-memory-budgets).
* **Time-based garbage collection triggering by default in ART**: ART enables
  time-based garbage collection triggering by default on Android 18,
  adapting concurrent GC cadence to both allocation rate and elapsed time
  since the previous collection, including reclaiming unused heap memory once
  an app becomes idle. No code changes are required, but keep two behaviors in
  mind when profiling:
  + Avoid manual idle [`System.gc`](/reference/java/lang/System#gc()) calls, because ART's
    time-based collector automatically reclaims unreachable allocations at
    lower CPU overhead.
  + Don't use [`Runtime.totalMemory`](/reference/java/lang/Runtime#totalMemory()) to predict GC
    timing. It reports the heap growth limit, while live allocation
    footprint is reflected by `totalMemory() - freeMemory()`
    ([`Runtime.freeMemory`](/reference/java/lang/Runtime#freeMemory())) and `Heap Alloc` in
    `dumpsys meminfo`.

#### Core runtime and app compatibility

* **Lock-free `MessageQueue` for all apps**: The legacy monitor-locked
  implementation is removed so [`android.os.MessageQueue`](/reference/android/os/MessageQueue) runs
  lock-free for every app regardless of `targetSdkVersion`, alongside
  fast-path consumer and wakeup optimizations. Apps targeting API level 36 or
  lower and SDKs that use unsupported reflection to inspect private
  `MessageQueue` fields (such as `mMessages`) receive `null` on
  Android 18. Migrate custom main-thread watchdogs and frame monitors
  to public [`Looper`](/reference/android/os/Looper) logging or
  [`ProfilingManager`](/topic/performance/tracing/profiling-manager/overview), and update UI testing libraries
  such as Espresso and Robolectric.
* **Sealed class verification in ART**: ART enforces OpenJDK 17 `sealed` class
  and interface restrictions at class-load time, and SDK JARs are built for
  Java language version 17. When loading a class or interface, ART verifies
  that a `sealed` class isn't also marked `final`, that any direct subclass or
  subinterface is listed in the supertype's permitted subclasses, that a
  sealed supertype is defined by the same [`ClassLoader`](/reference/java/lang/ClassLoader) as its
  permitted subtype, and that subtypes in a different package are declared
  `public`. Classes that fail these checks are rejected with a
  [`VerifyError`](/reference/java/lang/VerifyError). Recompile dependent modules together and
  verify tooling if your app dynamically loads DEX code, uses custom
  `ClassLoader` implementations, instruments bytecode, or generates subclasses
  of sealed types at runtime.
* **Disallowing synchronization on value-based classes**: ART no longer
  permits monitor synchronization (such as `synchronized` blocks) on instances
  of value-based classes for apps running on and targeting Android 18
  (API level 38) or higher. Replace value-based lock objects (such as
  `Integer` or `Boolean`) with instances of a non-value class such as
  `Object`. You can detect explicit synchronization attempts on a release APK
  by running `dex2oat` in an `adb shell` session and checking `adb logcat`.
  For more information, see [OpenJDK 25 APIs](/about/versions/18/features-and-changes#openjdk-25-apis-for-27q2).
* **Deprecation of dynamic permission tree APIs**:
  [`PackageManager.addPermission`](/reference/android/content/pm/PackageManager#addPermission(android.content.pm.PermissionInfo)),
  [`addPermissionAsync`](/reference/android/content/pm/PackageManager#addPermissionAsync(android.content.pm.PermissionInfo)), and
  [`removePermission`](/reference/android/content/pm/PackageManager#removePermission(java.lang.String)) are deprecated and slated to
  become no-ops in a future release. Declare permissions statically in
  `AndroidManifest.xml` instead.

#### Media and Photo Picker

* **Customizable navigation in the Embedded Photo Picker**: Added APIs in
  [`android.widget.photopicker`](/reference/kotlin/android/widget/photopicker/package-summary) give host apps finer control
  over [Embedded Photo Picker](/training/data-storage/shared/photo-picker/embedded) sessions:
  + **Programmatic and restricted tab navigation**: Use
    [`EmbeddedPhotoPickerFeatureInfo.Builder.setAllowedNavigationTabs`](/reference/kotlin/android/widget/photopicker/EmbeddedPhotoPickerFeatureInfo.Builder#setallowednavigationtabs)
    with [`NavigationTabConstants`](/reference/kotlin/android/widget/photopicker/NavigationTabConstants)
    ([`NAV_TAB_PHOTOS`](/reference/kotlin/android/widget/photopicker/NavigationTabConstants#nav_tab_photos),
    [`NAV_TAB_COLLECTIONS`](/reference/kotlin/android/widget/photopicker/NavigationTabConstants#nav_tab_collections), and
    [`NAV_TAB_SEARCH`](/reference/kotlin/android/widget/photopicker/NavigationTabConstants#nav_tab_search)) to control accessible tabs, navigate
    to an allowed tab with
    [`EmbeddedPhotoPickerSession.navigateTo`](/reference/kotlin/android/widget/photopicker/EmbeddedPhotoPickerSession#navigateto), and listen
    for completion in
    [`EmbeddedPhotoPickerClient.onNavigationCompleted`](/reference/kotlin/android/widget/photopicker/EmbeddedPhotoPickerClient#onnavigationcompleted).
  + **Expanded-mode bar visibility**: Control whether the navigation bar or
    search bar appears in expanded mode using
    [`setNavigationBarVisibleInExpandedMode`](/reference/kotlin/android/widget/photopicker/EmbeddedPhotoPickerUiCustomizationParams.Builder#setnavigationbarvisibleinexpandedmode) and
    [`setSearchBarVisibleInExpandedMode`](/reference/kotlin/android/widget/photopicker/EmbeddedPhotoPickerUiCustomizationParams.Builder#setsearchbarvisibleinexpandedmode) on
    [`EmbeddedPhotoPickerUiCustomizationParams.Builder`](/reference/kotlin/android/widget/photopicker/EmbeddedPhotoPickerUiCustomizationParams.Builder).
  + **Inline camera tile and search status callbacks**: Enable an inline
    camera button tile in the media grid with
    [`setCameraButtonEnabled`](/reference/kotlin/android/widget/photopicker/EmbeddedPhotoPickerFeatureInfo.Builder#setcamerabuttonenabled) to handle capture flows in
    [`onCameraButtonClicked`](/reference/kotlin/android/widget/photopicker/EmbeddedPhotoPickerClient#oncamerabuttonclicked), and opt into search
    availability updates with
    [`setSearchStatusEventsEnabled`](/reference/kotlin/android/widget/photopicker/EmbeddedPhotoPickerFeatureInfo.Builder#setsearchstatuseventsenabled) and
    [`onSearchStatusChanged`](/reference/kotlin/android/widget/photopicker/EmbeddedPhotoPickerClient#onsearchstatuschanged).
* **On-the-fly HEIF to JPEG conversion in Photo Picker**: When a user previews
  a HEIF or HEIC photo in [Photo Picker](/training/data-storage/shared/photo-picker), a
  **Use supported format** option in the preview menu converts selected images
  to JPEG on the fly in a temporary system cache without altering the original
  gallery items. Converted copies preserve key EXIF metadata (and location
  when shared) and return a standard JPEG URI with no code changes required.
  Because conversion is user-selected per photo and falls back to the original
  file if it times out, continue handling HEIF and HEIC inputs where
  supported.

#### On-device search and system I/O

* **AppSearch pre-quantized embedding vectors**: In
  [`android.app.appsearch`](/reference/kotlin/android/app/appsearch/package-summary),
  [`EmbeddingVector.QuantizedData`](/reference/kotlin/android/app/appsearch/EmbeddingVector.QuantizedData) and
  [`EmbeddingVector.getQuantizedData`](/reference/kotlin/android/app/appsearch/EmbeddingVector#getquantizeddata) let
  [AppSearch](/develop/ui/views/search/appsearch) apps index and retrieve pre-quantized
  byte-level embeddings alongside their [`scale`](/reference/kotlin/android/app/appsearch/EmbeddingVector.QuantizedData#getscale) and
  [`minValue`](/reference/kotlin/android/app/appsearch/EmbeddingVector.QuantizedData#getminvalue) parameters, reducing memory and IPC overhead
  for on-device semantic search workloads.
* **AppSearch multi-signer `PackageIdentifier`**: A
  [`PackageIdentifier(String, List<byte[]>)`](/reference/kotlin/android/app/appsearch/PackageIdentifier#PackageIdentifier(kotlin.String,%20kotlin.collections.MutableList)) constructor and
  [`getMultiSignerSha256Certificates`](/reference/kotlin/android/app/appsearch/PackageIdentifier#getmultisignersha256certificates) let you grant
  schema visibility to apps simultaneously signed by multiple active
  certificates under AND-logic, such as multi-certificate Progressive Web Apps
  (PWAs).
* **File access hints with `Os.posix_fadvise`**: Android 18 exposes
  [`Os.posix_fadvise`](/reference/kotlin/android/system/Os#posix_fadvise) and [`OsConstants`](/reference/kotlin/android/system/OsConstants)
  ([`POSIX_FADV_NORMAL`](/reference/kotlin/android/system/OsConstants#posix_fadv_normal),
  [`POSIX_FADV_SEQUENTIAL`](/reference/kotlin/android/system/OsConstants#posix_fadv_sequential),
  [`POSIX_FADV_RANDOM`](/reference/kotlin/android/system/OsConstants#posix_fadv_random), [`POSIX_FADV_WILLNEED`](/reference/kotlin/android/system/OsConstants#posix_fadv_willneed),
  [`POSIX_FADV_DONTNEED`](/reference/kotlin/android/system/OsConstants#posix_fadv_dontneed), and
  [`POSIX_FADV_NOREUSE`](/reference/kotlin/android/system/OsConstants#posix_fadv_noreuse)) to managed code. Apps that manage
  large media files, databases, or on-device ML model weights can declare
  expected file access patterns and advise the kernel when pages are no longer
  needed without custom JNI wrappers.

#### Privacy and security

* **Restrict implicit URI grants**: Starting in Android 18, the
  system no longer automatically adds implicit URI grants for
  [`ACTION_SEND`](/reference/android/content/Intent#ACTION_SEND) and
  [`ACTION_SEND_MULTIPLE`](/reference/android/content/Intent#ACTION_SEND_MULTIPLE) intents (content URIs
  in [`EXTRA_STREAM`](/reference/android/content/Intent#EXTRA_STREAM)) or
  [`ACTION_IMAGE_CAPTURE`](/reference/android/provider/MediaStore#ACTION_IMAGE_CAPTURE) and related capture
  intents ([`EXTRA_OUTPUT`](/reference/android/provider/MediaStore#EXTRA_OUTPUT)) when the sending app
  targets Android 18 (API level 38) or higher. Beta 1 doesn't enforce
  the restriction yet. To find affected intents, turn on
  [`detectImplicitUriPermissionGrant`](/reference/android/os/StrictMode.VmPolicy.Builder#detectImplicitUriPermissionGrant()) in
  [`StrictMode`](/reference/android/os/StrictMode) (available since Android 17) or search Logcat for
  `Please set the grant explicitly in the app`. Add
  [`Intent.FLAG_GRANT_READ_URI_PERMISSION`](/reference/android/content/Intent#FLAG_GRANT_READ_URI_PERMISSION) to send intents
  and both `FLAG_GRANT_READ_URI_PERMISSION` and
  [`FLAG_GRANT_WRITE_URI_PERMISSION`](/reference/android/content/Intent#FLAG_GRANT_WRITE_URI_PERMISSION) to capture intents,
  and handle missing grants if your app receives these intents. For more
  information, see [Restrict implicit URI grants](/about/versions/18/features-and-changes#restrict-implicit-uri-grants).
* **Rust PNG codec in Skia**: Android's graphics stack uses a Rust PNG
  implementation in Skia in place of the previous C++ `libpng` library when
  decoding and encoding PNGs and PNG-embedded ICO files. This drop-in
  replacement preserves pixel and feature parity—including NinePatch assets,
  gainmaps, and HDR metadata—while hardening apps against memory-corruption
  vulnerabilities when rendering untrusted image data.

#### Adaptive UI, form factors, and system integration

* **Standardized default system font customization**: Device manufacturers can
  customize the default system typeface through a standardized platform
  mechanism so generic font families such as `sans-serif` dynamically map to
  the configured font across System UI and apps. Build flexible text layouts
  rather than hardcoding fixed container heights, strict line counts, or
  layout calculations tailored to Roboto glyph metrics.
* **Desktop windowing rotation continuity**: Rotating a device during a
  desktop windowing session (such as on a tablet or a phone connected to an
  external display) proportionally repositions freeform windows within visible
  bounds and preserves left and right tiled split layouts.
* **Hardware input keycodes**: The input framework adds mappings for new
  hardware keys, including the USB HID Contextual Assistance specification.
  Verify that custom hardware keyboard handlers handle newly introduced
  keycodes gracefully.
* **Manage Health Connect permissions in-app**: Apps can launch
  [`HealthConnectManager.ACTION_SHOW_HEALTH_PERMISSIONS`](/reference/kotlin/android/health/connect/HealthConnectManager#action_show_health_permissions)
  (optionally passing [`Intent.EXTRA_PACKAGE_NAME`](/reference/android/content/Intent#EXTRA_PACKAGE_NAME)) to
  send users to the Health Connect permission settings page. When
  `EXTRA_PACKAGE_NAME` is provided for an app that already has at least one
  granted health permission, it navigates directly to that app's permission
  screen; otherwise, it opens the **Connected apps** list.
* **On-device Web App Installer enabled by default**: The system Web App
  Installer service is enabled by default (removing the previous Developer
  options toggle), letting browsers package and install Progressive Web Apps
  as standalone Trusted Web Activities on the device.

### Known issues in Beta 1

* App builds will fail against the beta 38 SDK with build tools 38.0.0 rc1. The workaround is to use an older version of the build tools (such as 37.0.2).
* The Microsoft Teams onboarding flow is currently broken. The welcome screen freezes after tapping "Get started".