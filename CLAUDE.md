# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Current state

The repository has no code yet, only `README.md` (title only). There is no Gradle project, so no build, lint or test command works until one is created. Update this file when that happens.

## What is being built

An Android app, written in **Java** in Android Studio, to exchange business cards over NFC. Received cards are stored in an on-device SQL database so they can be looked up later. The user writes in Spanish and is using the project to learn NFC and SQL on Android.

## Proposed design (not yet confirmed by the user)

Researched guide with sources and sample Java code: https://claude.ai/artifact/DmA99h5UFLpz8SwKQosepS (a Claude Doc, private to the user; read it with the Claude Docs tools, not a web fetch). The sample code was compiled and unit-tested in a throwaway project, but never run on real phones.

- **Phone-to-phone exchange:** one phone emulates a card (`HostApduService`, HCE) and the other reads it (`enableReaderMode` + `IsoDep`). Android Beam was removed in Android 14; do not use `setNdefPushMessage`.
- **Two separate screens, share and receive:** reader mode disables card emulation on that phone, so one phone cannot do both at once.
- **The HCE service must not query the database:** `processCommandApdu` runs on the main thread, where Room blocks access. The share screen loads the card, hands the bytes to the service, and clears them in `onPause`, so a card is only served while that screen is visible.
- **APDU protocol and vCard code stay free of Android classes,** so a full exchange can be simulated in a local JUnit test.
- **Card format:** vCard 4.0 text (`text/vcard`), no photo; keep it under about 1 KB.
- **Storage:** Room **2.x** (2.8.5) with `annotationProcessor`. Room 3 (`androidx.room3`) requires KSP and the Kotlin compiler and disallows blocking DAO methods. Current official Room docs show Room 3, so their samples do not apply directly.
- **NFC intents on SDK 37:** an activity that receives them must require `android.permission.DISPATCH_NFC_MESSAGE`. Use a dedicated activity, not the launcher one.

## Toolchain on this machine

- The sample was built with AGP 9.4.1, Gradle 9.6.0, `compileSdk` 37, build tools 36.0.0 and `minSdk` 24.
- The system `java` is JDK 11, too old for Gradle 9. For command-line builds use Android Studio's JDK:
  `export JAVA_HOME=/home/salmon/android-studio-quail4-linux/android-studio/jbr`

Once the project is created with an `app` module and the Gradle wrapper:

```bash
./gradlew assembleDebug        # build
./gradlew lintDebug            # lint
./gradlew testDebugUnitTest    # local unit tests
./gradlew testDebugUnitTest --tests "com.example.SomeTest.someMethod"   # single test
```

NFC exchange itself can only be verified with two physical NFC phones, the sharing one with HCE support.
