# Roadmap

Phased delivery from research to daily-usable focus-brick.

> **2026-05-30 update:** Prior art survey complete. Existing OSS (TapBlok, nfcGuard) already ships the NFC brick loop with overlay blocking. Roadmap revised to **evaluate before building**; Device Owner demoted to optional strict tier due to lockout risk.

## Phase 0 — Research (current)

**Goal:** Decide whether to build, fork, adopt, or scope down to hardware-only — and prove any remaining riskiest assumptions.

- [x] Document reference product behavior
- [x] Architecture and data model draft
- [x] Android blocking strategy options documented
- [x] NFC hardware plan
- [x] **Prior art survey** — see [prior-art.md](prior-art.md)
- [ ] **Spike 0:** Evaluate TapBlok or nfcGuard on a real phone (overlay blocking + NFC)
- [ ] **Decision gate:** adopt / fork / build / hardware-only (see below)
- [ ] **Spike A (conditional):** NFC UID read + toggle in minimal app — only if building custom app
- [ ] **Spike B (conditional, spare device only):** Device Owner suspend with hard allowlist + ADB recovery doc

**Exit criteria:** Decision gate answered; if building custom app, Spike A passes; DO spike only if overlay tier is insufficient and spare test device is available.

### Decision gate outcomes

| Outcome | Next phase |
|---------|------------|
| Overlay blocking is enough → use TapBlok/nfcGuard | Phase 3 (hardware) or archive software effort |
| Want our UX/branding → fork TapBlok | Phase 1b (fork MVP) |
| Overlay insufficient → DO worth the risk | Phase 1c (strict tier spike → MVP) |
| Software not worth it | Phase 3 only (enclosure + pointer to prior art) |

## Phase 1 — MVP (core loop)

**Blocked until Phase 0 decision gate.** Scope depends on outcome:

### 1a — Adopt existing app (Path A)

- Use TapBlok or nfcGuard; register NFC tags; optional custom enclosure
- No repo app code; maintain docs + hardware STL

### 1b — Fork MVP (Path B)

- Fork TapBlok (Apache-2.0) or comparable OSS
- Rebrand; minimal deltas (modes UI, emergency unbrick, our NFC URI scheme)
- Keep UsageStats + overlay blocking as default

### 1c — Custom strict MVP (Path D — only if Spike B passes safely)

- Kotlin + Compose shell (or fork base)
- Room: modes, tags, sessions
- **Default:** overlay blocking (same tier as prior art)
- **Optional strict mode:** Device Owner suspend — spare-phone-tested only
- NFC tap toggles session; foreground service while bricked
- Immutable system allowlist; documented ADB escape hatch

**Not in any MVP:** Stats polish, widgets, backend, Play Store compliance.

## Phase 2 — Product parity (essentials)

- Multiple named modes with icons
- Strict mode enhancements (if DO tier: lock settings while bricked)
- Emergency unbricks (configurable count) — **required before any DO daily use**
- Session history + simple stats
- Notification suppression for blocked apps
- Accessibility fallback tier (documented as weak) if not already in fork base

## Phase 3 — Hardware polish

- 3D-printed enclosure STL (see [Broke Printables model](https://www.printables.com/model/983618-broke-tag-nfc-tag-cover-with-keychain-and-magnet-h) for reference)
- Magnet mount option
- Tag programming script (NDEF URI + HMAC v2) — if custom app

## Phase 4 — Optional backend

- FastAPI + SQLite sync service
- Mode backup / restore
- Household sharing (if wanted)

## Phase 5 — Distribution

- Signed APK / F-Droid metadata (if custom/fork app)
- Flashing guide for NFC tags
- Setup guide (permissions for overlay path; ADB guide only for strict DO tier)

---

## Immediate next step

1. Read [prior-art.md](prior-art.md)
2. Install **TapBlok** ([releases](https://github.com/cajdata/TapBlok/releases/latest)) or **nfcGuard** on your phone
3. Tap with any NTAG213/215 sticker; use for a few days
4. Reply with: **good enough** (adopt/fork/hardware-only) or **need stronger** (spare-phone DO spike)

Do **not** start Device Owner experiments on your daily driver.
