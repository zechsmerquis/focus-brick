# Research Brief — focus-brick

## Problem statement

Phone distraction is easy to bypass with software-only limits (Screen Time, Digital Wellbeing, app timers). Brick's insight is **physical separation**: the "key" to unblock is not on the phone.

We want to replicate that behavior on Android with hardware we own and software we can audit.

## Reference behavior (Brick)

1. **Modes** — Named presets (Deep work, Sleep, Study) each block a set of apps.
2. **Tap to brick** — NFC tap on physical device starts session; apps in the mode are blocked.
3. **Tap to unbrick** — Same device ends session.
4. **Strict mode** — Prevents uninstalling the app, changing block lists mid-session, or common bypasses.
5. **Emergency unbrick** — Limited escape hatches if hardware is lost.
6. **Cross-device** — One brick, many phones (NFC tag is not phone-specific).

## Constraints

| Constraint | Implication |
|------------|-------------|
| Android only (v1) | Can use Device Owner, Accessibility, UsageStats |
| Research phase | Prove blocking + NFC before UI polish |
| Self-hosted / local-first | No cloud dependency for core loop |
| Personal use | Device Owner via ADB setup is acceptable |
| Low hardware cost | NTAG NFC stickers or tags (~$1–5 each) |

## Core technical questions

### Q1: How do we block apps reliably on Android?

Candidates:

- **Device Owner (DO)** — Strongest; can use `DevicePolicyManager` lock task / app suspension. Requires provisioning (ADB or QR).
- **Accessibility Service** — Intercept app launches, show overlay / redirect home. Easier install, weaker against determined users.
- **UsageStats + overlay** — Detect foreground app, block with full-screen overlay. Moderate strength.

**Hypothesis:** Device Owner is the right v1 path for a Brick-like "no override" experience on a personal phone.

### Q2: How does the physical brick integrate?

- Brick contains a **passive NFC tag** (NDEF URI or custom payload).
- Phone reads tag ID + optional signed token.
- App treats tag as **session toggle**: if unbricked → brick; if bricked → unbrick only if same tag (or registered tag set).

**Hypothesis:** Tag UID + optional HMAC in NDEF is enough for v1; no powered hardware needed.

### Q3: What closes bypass loopholes?

| Loophole | Mitigation |
|----------|------------|
| Uninstall app | Device Owner prevents uninstall |
| Force-stop app | DO keeps app persistent; watchdog service |
| Safe mode | Document limitation; optional re-provision flow |
| Change block list mid-session | Lock settings UI while bricked |
| Use browser instead of app | Optional: block browsers or URL denylist |
| Second device | Out of scope v1 |

### Q4: Do we need a backend?

**v1: No.** Modes, tag registry, session state, and stats live on-device (Room/SQLite).

**v2 (optional):** Sync modes across devices, household admin, backup — FastAPI + SQLite if we add it later.

## Acceptance criteria (research complete)

Research is done when we can answer:

1. Which blocking API we will use and how users provision it.
2. Minimum NFC tag format and tap flow (sequence diagram).
3. Data model for modes, sessions, and tags.
4. Known Android limitations we accept vs. must solve.
5. Ordered MVP scope for first working demo.

## Open decisions (need your input later)

- [ ] Device Owner only vs. fallback "lite mode" for users who won't run ADB?
- [ ] Block **apps only** or also **notifications** from those apps while bricked?
- [ ] One global brick state vs. per-mode bricks (work brick at desk, sleep brick by bed)?
- [ ] 3D-printed enclosure vs. off-the-shelf box?

## Rejected paths (for now)

- **iOS v1** — MDM / Screen Time APIs too restrictive for indie blocking.
- **Custom ROM** — Too much friction for personal project.
- **Powered BLE beacon** — Adds battery/charging; NFC passive is enough.
- **Full cloud SaaS** — Conflicts with local-first goal.

## Recommended next action

Run two cheap spikes on a test Android phone:

1. **Blocking spike** — Provision Device Owner, suspend a target app, verify no launch.
2. **NFC spike** — Read NTAG UID, toggle a local "bricked" flag in a minimal Kotlin app.

If both pass, proceed to MVP app scaffold (Kotlin + Jetpack Compose + Room).
