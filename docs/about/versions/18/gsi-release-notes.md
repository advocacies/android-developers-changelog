---
title: Android 18 GSI binaries and release notes  |  Android Developers
url: https://developer.android.com/about/versions/18/gsi-release-notes
source: html-scrape
---

* [Android Developers](https://developer.android.com/)
* [Essentials](https://developer.android.com/get-started)
* [Releases](https://developer.android.com/about/versions)

# Android 18 GSI binaries and release notes Stay organized with collections Save and categorize content based on your preferences.



Android [Generic System Image (GSI)](/topic/generic-system-image) binaries are available to developers for
app testing and validation purposes on [supported Treble-compliant devices](/topic/generic-system-image#device-compliance).
Developers can use these images to address any compatibility issues with Android
18 as well as discover and report OS and framework issues until Android 18 is
officially released.

GSI binaries for Android 18 are built from the same AOSP and GMS sources as the
[corresponding Google Pixel builds](/about/versions/18/download). These binaries contain the same API and
SDK, have a similar CTS result, and have been validated on the following Pixel
devices:

* Pixel 7
* Pixel 7 Pro
* Pixel 7a
* Pixel Tablet
* Pixel Fold
* Pixel 8
* Pixel 8 Pro
* Pixel 8a
* Pixel 9
* Pixel 9 Pro
* Pixel 9 Pro XL
* Pixel 9 Pro Fold
* Pixel 9a
* Pixel 10
* Pixel 10 Pro
* Pixel 10 Pro XL
* Pixel 10 Pro Fold
* Pixel 10a
* Pixel 11
* Pixel 11 Pro
* Pixel 11 Pro XL
* Pixel 11 Pro Fold

See the [GSI documentation](/topic/generic-system-image) for device requirements, flashing instructions,
and more information on choosing the right image type for your device.

**Note:** [**File GSI bugs**](https://issuetracker.google.com/issues/new?component=1109161&template=1620756) for any system-related issues you encounter. Make
sure to attach a full bug report and **clearly indicate that you are using a GSI
build** in your bug description to help the Android team find your issues and
address them more quickly. For app-related issues found when using a GSI, we
recommend reproducing the issue on a Pixel device before contacting the app
developer directly.

## General advisories

GSI binaries offer core OS and framework capabilities that are common to all
Android 18 beta builds, but they might be missing specific capabilities as
listed and are not intended for general use.

Before you start using a GSI, review the following general advisories:

* GSI binaries are an experimental tool intended only for use by developers
  who want early access to test and validate their apps.
* Using a GSI might void the warranty for your device, erase all data on your
  device, and might make parts of your device unusable.
* Using a GSI requires a bootloader-unlocked, Treble-compliant device that
  originally launched with Android 9 (API level 28) or higher.
* Apps embedded in GSIs are for evaluation usage; some apps might not function
  as expected.
* GSI releases aren't [Compatibility Test Suite (CTS)](https://source.android.com/compatibility/cts/)-approved. Apps that
  depend on CTS-approved builds might not work normally.

## Install with Android Flash Tool

**Android Flash Tool** lets you securely flash a system image
to your supported Pixel device. Android Flash Tool works with any Web browser
that supports WebUSB, such as Chrome or Edge 79+.

Android Flash Tool guides you step-by-step through the process of flashing your
device—there's no need to have tools installed—but you do need to unlock your
device and [enable USB Debugging in Developer options](/studio/debug/dev-options#enable). For
complete instructions, see the [Android Flash Tool
documentation](https://source.android.com/setup/contribute/flash).

Connect your device over USB, then, depending on the type of system image you
want to flash, navigate to Android Flash Tool using one of the following links
and follow the onscreen guidance:

* **ARM64 GSI with GMS**: <https://flash.android.com/preview/daifuku-beta1-gsi-gms>
* **ARM64 GSI**: <https://flash.android.com/preview/daifuku-beta1-gsi>

## Known issues

Android 18 GSI binaries have the following GSI-specific known issues that might
occur with some devices and builds:

* **Power Cycle**: Rebooting GSI might fail on some devices. To work around
  it, reboot the device into recovery mode, erase user data, perform a factory
  reset, and then reboot the device.
* **System partition size**: GSI + GMS file size (images named
  `_gsi\_gms\_arm64-*_`) might be bigger than the default dynamic system
  partition size on your device. To work around this issue, you can delete
  some non-essential dynamic partitions, such as the product partition, and
  flash the GSI again. For more information, see the [flashing GSIs
  documentation](https://source.android.com/setup/build/gsi#flashing-gsis).

## Downloads

```
Date: December 3, 2026
Build: DP21.261120.006
Security patch level: November 2026
Google Play Services: 26.41.31
```

| Type | Download Link and SHA-256 Checksum |
| --- | --- |
| ARM64+GMS | gsi\_gms\_arm64-exp-DP21.261120.006-17058340-09c1e9a4.zip  `09c1e9a4de7296a8521619a397412eb54f6625e4b562bd3b0218f6259ce52cf1` |
| ARM64 | aosp\_arm64-exp-DP21.261120.006-17058340-99bc845a.zip  `99bc845a703ec20671bf2281b60d9b7197eb87d30f045ea7312cb2fc7c069ff1` |
| x86\_64+GMS | gsi\_gms\_x86\_64-exp-DP21.261120.006-17058340-3fcd41d8.zip  `3fcd41d834feae4341f53c7372f2e3421da59de416d96c72791c401e59f5f279` |
| x86\_64 | aosp\_x86\_64-exp-DP21.261120.006-17058340-ab9d2830.zip  `ab9d283059d19c790dd12ed158c80945cc7b98283ea3da55933c1c818a226b13` |