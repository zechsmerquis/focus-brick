# Roadmap

Phased delivery from research to daily-usable focus-brick.

## Phase 0 — Research (current)

**Goal:** Decide architecture and prove riskiest assumptions.

- [x] Document reference product behavior
- [x] Architecture and data model draft
- [x] Android blocking strategy (Device Owner primary)
- [x] NFC hardware plan
- [ ] **Spike A:** Device Owner suspend apps on test device
- [ ] **Spike B:** NFC UID read + toggle boolean in minimal app

**Exit criteria:** Both spikes pass; you approve moving to MVP.

## Phase 1 — MVP (core loop)

**Goal:** Tap brick → apps block → tap again → apps unblock.

- Kotlin + Compose shell app
- Room: modes, tags, sessions
- Device Owner provisioning docs + admin receiver
- NFC tap toggles session for one mode
- Foreground service while bricked
- Basic UI: status card, one editable mode, tag registration

**Not in MVP:** Stats, widgets, multiple modes UI, backend.

## Phase 2 — Product parity (essentials)

- Multiple named modes with icons
- Strict mode (lock settings while bricked)
- Emergency unbricks (configurable count)
- Session history + simple stats (time bricked today/week)
- Accessibility fallback mode (documented as weak)
- Notification suppression for blocked apps

## Phase 3 — Hardware polish

- 3D-printed enclosure STL
- Magnet mount option
- Tag programming script (NDEF URI + HMAC v2)

## Phase 4 — Optional backend

- FastAPI + SQLite sync service
- Mode backup / restore
- Household sharing (if wanted)

## Phase 5 — Distribution

- Signed APK / F-Droid metadata
- Flashing guide for NFC tags
- README for Device Owner setup on personal devices

---

## Immediate next step

If you approve this research brief, the next work item is **Phase 0 spikes** on a test Android device (or emulator with NFC limitations noted).

Say **approve** to proceed with spike app scaffold, or reply with edits to scope (e.g. add lite mode in MVP, skip Device Owner, etc.).
