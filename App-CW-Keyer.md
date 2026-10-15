> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-CW-Keyer/).

# CW Keyer

This page documents the `CW Keyer` overlay application for the experimental `Labs` edition. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps-labs), then launch it from `F + 7`.

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 or `LEFT` / `RIGHT` on UV-K1. In the controls below, `UP/LEFT` and `DOWN/RIGHT` refer to these equivalent keys.

`CW Keyer` sends manually keyed A1A-style carrier Morse on the selected transmit VFO. It supports a straight key and a single-paddle-at-a-time automatic keyer. `PTT` is always a straight key; the two side keys can either act as additional straight keys or send automatic dits and dahs with opposite-element memory.

The main screen shows the operating frequency and six settings: `STRAIGHT` / `PADDLE`, `WPM`, receive `TONE`, semi-break-in delay (`BK`), `DIT-DAH` / `DAH-DIT` side-key order, and crystal correction (`XTAL`). The speaker icon means that the receive CW audio path is enabled. A boxed `F` means that the next setting adjustment will run in reverse.

| Key | Action |
| --- | --- |
| `PTT` | Key a straight carrier in either mode |
| `SIDE1` or `SIDE2` in `STRAIGHT` mode | Key a straight carrier |
| `SIDE1` or `SIDE2` in `PADDLE` mode | Send automatic dits or dahs with element memory |
| `UP/LEFT` or `DOWN/RIGHT` | Tune the app frequency in `100 Hz` steps; hold to repeat |
| `0` | Enable or mute the continuously open CW receive audio path |
| `1` | Switch between `STRAIGHT` and `PADDLE` modes |
| `2` | Increase keyer speed from `5` to `40 WPM` |
| `3` | Increase the receive CW tone from `300` to `900 Hz` in `50 Hz` steps |
| `4` | Increase the semi-break-in delay from `250` to `1500 ms` in `50 ms` steps |
| `5` | Swap the `SIDE1` / `SIDE2` dit and dah assignments |
| `6` | Increase crystal correction in `0.01 ppm` steps |
| `F`, then `1`–`6` | Apply the corresponding setting in reverse; two-state settings toggle |
| `M` | Stop transmitting and open the help page; press `M` or `EXIT` to return |
| `EXIT` | Stop safely, save the settings, and exit |

The frequency adjustment is local to the app, is applied equally to CW receive and transmit, and resets when the app exits; it does not alter the resident VFO. The receive path uses USB and tunes below the carrier by the selected tone frequency. When the speaker is enabled it remains open during reception so the start of a dit is not clipped by FM squelch.

The default settings are `18 WPM`, a `700 Hz` receive tone, a `300 ms` semi-break-in delay, and `+2.77 ppm` crystal correction. A positive correction means that the uncorrected carrier was high, so the app lowers the programmed transmit frequency proportionally. Speed, mode, side-key order, crystal correction, receive tone, break-in delay, and speaker state are saved. A continuous mark is limited to ten seconds; release the key before transmitting again. Paddle mode is not true iambic A/B squeeze keying because the app can read only one key at a time, and no transmit sidetone is generated because that would modulate the carrier and turn the signal into MCW.

> [!WARNING]
> CW Keyer transmits whenever `PTT` or an active side key is pressed. Check the selected VFO, frequency, power, antenna, crystal correction, and local regulations before keying. The first transmitter setup can produce a brief RF transient before the app removes PA drive; verify the signal with a spectrum analyzer or SDR before assuming that the shaped keying envelope is clean on every band and power level.

## Related pages

* [CW Decode](./App-CW-Decode)
* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
* [UV Studio](./UV-Studio#apps-labs)
* [Recent changes](./Recent-changes)

