# Architecture — focus-brick

## System overview

```mermaid
flowchart TB
    subgraph hardware [Physical Brick]
        NFC[NFC Tag NTAG]
        Enclosure[Enclosure / magnet mount]
    end

    subgraph phone [Android Phone]
        App[focus-brick App]
        Blocker[Blocking Engine]
        NFCReader[NFC Reader]
        DB[(Room / SQLite)]
    end

    User((User)) -->|tap phone on brick| NFC
    NFC -->|NDEF / UID| NFCReader
    NFCReader --> App
    App --> Blocker
    App --> DB
    Blocker -->|suspend / intercept| OS[Android OS]
    User -->|configure modes| App
```

## Components

### 1. Companion app (Android)

| Module | Responsibility |
|--------|----------------|
| **UI** | Modes editor, session status, strict mode toggle, emergency unbrick |
| **Session manager** | Start/stop brick sessions; enforce "no edit while bricked" |
| **Blocking engine** | Device Owner app suspension (primary) or Accessibility fallback |
| **NFC handler** | Foreground dispatch; validate tag; toggle session |
| **Persistence** | Modes, tags, session history, settings |

### 2. Physical brick (hardware)

Passive NFC tag embedded in a small enclosure. Optional magnet for fridge/desk mount.

- No firmware, no battery.
- Unique tag UID registered in app on first tap ("pair this brick").
- Multiple tags allowed (desk, car, bedside).

### 3. Backend (optional, post-MVP)

Not required for core loop. If added later:

- FastAPI + SQLite for household sync and backup.
- Phone remains authoritative for active session state.

## Session state machine

```mermaid
stateDiagram-v2
    [*] --> Unbricked
    Unbricked --> Bricked: NFC tap (registered tag)
    Bricked --> Unbricked: NFC tap (same or any registered tag)
    Bricked --> Unbricked: Emergency unbrick (limited)
    Bricked --> Bricked: Blocked app launch attempt
```

**Bricked state:**

- Selected mode's apps are blocked.
- Settings that weaken blocking are locked.
- Notifications from blocked apps may be suppressed (TBD).

**Unbricked state:**

- All apps normal.
- User can edit modes and tag registry.

## Data model (v1)

```
Mode
  id, name, icon, sort_order
  blocked_packages[]   // com.instagram.android, etc.

BrickTag
  id, uid_hex, label, registered_at

Session
  id, mode_id, started_at, ended_at, tag_id, end_reason  // nfc | emergency

Settings
  strict_mode, emergency_unbricks_remaining, provisioning_type
```

## NFC tap flow

1. User opens app (or app listens via foreground service during "ready to brick").
2. Phone taps NFC tag.
3. App reads UID (and optional NDEF `focusbrick://v1#<uid>`).
4. If **unbricked**: start session for active mode; enable blocking.
5. If **bricked**: end session only if policy allows (registered tag / same tag).
6. Haptic + visual confirmation.

## Blocking engine (revised 2026-05-30)

Prior art ([TapBlok](https://github.com/cajdata/TapBlok), [nfcGuard](https://github.com/Andebugulin/nfcGuard)) uses **UsageStats + overlay** as the default tier. Device Owner is an optional strict mode only if overlay proves insufficient — see [prior-art.md](prior-art.md) for lockout risk.

### Default path: overlay (matches prior art)

- Foreground service polls current app via `UsageStatsManager`.
- On blocked package → full-screen blocking activity.
- Critical system apps permanently excluded (launcher, dialer, settings).

### Strict tier: Device Owner (spare device / optional)

**Provisioning (one-time, test device recommended):**

```bash
# Example: set device owner via adb (no accounts on device)
adb shell dpm set-device-owner com.focusbrick.app/.DeviceAdminReceiver
```

**While bricked (strict tier):**

- `DevicePolicyManager.setPackagesSuspended()` for user-selected packages only.
- Immutable allowlist — never suspend launcher, dialer, settings, or focus-brick.
- Optional: lock task mode for ultra-strict demo (kiosk-like).
- Foreground service + boot receiver to restart if killed.
- Documented ADB recovery before any DO use.

**Fallback (Accessibility):**

- Accessibility service: on `TYPE_WINDOW_STATE_CHANGED`, if package in block list → go home + toast.
- Weaker but installable from Play sideload without ADB.

## Security model

| Threat | v1 response |
|--------|-------------|
| Forged NFC tag | UID whitelist; optional HMAC in NDEF for cloned-tag resistance |
| App uninstall | Device Owner blocks uninstall |
| Clear app data | DO + warn user; counts as emergency-level recovery |
| Lost brick | N emergency unbricks; then re-provision new tag |

We are not threat-modeling against a rooted device or determined attacker — same as commercial Brick.

## Tech stack (planned)

| Layer | Choice | Rationale |
|-------|--------|-----------|
| Mobile | Kotlin, Jetpack Compose, Room | Standard modern Android |
| DI | Hilt | Common Android default |
| Blocking | UsageStats + overlay (default); DevicePolicyManager optional strict tier | Matches prior art; DO only if needed |
| NFC | Android NFC API | Matches Brick interaction |
| Backend (later) | FastAPI, SQLite, uv | Matches your preferred stack |
| Monorepo tooling (later) | make | Unified dev commands |

## Non-goals (v1)

- iOS support
- Manufactured custom PCB
- Social / leaderboard features
- App store compliance for Play Store (sideload / F-Droid first; DO apps are restricted on Play)
