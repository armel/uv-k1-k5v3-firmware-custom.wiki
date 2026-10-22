> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-APRS-TX/).

# APRS TX

This page documents the `APRS TX` overlay application for the experimental `Labs` edition. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps-labs), then launch it from `F + 7`.

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 or `LEFT` / `RIGHT` on UV-K1. In the controls below, `UP/LEFT` and `DOWN/RIGHT` refer to these equivalent keys.

`APRS TX` sends an APRS position packet on the selected transmit VFO using an AX.25 UI frame with Bell 202 AFSK at `1200 baud`. Press `PTT` or `M` for one packet, or enable a `1`, `5`, `15`, `30`, or `60-minute` beacon interval while the app remains open. An interval never transmits immediately at launch; its countdown restarts after every manual or automatic send.

Before launching the app, select the desired frequency, FM modulation, power, and transmit VFO. The companion [APRS Edit](./App-APRS-Edit) app configures the callsign, SSID, position, path, symbol, and comment. When its callsign is `AUTO`, APRS TX uses CHIRP `Message Line 1`; it must resolve to one to six letters or digits or transmission is refused. See [Programming with CHIRP](./Programming-with-CHIRP#callsign-for-aprs-tx-aprs-digi-and-beacon).

| Key | Action |
| --- | --- |
| `PTT` or `M` | Send one APRS frame |
| `UP/LEFT` or `DOWN/RIGHT` | Scroll the displayed frame; hold to continue scrolling |
| `1` / `F`, then `1` | Increase/decrease the AFSK tone level (deviation) |
| `2` / `F`, then `2` | Increase/decrease the `2200 Hz` tone twist |
| `3` / `F`, then `3` | Select the next beacon interval / turn the beacon off |
| `0` | Open a compatible APRS Edit app; saving there returns directly to APRS TX |
| `*` | Switch between scroll and compact frame views |
| `F` | Arm or cancel the reverse direction for the next adjustable control |
| `EXIT` | Save the settings and exit |

The app saves tone level, twist, frame view, and beacon interval. The beacon profile itself belongs to APRS TX's assets and is changed safely by APRS Edit after the editor exits. In matched `v6.3.0` builds, key `0` hands off directly to APRS Edit; saving its top-level profile returns to APRS TX, which rebuilds the frame immediately. If APRS Edit is missing or incompatible, TX remains open and reports the problem. Reinstalling APRS TX restores the profile bundled with that app build. APRS TX temporarily removes any CTCSS/DCS tone from the transmitted AFSK and restores normal radio operation when it exits.

The available paths are `DIRECT`, `WIDE1-1`, `WIDE1-1,WIDE2-1`, and `ARISS`. `ARISS` addresses the ISS packet digipeater rather than using the terrestrial `WIDE` aliases. Select the published `145.825 MHz` packet frequency for a pass, allow for roughly `±3.5 kHz` Doppler on 2 m, and check that the digipeater is currently active. The `ARISS` profile option requires APRS TX `v1.6` and APRS Edit `v1.1` or later.

> [!WARNING]
> APRS TX transmits your configured position and callsign. Check the frequency, VFO, power, path, location, antenna, and local regulations before sending. Use a suitable simplex test frequency rather than an APRS channel while adjusting the tone level or twist.

## Related pages

* [APRS Edit](./App-APRS-Edit)
* [Programming with CHIRP](./Programming-with-CHIRP#callsign-for-aprs-tx-aprs-digi-and-beacon)
* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
* [UV Studio](./UV-Studio#apps-labs)
* [Recent changes](./Recent-changes)

