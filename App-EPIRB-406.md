> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-EPIRB-406/).

# EPIRB 406

This page documents the `EPIRB 406` overlay application for the experimental `Labs` edition. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps-labs), then launch it from `F + 7`.

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 or `LEFT` / `RIGHT` on UV-K1. In the controls below, `UP/LEFT` and `DOWN/RIGHT` refer to these equivalent keys.

`EPIRB 406` is a receive-only decoder for first-generation Cospas-Sarsat 406 MHz distress-beacon messages. It decodes every location format defined by C/S T.001 Issue 4 Revision 11, including standard, national, RLS, ELT(DT), and user-location messages. It displays the beacon's 15-hexadecimal identifier, country code, protocol, position when available, self-test/long/short status, internal or external position source, `121.5 MHz` homing flag, BCH validation results, burst RSSI, and decoder counters.

Before launching the app, select FM with wide bandwidth on the receive VFO. `406.031 MHz` covers the first-generation channels from approximately `406.025` to `406.040 MHz`. Launch the app while no burst is in progress so that it can measure the noise floor. It detects a burst about `10 dB` above that floor and samples it for up to `900 ms`.

The five most recent decoded messages are kept in RAM, newest first. The fixed heading shows the 15-hexadecimal identifier and, when the history contains several messages, the selected position such as `2/5`. Scrollable details show the country and protocol, coordinates, position source and flags, message type, frame number, and burst RSSI. `RAW ID` identifies a spare location code and `CANCEL` an ELT(DT) cancellation message. The two fixed bottom rows show the current receive frequency and tuning offset, live RSSI and noise floor, compact complete-frame and failed-capture counters (`FR` and `ER`), the most recent `NS` or `CUT` error, and the selected message's BCH result. Before the first frame, `WAITING...` blinks on screen.

| Key | Action |
| --- | --- |
| `UP/LEFT` or `DOWN/RIGHT` | Scroll the selected message; at an end, press again to select the newer or older message |
| `*` | Switch between normal and compact views; the selected view is saved on exit |
| `4` or `6` | Tune `−5 kHz` or `+5 kHz` from the selected VFO, up to `±50 kHz` |
| `5` | Return to the selected VFO frequency |
| `1` | Turn the speaker on or off; the setting is saved on exit |
| `M` | Clear all five messages and the decoder counters |
| `EXIT` | Exit and restore normal VFO tuning |

The speaker is off by default and is not required for decoding: the app continues sampling the receiver's audio signal internally while the speaker is muted. The message history is lost when the app exits. The tuning offset is also temporary and exists only while the app is running. The display remains lit while waiting for bursts, and frames with invalid BCH data are identified rather than silently presented as valid messages.

Every decoded message plays three `1536 Hz` alert beeps, even when monitoring audio is muted. They occur after the burst and finish within the normal re-arm interval, well before the next transmission from a real first-generation beacon. In `v2.7`, the speaker amplifier is switched off before the receiver is restored after these beeps, removing the loud return-to-RX click heard in the previous build.

> [!CAUTION]
> `406.0–406.1 MHz` is reserved internationally for satellite distress beacons. Never transmit test frames, activate a real beacon, or perform on-air experiments in this band except under the control of the competent rescue authorities. Use only lawful shielded or alternative-frequency bench tests. The `EPIRB 406` app itself is receive-only.

## Related pages

* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
* [UV Studio](./UV-Studio#apps-labs)
* [Recent changes](./Recent-changes)

