> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-Sonde-M10/).

# Sonde M10

This page documents the `Sonde M10` overlay application for the experimental `Labs` edition. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps-labs), then launch it from `F + 7`.

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 or `LEFT` / `RIGHT` on UV-K1. In the controls below, `UP/LEFT` and `DOWN/RIGHT` refer to these equivalent keys.

`Sonde M10` is a receive-only decoder for standard Meteomodem M10 radiosondes. It validates M10 telemetry frames and displays the serial number, latitude, longitude, altitude, and outside temperature. Live reception has been validated in the field with an operational M10 sonde.

Set the receive VFO to the sonde's published frequency in FM with wide bandwidth before launching the app. Operational weather sondes are normally found in the `400–406 MHz` meteorological band. The speaker is not required for decoding and is off by default.

| Key | Action |
| --- | --- |
| `1` | Turn the speaker on/off |
| `2` / `F`, then `2` | Tune `+5 kHz` / `−5 kHz` from the selected VFO, up to `±50 kHz` |
| `3` / `F`, then `3` | Select the next/previous attenuation step (`0`, `6`, `15`, `27 dB`, `BYP`, `BYP+`) |
| `4` | Return to the selected VFO frequency |
| `EXIT` | Restore the selected VFO frequency and exit |

Each valid frame triggers two short flashes of the green LED. Frames with a valid M10 checksum but no valid GPS fix still show the sonde serial number without a position. Speaker and attenuation settings are saved; the temporary tuning offset is not.

The current `v0.2` decoder supports standard `0x9F` M10 frames, including the usual five-byte serial number, Trimble GPS position/altitude, and Shibaura PB5-41E thermistor temperature. Humidity conversion, M10+ `0xAF` frames, and periodic `0x49` satellite-level frames are not yet supported.

The app uses the BK4829 raw/wide receive path and AF bypass, sampled at `19.2 kHz`. Its DPLL follows the M10's nominal `9615 chips/s` differential-Manchester signal. If a nearby sonde overloads the receiver and valid frames stop arriving, increase attenuation with key `3`; `BYP` and `BYP+` are the two deepest front-end attenuation steps.

## Related pages

* [Sonde M20](./App-Sonde-M20)
* [Sonde RS41](./App-Sonde-RS41)
* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
* [UV Studio](./UV-Studio#apps-labs)
* [Recent changes](./Recent-changes)
