# وdani

An open-source Android companion for AirPods. Free software, no telemetry, no accounts, and
no pretence: every control says whether it works, and why not when it does not.

**Status: Phase 1, unverified.** The app builds and runs, reads the Bluetooth advertisement
layout we believe is correct, and marks every value it has not measured as unconfirmed. No
feature has been verified on real hardware yet.

## What works today

- Scanning for Apple proximity-pairing advertisements and decoding battery, charging, case
  lid and in-ear state. The decode is marked unconfirmed until a capture confirms it.
- A capability table of 63 features, loaded from `capability-matrix.json`, so every control
  in the app comes from data rather than from code.
- The Compatibility screen, which tests this phone for the control-channel API instead of
  trusting its version number.
- Demo mode, which shows an AirPods Pro 3 stand-in so the interface can be judged without
  hardware. It is labelled everywhere it appears.

## What does not work yet

- The control channel. Nothing writes a setting. On Android 10 to 16 the phone cannot even
  open the channel, and the app says so.
- Everything that needs the channel: noise control, gestures, hearing features, ringing a
  bud, device info.
- Notifications, widgets, Quick Settings tiles, the case-open popup, and the map.

## Build

```
./gradlew :app:assembleDebug
```

Requires JDK 17 or newer and an Android SDK with platform 37. `minSdk` is 29.

## Licence

GPL-3.0-or-later. Not affiliated with Apple. AirPods is a trademark of Apple Inc.
