# Prior Art — NFC Brick & Android App Blocking

Survey of existing products and open-source projects relevant to focus-brick.  
**Last updated:** 2026-05-30

## Why this matters

The core loop — **tap NFC tag → block apps → tap again to unblock** — already exists on Android as free, open-source software. Building from scratch without reviewing prior art would mostly duplicate [TapBlok](https://github.com/cajdata/TapBlok) or [nfcGuard](https://github.com/Andebugulin/nfcGuard).

Our original differentiator was **Device Owner** blocking (`setPackagesSuspended`), which is stronger than overlay-based blockers but carries **lockout risk** if implementation bugs suspend the wrong packages (launcher, dialer, settings, or focus-brick itself).

## Commercial reference

| Product | Platform | Hardware | Blocking | Price |
|---------|----------|----------|----------|-------|
| [Brick](https://getbrick.com/) | Android 12+, iOS 17+ | Custom NFC enclosure (~$59) | Proprietary app; strict mode | One-time |
| Unpluq, Blok, Opal, etc. | Mostly iOS | Various | Software timers / hardware | Paid |

Brick does not publish chip specs or source. Functionally it is a passive NFC tag in a magnetic enclosure plus a companion app.

## Open source — NFC + physical unlock (Android)

These match our product shape most closely.

### TapBlok

- **Repo:** [cajdata/TapBlok](https://github.com/cajdata/TapBlok) (~25 stars)
- **License:** Apache-2.0
- **Status:** Active (releases through 2026)
- **Blocking:** `UsageStatsManager` poll (1s) + full-screen `BlockingActivity` overlay
- **NFC:** Writes NDEF token in-app; NTAG213+; QR fallback
- **Also:** Boot persistence, break system, no cloud/telemetry
- **Critical apps:** Permanently excludes dialer, settings, launcher

**Relevance:** Closest complete Android OSS Brick clone. Best candidate to **use, fork, or learn from**.

### nfcGuard

- **Repo:** [Andebugulin/nfcGuard](https://github.com/Andebugulin/nfcGuard) (~18 stars)
- **Status:** On [Google Play](https://play.google.com/store/apps/details?id=com.andebugulin.nfcguard); actively maintained
- **Blocking:** UsageStats + Accessibility fallback (Pixel/Samsung quirk handling)
- **NFC:** Multi-tag per mode; per-tag unlock duration; schedules; block-list or allow-list modes
- **Also:** Wrong-tag feedback, battery optimization guidance

**Relevance:** More feature-rich than TapBlok on modes/scheduling. Same weak blocking tier.

### the-boxx

- **Repo:** [the-boxx/the-boxx](https://github.com/the-boxx/the-boxx) (~3 stars)
- **License:** GPL-3.0
- **Status:** Early WIP (v0.1.0, 2026)
- **Notes:** Explicitly inspired by Brick, Foqos, Broke; first "real" Android app by author

**Relevance:** Another data point; not mature enough to adopt today.

### FoqosAndroid

- **Repo:** [KatyBlumer/FoqosAndroid](https://github.com/KatyBlumer/FoqosAndroid)
- **Status:** Community port of iOS Foqos
- **Stack:** Kotlin, Compose, Room, UsageStats, NFC, ML Kit QR
- **Notes:** Documents Android blocking as weaker than iOS Screen Time APIs

**Relevance:** Useful architecture reference; not the primary Android option.

## Open source — NFC + physical unlock (iOS)

Not our v1 platform, but same UX patterns and enclosure ideas.

| Project | Stars | Notes |
|---------|-------|-------|
| [awaseem/foqos](https://github.com/awaseem/foqos) | ~530 | Main OSS Brick alternative; Screen Time APIs |
| [OzTamir/broke](https://github.com/OzTamir/broke) | ~159 | Apache-2.0; [3D-printable tag holder on Printables](https://www.printables.com/model/983618-broke-tag-nfc-tag-cover-with-keychain-and-magnet-h) |

## Open source — strong blocking without NFC brick flow

These use **Device Owner** but do not implement tap-to-brick.

| Project | Approach | NFC session toggle |
|---------|----------|-------------------|
| [Destination](https://github.com/creativeidiot123/destination) | DO + `setPackagesSuspended`; Compose; Room | No |
| [SafeHaven](https://github.com/sowrhoop/SafeHaven) | Headless DO whitelist daemon; self-healing | No |
| [OwnDroid](https://github.com/BinTianqi/AndroidOwner) | General DO management via Intent API | No |

**Gap in OSS:** No project found that combines **Device Owner suspension** with **NFC physical session toggle**. That was focus-brick's planned niche — but it may not be worth the lockout risk (see below).

## Blocking approach comparison

| Tier | Mechanism | Strength | Setup | Lockout risk |
|------|-----------|----------|-------|--------------|
| **Overlay** | UsageStats + full-screen block | Medium — impulsive bypass possible | Permissions only | Low |
| **Accessibility** | Launch intercept + home redirect | Medium — user can disable service | Accessibility grant | Low |
| **Device Owner** | OS-level package suspend | High — app cannot launch | ADB provisioning | **High** |

All existing NFC brick clones use **overlay** (TapBlok, nfcGuard). None use Device Owner.

## Device Owner lockout risk

Device Owner is powerful precisely because it is hard to undo from the device UI. That cuts both ways:

| Failure mode | Consequence | Recovery |
|--------------|-------------|----------|
| Suspend launcher / System UI | Cannot navigate phone | ADB `dpm remove-active-admin` or factory reset |
| Suspend Settings | Cannot disable blocking | ADB |
| Suspend focus-brick app | Cannot tap NFC to unbrick | ADB |
| Suspend dialer / SMS | Emergency calls blocked | ADB; potential safety issue |
| Bug during boot receiver | Blocked state persists across reboot | ADB before UI usable |
| Lost ADB access (USB debugging off) | No escape hatch | Factory reset |

**Mitigations if we pursue DO:**

- Never suspend packages outside an explicit user-selected block list
- Hard-code immutable allowlist: launcher, dialer, settings, focus-brick
- Run DO spikes only on a **dedicated test device** with USB debugging left on
- Document ADB recovery commands before any DO experiment
- Emergency unbrick in-app (NFC + limited counter) tested before relying on DO daily
- Treat DO as **optional strict tier**, not default MVP path, until safety is proven

Commercial Brick likely uses platform APIs (iOS Screen Time / Android equivalent) rather than consumer Device Owner — different threat model, similar UX.

## NFC hardware notes from prior art

| Source | Tag recommendation |
|--------|-------------------|
| TapBlok docs | NTAG213 minimum; author uses NTAG215 adhesive stickers |
| Broke blog | NTAG213; any iOS-compatible tag |
| Yahoo DIY Brick article | Generic Amazon NTAG213/215 packs (~$9/20) |

No prior-art project validates tag choice beyond "NTAG21x Type 2, UID or NDEF token." Enclosure/antenna size remains our hardware differentiator if we ship a physical brick.

## Decision matrix (where focus-brick could land)

| Path | Effort | Outcome |
|------|--------|---------|
| **A. Use TapBlok/nfcGuard as-is** | Minimal | Software done; optional 3D enclosure + NTAG215 |
| **B. Fork TapBlok (Apache-2.0)** | Medium | Rebrand, tweak UX, add modes/stats we want |
| **C. Overlay-first new app** | High | Full duplicate of existing OSS — hard to justify |
| **D. Fork + optional DO "strict mode"** | High | Best strength; highest lockout risk; needs test device |
| **E. Hardware-only project** | Low | Document enclosure STL; point to TapBlok for app |

## Recommended evaluation order

1. Install **TapBlok** or **nfcGuard** on daily phone + cheap NTAG215 sticker.
2. Use for several days: is overlay blocking good enough?
3. If yes → Path A or B; focus-brick scope shrinks to hardware/docs or a small fork.
4. If no → spike DO on **spare phone only**, with allowlist + ADB recovery doc, before any MVP commitment.

## Links

- [TapBlok](https://tapblok.com/) / [GitHub](https://github.com/cajdata/TapBlok)
- [nfcGuard Play Store](https://play.google.com/store/apps/details?id=com.andebugulin.nfcguard) / [GitHub](https://github.com/Andebugulin/nfcGuard)
- [Foqos (iOS)](https://github.com/awaseem/foqos)
- [Broke (iOS)](https://github.com/OzTamir/broke)
- [Destination (DO blocker)](https://github.com/creativeidiot123/destination)
