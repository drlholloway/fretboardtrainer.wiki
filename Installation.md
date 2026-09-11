# Installation

Download the build for your platform from the [Releases page](https://github.com/drlholloway/fretboardtrainer/releases).

## Android

1. Download `fretboardtrainer-android-<version>.apk` on the phone and open it. Allow installs from the browser when asked.
2. Fretman appears in the launcher. There is nothing to configure; open it and pick your instrument in **Settings**.

Releases are signed with the same key, so a newer APK installs over the old one and keeps your progress. If you had a debug build from a development machine installed, uninstall it first.

## iOS

iOS builds ship through TestFlight and the App Store rather than the Releases page. Until the store listing is live, the way to run Fretman on an iPhone is to [build it from source](Building-from-Source) with Xcode.

## macOS

The macOS build is the development target, but it is a complete app and is attached to every release.

1. Unzip `fretboardtrainer-macos-<version>.zip` and drag `Fretman.app` to Applications.
2. The build is not notarized, so the first launch is refused. Open **System Settings → Privacy & Security**, scroll down and click **Open Anyway** (older macOS: right‑click the app and choose **Open**). This is a one‑time step.

It opens in a phone‑sized window. Widen the window past 840 points and the tab bar becomes a side rail.

## Upgrading

Progress and settings are kept on every platform. Android: open the new APK. macOS: replace `Fretman.app` in Applications.
