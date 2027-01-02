# Optional keyboard add-on

This companion APK supplies physical keyboard capture on Android 10?16. PocketNT itself does not declare an accessibility service. The companion is optional; mouse capture and Android 17 native keyboard capture do not depend on it.

The initial integration is based on the official **v0.6.3** tag (`687ea46f`). Upstream main was also fetched and inspected, but already advertises the unreleased 0.6.5; this branch deliberately uses the latest published release as its base. The improvements accepted from PR #1210 are kept as upstream implemented them.

## Install and use

1. Install the compatible PocketNT build first. An unmodified official APK has no add-on IPC receiver and cannot use this companion.
2. Install `PocketNT-keyboard-addon.apk`. Both APKs must be signed with the same certificate. A separately signed companion cannot attach to an official PocketNT build.
3. Open **PocketNT Keyboard Add-on**, read the explanation, and open Accessibility settings. Enable its keyboard service yourself. No setting is enabled programmatically.
4. PocketNT?s menu includes **Capture keyboard (requires add-on)**. Open it for installation instructions, a link to the compatible installed add-on, and a saved capture on/off setting. Turning this setting off disconnects the companion on both phone and external Windows views.
5. Return to a Windows screen in PocketNT. Physical keyboard keys, including Win and Alt+Tab, are routed through PocketNT?s existing Windows key translation. Held keys repeat.
6. Open the PocketNT menu or switch to another app to use Android shortcuts. To stop capture entirely, use **Disable keyboard capture** in the add-on or disable its service in Accessibility settings. Uninstalling the add-on leaves PocketNT usable.

Android/OEM security policy may restrict installation or activation of the add-on. Separating it does not guarantee acceptance by Play Protect. The main APK contains neither the accessibility service nor an accessibility-service binding permission.

The add-on currently has English and Simplified Chinese UI; other locales fall back to English. The main-app capture menu and explanation cover all 25 supported locales; these added translations have not been reviewed by native speakers.

## Build

The main application is built using the normal repository instructions. Build the add-on separately with Python 3, an Android SDK (platform 36 or newer) and a JDK 17 or newer:

```sh
export ANDROID_HOME=/path/to/android-sdk
export JAVA_HOME=/path/to/jdk
export POCKETNT_KEYSTORE=/path/to/the-same-keystore-used-for-pocketnt
export POCKETNT_KS_PASS=your-keystore-password
python3 scripts/build_keyboard_addon.py
```

`POCKETNT_KEY_ALIAS` may select a key. The output is `build-keyboard-addon/PocketNT-keyboard-addon.apk`. The script compiles Java and resources, produces DEX, aligns and signs the APK, and verifies the signature. It does not build or install PocketNT, access a phone, or generate a signing key.

## IPC and lifecycle

- The bridge is an explicit bound service in `com.pocketnt.keyboard`. A signature permission defined by the main APK gates binding; the bridge additionally checks that the caller UID belongs to `com.pocketnt.app`.
- PocketNT checks the add-on signature before binding, and validates its UID on every callback. No input broadcast, socket, exported input receiver in the main APK, or network permission is used.
- Binder interface `com.pocketnt.keyboard.v1`: bridge transaction 1 registers a callback binder; callback transaction 1 carries a parcelled `KeyEvent` and returns whether it was accepted; callback transaction 2 releases keys. Callback work is dispatched to the UI thread with a bounded 100 ms wait. Timed-out queued work is cancelled.
- Only attached, visible Windows views with window focus accept events. The phone view also checks that its menu is closed and its Windows link exists. Android 17 does not bind the companion.
- Input device filtering permits only real alphabetic keyboards. Repeats use Android?s configured key repeat timeout and delay. A consumed press retains ownership of its eventual key-up even after capture ends, so Android does not receive an orphan release.
- Focus loss, menu opening, view detachment, binder disconnection, service interruption and disablement release held guest keys and cancel repeats. No screen content is requested and no keys are logged or persisted.

## Verification

Host-side regression checks, without an Android emulator:

```sh
python3 tests/android/test_keyboard_addon.py
```

These compile the actual `KeyboardService.java` against minimal host stubs with a deterministic repeat scheduler. They check repeat timing, key-up cancellation, modifier behavior, reset/disconnect cleanup, device filtering and the Android 17 guard. They also check the APK manifest isolation. They do not simulate Android?s accessibility policy or Binder security enforcement.

On a physical phone, after the owner manually enables the service:

- Hold a letter in Notepad for over one second, then release it. Text must repeat and immediately stop.
- Try Win and Alt+Tab in the focused Windows view, then open the PocketNT menu and switch apps. Capture must apply only to Windows.
- Hold a key while changing focus or disconnecting the add-on. Return to Windows and check for stuck keys or continuing repeats.
- Disable and re-enable the service, and reconnect a physical keyboard.
- Confirm that a differently signed add-on cannot bind and that other applications cannot register an input receiver.
- Repeat with an external Windows display when available. Check that Android 17 continues to use native capture.

The development APK pair was built with the upstream-supported x64 driver fallback because ARM64EC tools were unavailable. No new device runtime tests have been run; the owner will perform those. Native policy behavior, external display behavior, and actual disconnect/reconnect integration remain unverified on a phone.
