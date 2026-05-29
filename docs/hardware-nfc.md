# Hardware & NFC Plan

Brick's hardware is intentionally simple: a passive NFC tag in a durable, magnetic enclosure. We can replicate this without custom electronics.

## Physical design

```
┌─────────────────────┐
│  Enclosure (PLA)    │
│  ┌───────────────┐  │
│  │  NTAG215 sticker │  │  ← under surface, tap anywhere on face
│  └───────────────┘  │
│  [optional magnet]  │
└─────────────────────┘
```

| Part | Example | Cost |
|------|---------|------|
| NFC tag | NTAG215 sticker or card | $0.50–2 |
| Enclosure | 3D print ~50×50×8 mm | filament |
| Magnet | 10×3 mm disc (optional) | $0.20 |
| Grip | Rubber pad or textured base | optional |

**NTAG215** — 504 bytes NDEF, widely supported, sufficient for UID + URI.

## NFC payload strategy

### v1: UID whitelist (simplest)

- App reads tag hardware UID on tap.
- First tap: "Register this brick?" → save UID in SQLite.
- Later taps: toggle session if UID ∈ registered set.

**Pros:** Zero tag programming; any NTAG works.  
**Cons:** UID cloning is possible with dedicated hardware (acceptable for personal use).

### v2: NDEF URI + optional HMAC

Write NDEF record:

```
URI: focusbrick://brick/v1?uid=<UID>&sig=<hmac>
```

App verifies HMAC with device-local secret before accepting tap.

## Android NFC integration

- Use **foreground dispatch** when app is open and "ready to brick."
- For tap-without-opening-app: **foreground service** + reader mode while "armed."
- Handle `ACTION_NDEF_DISCOVERED` and `ACTION_TAG_DISCOVERED`.

```kotlin
// Pseudocode
nfcAdapter.enableReaderMode(
    activity,
    { tag -> sessionManager.onTagDiscovered(tag.id.toHex()) },
    NfcAdapter.FLAG_READER_NFC_A or NfcAdapter.FLAG_READER_SKIP_NDEF_CHECK,
    null
)
```

## Multi-brick support

| Scenario | Behavior |
|----------|----------|
| One brick, one phone | Default |
| One brick, many phones | Each phone registers same UID independently |
| Many bricks, one phone | User labels tags (Desk, Bed); any registered tag can unbrick |

Policy choice: **any registered tag unbricks** (flexible) vs. **must use same tag that bricked** (stricter). Recommend strict same-tag for v1.

## Emergency unbrick

If brick is lost:

- App provides N limited emergency unbricks (Brick offers 5).
- Decrement counter; log `end_reason = emergency`.
- Optional cooldown (e.g. 24h between uses).

## BOM for first prototype

1. 3× NTAG215 stickers (desk, travel, backup)
2. One phone with NFC enabled
3. Optional: NFC tools app to verify UID before registering

No soldering, firmware, or battery required.

## Future hardware (out of scope)

- ESP32 + NFC reader (powered, unnecessary)
- Custom ASIC / Apple MFi (iOS)
- Bluetooth beacon (battery drain)

Passive NFC matches the product and keeps the project shippable.
