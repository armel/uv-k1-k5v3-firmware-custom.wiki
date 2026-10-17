> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-Sonde-RS41/).

# Sonde RS41

This page documents the `Sonde RS41` overlay application for the experimental `Labs` edition. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps-labs), then launch it from `F + 7`.

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 or `LEFT` / `RIGHT` on UV-K1. In the controls below, `UP/LEFT` and `DOWN/RIGHT` refer to these equivalent keys.

`Sonde RS41` is a receive-only decoder for standard Vaisala RS41 radiosondes. It validates the STATUS and GPS sub-blocks of common `320-byte`, `4800 bit/s` frames, then displays the eight-character serial number, latitude, longitude, altitude, vertical speed, and number of GPS satellites used. Positive vertical speed means that the sonde is climbing.

Set the receive VFO to the sonde's published frequency in FM with wide bandwidth before launching the app. Operational RS41 sondes are normally found in the `400.15–406 MHz` meteorological band. The speaker is not required for decoding and is off by default.

| Key | Action |
| --- | --- |
| `1` | Turn the speaker on/off |
| `2` / `F`, then `2` | Tune `+5 kHz` / `−5 kHz` from the selected VFO, up to `±50 kHz` |
| `3` / `F`, then `3` | Select the next/previous attenuation step (`0`, `6`, `15`, `27 dB`, `BYP`, `BYP+`) |
| `4` | Return to the selected VFO frequency |
| `EXIT` | Restore the selected VFO frequency and exit |

Each valid STATUS frame triggers two short flashes of the green LED. An invalid GPS sub-block still counts as a received frame and shows the sonde identity, but no position. Speaker and attenuation settings are saved; the temporary tuning offset is not. If a nearby sonde overloads the receiver, `BYP` and `BYP+` provide the two deepest front-end attenuation steps.

> [!IMPORTANT]
> The current `v0.2` app does not implement Reed–Solomon error correction, so it requires a clean signal. It also does not yet convert PTU temperature, humidity, or pressure data, and it ignores extended or encrypted sub-blocks.

The receive and CRC paths, both RF polarities, and synthetic Flipper Zero bench frames have been validated on the radio. Reception of a real RS41 signal still needs field validation.

## Related pages

* [Sonde M10](./App-Sonde-M10)
* [Sonde M20](./App-Sonde-M20)
* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
* [UV Studio](./UV-Studio#apps-labs)
* [Recent changes](./Recent-changes)
