> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/Beacon/).

# Beacon

Beacon is a transmitting ARDF-style Morse application. It repeatedly sends a selected identifier on the active TX VFO, alternating between a configurable transmit window and silent interval.

Since `v6.0.0`, Beacon and [FoxHunt](./Fox-Hunt) are separate applications and separate programmable actions. Beacon does not open through FoxHunt.

In v7, install the `Beacon` overlay app in Fusion with [UV Studio](./UV-Studio#apps). The `BEACON` shortcut launches the matching installed app. Beacon is not included in Service.

> [!WARNING]
> Beacon transmits when you press `M` on its `READY` screen. `PTT` is ignored deliberately. Before starting it, verify the active TX VFO, frequency, power, antenna, `F Lock`, `TXLock`, callsign and identification requirements, duty cycle, and local regulations. Do not leave an unattended beacon transmitting where autonomous or periodic transmissions are prohibited.

## Starting Beacon

Assign `BEACON` to `F1Shrt`, `F1Long`, `F2Shrt`, `F2Long`, or `M Long`, then trigger that shortcut. You can also launch `Beacon` from Fusion's `F + 7` app selector.

Beacon never transmits at launch: it opens on a `READY` screen where every setting can be checked and changed. Press `M` to start the cycle with its first `TX` window.

![Beacon transmit-cycle screen](https://github.com/user-attachments/assets/000a4e9e-f89b-421d-a011-103d96467efd)
<img width="640" height="384" alt="screenshot_2026-11-19_03-37-00-923Z" src="https://github.com/user-attachments/assets/e195c706-f887-4016-abe5-83978cccf870" />


## Identifiers

| Setting | Message | Purpose |
| --- | --- | --- |
| `MOE` to `MO5` | `MOE`, `MOI`, `MOS`, `MOH`, `MO5` | five standard IARU ARDF fox identifiers |
| `MO` | `MO` | finish/home identifier |
| `CALL` | configured callsign alone | station identification |
| `CALL MOE` | configured callsign followed by `MOE` | identified amateur-band fox beacon |

The callsign comes from CHIRP `Message Line 1`, the same setting used by `APRS TX` and `APRS DIGI`. Letters are converted to uppercase; letters, digits, and `/` are supported. After changing it in CHIRP, upload the settings to the radio before starting Beacon. See [Programming with CHIRP](./Programming-with-CHIRP#callsign-for-aprs-tx-aprs-digi-and-beacon).

The identifier uses a `1000 Hz` tone at approximately `12 WPM`.

## Timing and keying

* `TX`: `5` to `60 seconds`, in `5-second` steps; default `30 seconds`
* `IDLE`: `5` to `600 seconds`, in `5-second` steps; default `30 seconds`

Hold `1` or `2`: after half a second, the value keeps stepping about ten times per second until the key is released.

For classic five-fox timing, use `TX = 60 s` and `IDLE = 240 s`.

| Mode | Behavior |
| --- | --- |
| `F2A` | Keeps the FM carrier active for the complete TX window and keys the `1000 Hz` tone |
| `A1A` | Mutes all modulation and smoothly keys the carrier for each Morse element |

`F2A` is the audible FM/MCW default. `A1A` is keyed-carrier Morse and uses the app's crystal-correction setting to improve frequency accuracy.

Every burst begins with a `600 ms` lead-in before the configured `TX` window starts. F2A keeps a muted carrier active during it; A1A keeps the TX link down before the first keyed element.

## TX power

Key `5` sets Beacon's own transmit power, shown next to the `TX` duration: `USER` (the level chosen in `SetPwr`), `LOW1` to `LOW5`, `MID`, or `HIGH`, computed from the radio's calibration like the VFO setting. The VFO keeps its own power: Beacon's level applies only to its bursts, and a change made during a burst applies from the next one. On its first launch, Beacon starts on the VFO's power.

## Controls

| Control | Action |
| --- | --- |
| `1` | Cycle the `TX` duration; hold to keep stepping |
| `2` | Cycle the `IDLE` duration; hold to keep stepping |
| `3` | Cycle the identifier |
| `4` | Toggle `F2A` / `A1A` |
| `5` | Cycle the TX power |
| `6` | Increase A1A crystal correction by one BK4829 step |
| `F`, then `1`–`6` | Step the corresponding setting backwards (`1` and `2` held: keep stepping backwards) |
| `M` on the `READY` screen | Start the transmit cycle |
| `PTT` | Ignored; it never starts Beacon |
| hold `F` for about 0.5 seconds | Lock or unlock all Beacon controls |
| `M` during TX | Stop the current transmission and begin a fresh idle interval |
| `M` while idle | Restart the full idle countdown |
| `EXIT` | Stop safely and exit Beacon |

Before every burst, Beacon checks the normal TX-frequency restrictions, per-channel `TXLock`, battery state, and modulation. If transmission is refused, it shows the corresponding radio status and waits before trying the next scheduled burst.

## Saved settings

Beacon saves its identifier, `TX` duration, `IDLE` duration, `F2A` / `A1A` mode, TX power, and crystal correction. Fusion keeps them in tagged per-app configuration, which UV Studio preserves across an in-place app update. The temporary application lock is not saved.

## Related pages

* [FoxHunt](./Fox-Hunt)
* [Button functions](./Button-functions#beacon-action)
* [Programming with CHIRP](./Programming-with-CHIRP#callsign-for-aprs-tx-aprs-digi-and-beacon)
* [Overlay apps](./Overlay-apps)
* [Application catalog](./Overlay-applications)
* [AirCopy](./AirCopy)
* [Radio operation](./Radio-operation)
