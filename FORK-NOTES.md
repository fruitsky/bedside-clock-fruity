# Fork notes — bedside-clock, muted camera cards

Fork of [TheStockPot/bedside-clock](https://github.com/TheStockPot/bedside-clock) @ `e88615d`, MIT.
Strategy type renamed to **`custom:bedside-clock-muted`** so it installs alongside the upstream card;
the original stays usable and rollback is a one-line dashboard change.

## Why

On the Echo Show 8 / Kiosk Satellite panel the baby page sat on Advanced Camera Card's own
`awaiting_live` text ("Waiting for live stream to load ...") while HA's native camera player showed
the *same* camera instantly on the *same* device. That isolates the fault to the card's config, not
the camera, network, decoder or HA stream.

Cause: `live.auto_unmute` was hardcoded on. Kiosk Satellite's WebView enforces the autoplay gate
(its own docs call it "the strict WebView autoplay gate"), so an unmuted `play()` without a user
gesture is refused and the card waits forever. HA's core player is muted, hence instant.

Under a dashboard strategy this setting is literal in the strategy JS, so no wizard or dashboard
setting can reach it — hence the fork.

## Deltas from upstream (22 lines)

| Line | From | To |
|---|---|---|
| 10 | `VERSION = "0.2.2"` | `"0.2.2-muted.1"` |
| 11 | `custom:bedside-clock` | `custom:bedside-clock-muted` |
| 1098 | `auto_unmute: ["selected", "visible"]` (baby) | `auto_unmute: []` |
| 1181 | `auto_unmute: ["visible"]` (cameras) | `auto_unmute: []` |
| 1735 | `ll-strategy-bedside-clock` | `ll-strategy-bedside-clock-muted` |
| 1732 / 2662 / 2666 / 2669 | `bedside-clock-{editor,setup-card}` | `bedside-clock-muted-{editor,setup-card}` |

Consequence: camera audio is off. A tap is required for sound either way on this panel.

## Fallback if muted HLS still stalls

Kiosk Satellite's docs advise WebRTC cards for genuinely live views. Swapping the baby page's card
for Home Assistant's native camera card (`type: camera`, `camera_view: live`) is the next step — it is
proven working on this exact panel.
