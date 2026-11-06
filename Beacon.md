> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/Beacon/).

# Beacon

Beacon is a transmitting ARDF-style Morse application. It repeatedly sends a selected identifier on the active TX VFO, alternating between a configurable transmit window and silent interval.

Since `v6.0.0`, Beacon and [FoxHunt](./Fox-Hunt) are separate applications and separate programmable actions. Beacon does not open through FoxHunt.

Beacon is resident in the `FieldOps` edition. In `Labs`, install the `Beacon` overlay app with [UV Studio](./UV-Studio#apps-labs). The `BEACON` shortcut launches the resident application or the matching installed overlay app, depending on the edition.

> [!WARNING]
> Beacon transmits as soon as you press `PTT` or `M` on its `READY` screen. Before starting it, verify the active TX VFO, frequency, power, antenna, `F Lock`, `TXLock`, callsign and identification requirements, duty cycle, and local regulations. Do not leave an unattended beacon transmitting where autonomous or periodic transmissions are prohibited.

## Starting Beacon

Assign `BEACON` to `F1Shrt`, `F1Long`, `F2Shrt`, `F2Long`, or `M Long`, then trigger that shortcut. In Labs you can also launch `Beacon` from the `F + 7` app selector.

Beacon never transmits at launch: it opens on a `READY` screen where every setting can be checked and changed. Press `PTT` or `M` to start the cycle with its first `TX` window.

![Beacon transmit-cycle screen](https://github.com/user-attachments/assets/000a4e9e-f89b-421d-a011-103d96467efd)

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
| `TONE` | Keeps the FM carrier active for the complete TX window and keys the `1000 Hz` tone |
| `CARR` | Keys the carrier and tone together for each Morse element, so the signal disappears in the gaps |

`TONE` is the cleaner default. `CARR` more closely reproduces carrier-interrupted ARDF transmitters, but direct carrier keying can produce small clicks and additional spectral spread.

Every burst now begins with a `600 ms` silent-carrier lead-in before the configured `TX` window starts. This gives a receiving squelch, tone decoder, or repeater time to open without losing the beginning of the identifier. In `CARR` mode, the carrier remains continuous for this lead-in and returns to carrier-interrupted keying for the Morse message.

## TX power

Key `5` sets Beacon's own transmit power, shown next to the `TX` duration: `USER` (the level chosen in `SetPwr`), `LOW1` to `LOW5`, `MID`, or `HIGH`, computed from the radio's calibration like the VFO setting. The VFO keeps its own power: Beacon's level applies only to its bursts, and a change made during a burst applies from the next one. On its first launch, Beacon starts on the VFO's power. On a firmware without this service (`v6.3.0` and earlier), key `5` and the power tag are absent and Beacon transmits at the VFO's power.

## Controls

| Control | Action |
| --- | --- |
| `1` | Cycle the `TX` duration; hold to keep stepping |
| `2` | Cycle the `IDLE` duration; hold to keep stepping |
| `3` | Cycle the identifier |
| `4` | Toggle `TONE` / `CARR` |
| `5` | Cycle the TX power |
| `F`, then `1`, `2`, `3`, `4`, or `5` | Step the corresponding setting backwards (`1` and `2` held: keep stepping backwards) |
| `PTT` or `M` on the `READY` screen | Start the transmit cycle |
| hold `F` for about 0.5 seconds | Lock or unlock all Beacon controls |
| `M` during TX | Stop the current transmission and begin a fresh idle interval |
| `M` while idle | Restart the full idle countdown |
| `EXIT` | Stop safely and exit Beacon |

Before every burst, Beacon checks the normal TX-frequency restrictions, per-channel `TXLock`, battery state, and modulation. If transmission is refused, it shows the corresponding radio status and waits before trying the next scheduled burst.

## Saved settings

Beacon saves its identifier, `TX` duration, `IDLE` duration, `TONE` / `CARR` mode, and TX power. These settings are restored at the next launch. The resident FieldOps settings are included in an AirCopy `Settings` transfer; the Labs overlay uses its tagged per-app configuration, which UV Studio preserves across an in-place app update. The temporary application lock is not saved.

## Related pages

* [FoxHunt](./Fox-Hunt)
* [Button functions](./Button-functions#beacon-action)
* [Programming with CHIRP](./Programming-with-CHIRP#callsign-for-aprs-tx-aprs-digi-and-beacon)
* [Overlay apps](./Overlay-apps)
* [Application catalog](./Overlay-applications)
* [AirCopy](./AirCopy)
* [Radio operation](./Radio-operation)
