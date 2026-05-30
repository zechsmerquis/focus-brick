# focus-brick

A DIY, Android-first take on [Brick](https://getbrick.com/) — a physical tap-to-block device that locks distracting apps until you tap the brick again.

This repo is in the **research and planning** phase. No application code yet.

## What Brick does (reference product)

- You choose apps and modes in a companion app (work, sleep, study, etc.).
- You tap your phone on a small physical NFC device to **start** a blocking session.
- Blocked apps stay locked until you tap the brick again — no easy "ignore limit" bypass.
- Strict mode closes loopholes (uninstall, settings changes).
- Battery-free hardware; one brick works with multiple phones.

## Our goals

Build an open, self-hosted alternative we control:

| Goal | Notes |
|------|-------|
| Physical separation | NFC tag in a "brick" triggers lock/unlock |
| Intentional friction | Re-enable distractions only by returning to the brick |
| Android first | Stronger third-party blocking APIs than iOS |
| No subscription | Local-first; optional sync later |
| Hackable hardware | Cheap NFC tags + 3D-printed enclosure |

## Repo layout

```
docs/
  research-brief.md    # Problem, constraints, open questions
  prior-art.md         # Existing OSS & commercial alternatives
  architecture.md      # Proposed system design
  android-blocking.md  # Platform APIs and tradeoffs
  hardware-nfc.md      # Physical device options
  roadmap.md           # Phased delivery plan
```

## Status

- [x] Project initialized
- [x] Research brief and architecture drafted
- [x] Prior art survey (TapBlok, nfcGuard, Foqos, DO blockers)
- [ ] Evaluate existing OSS on a real phone (Spike 0)
- [ ] Decision: adopt / fork / build / hardware-only
- [ ] Conditional spikes (NFC app, DO on spare device only)

## Quick links

- [Prior art](docs/prior-art.md)
- [Research brief](docs/research-brief.md)
- [Architecture](docs/architecture.md)
- [Android blocking deep dive](docs/android-blocking.md)
- [Hardware / NFC plan](docs/hardware-nfc.md)
- [Roadmap](docs/roadmap.md)
