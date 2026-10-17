> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-CW-Keyer/).

# CW Keyer

This page documents the `CW Keyer` overlay application for the experimental `Labs` edition. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps-labs), then launch it from `F + 7`.

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 or `LEFT` / `RIGHT` on UV-K1. In the controls below, `UP/LEFT` and `DOWN/RIGHT` refer to these equivalent keys.

`CW Keyer` sends manually keyed A1A-style carrier Morse on the selected transmit VFO. It supports a straight key and an automatic paddle keyer through either the radio's side keys or a passive USB-C paddle adapter. `PTT` is always a straight key. The side-key input can see only one contact at a time; the USB-C input can read both contacts and alternates dits and dahs while they are squeezed.

The main screen shows the operating frequency and six controls: `STRAIGHT` / `PADDLE`, `WPM`, receive/sidetone `TONE`, semi-break-in delay (`BK`), paddle port and contact order (`SIDE DI-DA`, `USB DA-DI`, and so on), and crystal correction (`XTAL`). The speaker icon means that receive audio and the local transmit sidetone are enabled. A boxed `F` means that the next adjustable setting will run in reverse.

| Key | Action |
| --- | --- |
| `PTT` | Key a straight carrier in either mode |
| `SIDE1` or `SIDE2` in `STRAIGHT` mode | Key a straight carrier |
| `SIDE1` or `SIDE2` in `PADDLE` mode with port `SIDE` | Send automatic dits or dahs, one contact at a time |
| USB-C tip/ring in `PADDLE` mode with port `USB` | Send automatic dits/dahs; squeezing both contacts alternates elements |
| `UP/LEFT` or `DOWN/RIGHT` | Tune the app frequency in `100 Hz` steps; hold to repeat |
| `0` | Enable or mute the continuously open CW receive path and transmit sidetone |
| `1` | Switch between `STRAIGHT` and `PADDLE` modes |
| `2` | Increase keyer speed from `5` to `60 WPM` |
| `3` | Increase the receive CW tone from `300` to `900 Hz` in `50 Hz` steps |
| `4` | Increase the semi-break-in delay from `250` to `1500 ms` in `50 ms` steps |
| `5` | Swap the dit and dah contact assignments |
| `6` | Increase crystal correction by one BK4829 `REG_3B` step (about `0.19 ppm`) |
| `7` | Switch the paddle port between `SIDE` and `USB` |
| `F`, then `2`, `3`, `4`, or `6` | Decrease the corresponding setting |
| `EXIT` | Stop safely, save the settings, and exit |

The frequency adjustment is local to the app, is applied equally to CW receive and transmit, and resets when the app exits; it does not alter the resident VFO. The receive path uses USB and tunes below the carrier by the selected tone frequency. When the speaker is enabled it remains open during reception so the start of a dit is not clipped by FM squelch.

The default settings are `18 WPM`, a `700 Hz` receive tone/sidetone, a `300 ms` semi-break-in delay, port `SIDE`, and `+14` crystal-correction steps (about `+2.69 ppm`). A positive correction means that the uncorrected carrier was high, so the app lowers the programmed transmit frequency. Speed, mode, paddle assignment, port, crystal correction, receive tone, break-in delay, and speaker state are saved. A continuous mark is limited to ten seconds; release the key before transmitting again.

The paddle keyer has automatic repeat but no paddle memory. The `SIDE` port therefore behaves as a single-paddle-at-a-time keyer. The `USB` port supports squeeze alternation because both contacts are visible simultaneously, but it does not claim iambic A or B behavior. The local sidetone is routed only to the speaker while transmit modulation remains muted, so the over-the-air signal remains unmodulated A1A carrier Morse rather than MCW.

## USB-C paddle adapter

Select `USB` with key `7`, then connect a passive adapter wired as follows:

| USB-C line | Paddle jack | Function |
| --- | --- | --- |
| `D+` | tip | dit; straight key in `STRAIGHT` mode |
| `D−` | ring | dah |
| `GND` | sleeve | common |
| `VBUS`, `CC`, shield | not connected | keep insulated |

The contacts close to ground and the app supplies pull-ups. The adapter works in either USB-C plug orientation. A mono plug can be used in `STRAIGHT` mode; in `PADDLE` mode it holds the ring/dah contact closed. While `USB` is selected, the app stops the radio's USB clock and uses the data pins as paddle inputs, so the PC link is unavailable until the app exits.

> [!CAUTION]
> Never connect this passive paddle adapter to a charger or computer. Its `VBUS` and `CC` conductors must remain disconnected, and a USB host would actively drive the data lines that the keyer expects to use as inputs.

> [!WARNING]
> CW Keyer transmits whenever `PTT` or an active side key is pressed. Check the selected VFO, frequency, power, antenna, crystal correction, and local regulations before keying. The first transmitter setup can produce a brief RF transient before the app removes PA drive; verify the signal with a spectrum analyzer or SDR before assuming that the shaped keying envelope is clean on every band and power level.

## Related pages

* [CW Decode](./App-CW-Decode)
* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
* [UV Studio](./UV-Studio#apps-labs)
* [Recent changes](./Recent-changes)

