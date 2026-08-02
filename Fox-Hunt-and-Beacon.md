> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/Fox-Hunt-and-Beacon/).

# Fox Hunt and Beacon

`FOX HUNT / BEACON` is a programmable shortcut action with two complementary modes:

* **Fox Hunt** is a receive-only signal-strength aid for radio direction finding.
* **Beacon** turns the radio into the hidden transmitter and periodically sends an identification message in Morse code.

The feature opens in Fox Hunt mode. Press either side button while the feature is open to switch between Fox Hunt and Beacon.

> [!WARNING]
> Beacon starts transmitting immediately when it is selected. Before entering Beacon mode, verify the active TX frequency, power, antenna, `F Lock`, `TXLock`, identification requirements, and the regulations applicable in your country. Do not leave an unattended beacon transmitting where autonomous or periodic transmissions are prohibited.

## Assigning the shortcut

Assign `FOX HUNT / BEACON` to one of the customizable shortcuts:

* `F1Shrt`
* `F1Long`
* `F2Shrt`
* `F2Long`
* `M Long`

Trigger the assigned shortcut to open Fox Hunt on the currently selected VFO. See [Button functions](./Button-functions#fox-hunt--beacon-action) for the complete list of programmable actions.

## Fox Hunt mode

Fox Hunt displays the calibrated received level in `dBm`, an S-meter value, a peak reading, and the recent signal trend. The current RX frequency and battery state remain visible.

The signal scale runs from `S0` to `S9+40`. The main gauge can be either:

* a 13-level staircase covering `S1` through `S9`, then `+10` through `+40`
* a smoothed scrolling signal history covering approximately the last `18 seconds`

The trend arrow and signed `dBm` difference compare the current level with the level measured roughly one second earlier. An upward arrow means the signal is increasing; a downward arrow means it is decreasing.

### Fox Hunt controls

| Control | Action |
| --- | --- |
| `UP` / `DOWN` | Change the receiver attenuation; direction follows the hidden `SetNav` setting |
| `1` | Cycle audio: silent → Geiger-style beeps → received station audio → silent |
| `2` | Toggle between the S-meter staircase and the signal-history graph |
| `M` | Reset the peak reading and trend reference |
| Either side button | Switch immediately to Beacon mode |
| `EXIT` | Leave Fox Hunt / Beacon and return to the normal radio screen |

Four attenuation levels are available: `0 dB`, `6 dB`, `15 dB`, and `27 dB`. Increase the attenuation when a nearby transmitter drives the meter close to full scale; this makes close-range comparisons easier.

In Geiger audio mode, the beeps become faster and higher-pitched as the received level rises. In station-audio mode, the received audio is routed to the speaker. Both audio modes remain silent below approximately `-120 dBm` to avoid continuous noise-floor output.

## Beacon mode

Beacon uses the active TX VFO frequency, output power, and transmit configuration. As soon as Beacon mode is entered, the radio sends one identification burst, waits for the configured silent interval, and repeats.

The transmitted message is:

```text
<CALLSIGN> BEACON
```

`<CALLSIGN>` comes from `Message Line 1`, which can be edited with the dedicated Fusion [CHIRP driver](./Programming-with-CHIRP#beacon-identification). Letters are converted to uppercase; letters, digits, and `/` are supported. Unsupported characters are removed. If the line is empty or contains no supported characters, the message falls back to `FOX BEACON`.

The Morse identification uses a `1000 Hz` tone at approximately `15 WPM`. The FM carrier remains active for the complete message while the tone modulation is keyed on and off for the Morse elements.

### Beacon interval and controls

The setting shown as `IDLE` is the silent time after each identification, not the total period between the start of two transmissions.

* default: `30 seconds`
* minimum: `5 seconds`
* maximum: `60 seconds`
* adjustment step: `5 seconds`

| Control | Action |
| --- | --- |
| `UP` / `DOWN` | Change the silent interval; direction follows `SetNav` |
| Either side button | Interrupt the current transmission if necessary and return to Fox Hunt |
| `EXIT` | Interrupt the current transmission if necessary and leave Fox Hunt / Beacon |

The interval can also be changed while the Morse identification is being transmitted. The new value is used for the silent phase that follows.

## Transmission protections

Before every Beacon burst, the firmware checks the normal transmit restrictions for the active TX VFO:

* the `F Lock` frequency plan and the VFO/channel `TXLock` permission
* low-battery and over-voltage conditions
* whether the selected modulation permits transmission

If transmission is refused, Beacon displays the corresponding radio status, such as `TX DISABLE`, `BAT LOW`, or `VOLTAGE HIGH`, then returns to Fox Hunt mode.

Beacon continues running through normal inactivity periods, so `SetOff` does not put the radio to sleep while it is acting as a beacon. Battery level is refreshed during silent intervals and the transmit checks are repeated before every burst.

## Saved settings and Air Copy

The following Fox Hunt / Beacon settings are stored in external flash:

* attenuation level
* staircase or signal-history gauge
* audio mode
* Beacon silent interval

Changes are saved automatically and restored the next time the feature is opened. They are also included in an Air Copy `Settings` transfer. A full factory reset clears them.

## Related pages

* [Button functions](./Button-functions)
* [Advanced features](./Advanced-features)
* [Programming with CHIRP](./Programming-with-CHIRP)
* [Radio operation](./Radio-operation)
* [Menu](./Menu)

