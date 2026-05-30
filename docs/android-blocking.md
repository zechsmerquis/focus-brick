# Android App Blocking — Options and Tradeoffs

Brick's value depends on blocking that users cannot casually bypass. On Android, the viable approaches differ sharply in strength and setup friction.

## Option comparison

| Approach | Strength | Setup | Play Store | Notes |
|----------|----------|-------|------------|-------|
| **Device Owner (DPC)** | Very high | ADB or QR provisioning | Not for general Play | Can suspend packages, block uninstall |
| **Device Admin (legacy)** | Medium | User enables in settings | Limited | Deprecated direction; weaker than DO |
| **Accessibility Service** | Medium | User enables accessibility | Possible with disclosure | Launch interception; user can disable |
| **UsageStats + overlay** | Low–medium | Usage access permission | Possible | Reactive; race on app open |
| **VPN / DNS filter** | Medium (network) | VPN permission | Possible | Blocks domains not apps; VPN off = bypass |
| **Digital Wellbeing API** | N/A | — | — | Not exposed to third parties like Brick |

## Device Owner — strict tier (not default MVP)

Device Owner best matches "can't just hit ignore limit," but **existing OSS Brick clones do not use it** — they use overlay blocking instead. See [prior-art.md](prior-art.md).

### Lockout risk

A bug that suspends the wrong package can brick the phone UI until recovery:

- Suspending **launcher**, **Settings**, or **focus-brick** itself prevents normal unbrick via NFC or in-app controls.
- Recovery requires **ADB** (`dpm remove-active-admin`, unsuspend packages) or **factory reset**.
- If USB debugging is off, factory reset may be the only option.

**Rules for any DO experiment:**

- Spare test device only — never daily driver until emergency unbrick is proven
- Immutable allowlist: launcher, dialer, settings, SMS, focus-brick — never in suspend list
- Document ADB recovery commands before provisioning
- Emergency unbrick flow tested before any real session

For most users, **overlay blocking** (TapBlok/nfcGuard approach) is the safer default.

### What Device Owner can do

- `setPackagesSuspended(packageNames, true)` — blocked apps cannot launch.
- Prevent uninstall of the focus-brick app.
- Restrict safe settings changes (varies by API level).
- Persist across reboots with boot receiver + foreground service.

### Provisioning requirements

- Device must have **no Google account** during provisioning (or use managed provisioning flow).
- Run via ADB:

```bash
adb shell dpm set-device-owner com.focusbrick.app/.admin.FocusBrickDeviceAdminReceiver
```

- For daily-driver phones with accounts, user may need a **dedicated "focus phone"** or factory-reset profile — document clearly.

### Implementation sketch

```kotlin
// Pseudocode — not yet in repo
val dpm = getSystemService(DevicePolicyManager::class.java)
val admin = ComponentName(this, FocusBrickDeviceAdminReceiver::class.java)

if (dpm.isDeviceOwnerApp(packageName)) {
    dpm.setPackagesSuspended(admin, blockedPackages, true)
}
```

When session ends:

```kotlin
dpm.setPackagesSuspended(admin, blockedPackages, false)
```

## Fallback: Accessibility "lite mode"

For users who refuse ADB provisioning:

1. User grants accessibility permission.
2. Service listens for window changes.
3. If foreground package ∈ block list → `performGlobalAction(GLOBAL_ACTION_HOME)` and show blocking overlay.

**Weaknesses:**

- User can disable accessibility in Settings.
- Quick settings / split screen edge cases.
- Some launchers behave differently.

Use as **explicit degraded mode** in settings, not the default story.

## Notifications

Blocking app launches does not always silence notifications.

Additional tactics while bricked:

- `NotificationListenerService` to cancel notifications from blocked packages.
- Or `DevicePolicyManager.setApplicationHidden` (DO) — hides app entirely.

Decision pending: hide apps vs. allow visible but non-launchable icons.

## Strict mode checklist

| Loophole | Device Owner | Accessibility |
|----------|--------------|---------------|
| Launch blocked app | Suspended | Intercept |
| Uninstall focus-brick | Blocked | Not blocked |
| Force-stop focus-brick | Harder | Easy |
| Disable service | N/A | Easy |
| Safe mode boot | Still blocked (partial) | Service off |
| Change block list | Lock UI while bricked | Lock UI while bricked |

## Test plans

### Spike 0 — Prior art evaluation (do first)

On your daily phone:

1. Install TapBlok or nfcGuard.
2. Grant Usage Access + overlay permissions.
3. Write/register an NTAG213/215 tag.
4. Run blocking sessions across several days.

**Pass criteria for "good enough":** Impulsive bypass is rare enough that DO lockout risk is not worth it.

### Spike B — Device Owner (spare phone only, conditional)

Prerequisites: overlay tier insufficient; dedicated test device; USB debugging enabled; ADB recovery doc written.

1. Create empty app with `DeviceAdminReceiver`.
2. Provision as device owner via ADB.
3. Suspend Chrome and one social app only (never launcher/settings/dialer).
4. Attempt launch — expect system block.
5. Reboot — confirm still suspended after boot receiver runs.
6. Unsuspend via in-app NFC flow — confirm normal launch.
7. Deliberately test ADB recovery path before ending spike.

**Pass criteria:** Blocked apps cannot launch; NFC unbrick works; ADB recovery verified; allowlist enforced in code.

## Android versions

Target **minSdk 31 (Android 12)** to align with Brick's stated Android 12+ support.

Test on **API 34–35** for current behavior changes in background restrictions.
