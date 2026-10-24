> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-CW-Keyer/).

# CW Keyer

This page documents the `CW Keyer` overlay application for the experimental `Labs` edition. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps-labs), then launch it from `F + 7`.

`CW Keyer` sends manually keyed A1A-style carrier Morse on the selected transmit VFO. In firmware `v6.3.0`, this app uses only `PTT` and the radio's `SIDE1` / `SIDE2` keys. Passive straight keys and paddles connected through USB-C are now handled by the separate [CW USB](./App-CW-USB) app.

The VFO must use FM, although the over-the-air signal is an unmodulated carrier rather than FM audio. A receiving station therefore needs CW or SSB mode to hear a tone; an FM receiver only hears its squelch open and close.

## Display and controls

The main screen shows the operating frequency, receive S-meter, and six settings: `STRAIGHT` / `PADDLE`, `WPM`, receive/sidetone `TONE`, semi-break-in delay (`BK`), contact order (`DI-DA` / `DA-DI`), and crystal correction (`XTAL`). The speaker icon means that receive audio and local transmit sidetone are enabled. A boxed `F` means that the next adjustable setting will run in reverse.

| Key | Action |
| --- | --- |
| `PTT` | Straight-key carrier in either mode |
| `SIDE1` / `SIDE2` in `STRAIGHT` | Parallel straight keys |
| `SIDE1` / `SIDE2` in `PADDLE` | Automatic dits/dahs according to the selected order |
| navigation keys | Tune the app frequency in `100 Hz` steps, up to `±50 kHz` |
| `0` | Enable or mute the continuously open CW receive path and TX sidetone |
| `1` | Select `STRAIGHT` or `PADDLE` |
| `2` | Increase speed from `5` to `60 WPM` |
| `3` | Increase receive/sidetone pitch from `300` to `900 Hz` in `50 Hz` steps |
| `4` | Increase semi-break-in delay from `250` to `1500 ms` in `50 ms` steps |
| `5` | Swap dit and dah assignments |
| `6` | Increase crystal correction by one BK4829 step, about `0.19 ppm` |
| `F`, then `2`, `3`, `4`, or `6` | Decrease the corresponding setting |
| `M` | Open the help page; `M` or `EXIT` returns to the keyer |
| `EXIT` | Stop safely, save settings, and exit |

The keypad interface reports only one side key at a time, so `PADDLE` is a single-paddle-at-a-time automatic keyer with no squeeze detection or paddle memory. `PTT` always remains a straight key. For a dual-contact paddle with `AUTO`, iambic A, or iambic B behavior, use CW USB.

## RF and receive behavior

The default settings are `18 WPM`, `700 Hz`, `300 ms` break-in, `STRAIGHT`, `DI-DA`, and `XTAL +14` (about `+2.69 ppm`). Speed, mode, contact order, crystal correction, tone, break-in delay, and speaker state are saved. The local tuning offset resets on exit and never changes the resident VFO.

On the first deliberate mark, API level 3 quietly prepares the transmitter with the board PA disabled. Marks use a short four-step PA-bias rise and fall; spaces remove the internal and board PA while keeping the synthesizer ready through the semi-break-in interval. Since version `1.4`, the red TX LED lights for each mark that is actually on the air and goes out between marks. A continuous mark is limited to ten seconds and every exit/abort path requests a safe return to RX.

When receive audio is enabled, the app uses the BK4829 upper-sideband baseband output and tunes below the carrier by the selected pitch. The same tone is used as a local sidetone, but transmit modulation remains muted, so the RF signal remains A1A rather than MCW. Crystal correction changes the temporary synthesizer reference only while the app is open; use the same value in [CW Decode](./App-CW-Decode) on the same radio.

Transmission is refused and `TX OFF` is shown if the VFO is not in FM, the resident firmware forbids TX on that frequency, per-channel protection blocks it, or the battery voltage is unsafe. Release every keying control after correcting the condition.

> [!WARNING]
> CW Keyer transmits whenever `PTT` or an active side key is pressed. Check the selected VFO, frequency, power, antenna, crystal correction, and local regulations before keying. Test unfamiliar RF behavior at the lowest practical power into a dummy load or with an SDR/spectrum analyzer.

## Upgrading from earlier CW Keyer builds

Updating CW Keyer in place preserves its tagged settings, but `v6.3.0` no longer reads USB-C contacts. If you used the former USB input, keep/update CW Keyer in its existing slot and install CW USB in another slot. CW USB starts with separate defaults; copy important values manually, especially `XTAL`.

## Related pages

* [CW USB](./App-CW-USB)
* [CW Decode](./App-CW-Decode)
* [CW Trainer](./App-CW-Trainer)
* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
* [UV Studio](./UV-Studio#apps-labs)
* [Recent changes](./Recent-changes)
