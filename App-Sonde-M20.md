> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-Sonde-M20/).

# Sonde M20

This page documents the `Sonde M20` overlay application for the experimental `Labs` edition. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps-labs), then launch it from `F + 7`.

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 or `LEFT` / `RIGHT` on UV-K1. In the controls below, `UP/LEFT` and `DOWN/RIGHT` refer to these equivalent keys.

`Sonde M20` decodes Meteomodem M20 radiosonde frames. It shows the serial number, latitude, longitude, altitude, GPS-derived vertical speed, horizontal speed and heading, temperature, and relative humidity when the frame contains those fields. Set the receive VFO to the sonde frequency in FM with wide bandwidth before launching the app.

Live M20 reception has been validated on a UV-K1. Each valid frame triggers two short flashes of the green LED, providing a visible confirmation even when the speaker is muted.

| Key | Action |
| --- | --- |
| `1` | Turn the speaker on/off |
| `2` / `F`, then `2` | Tune `+5 kHz` / `−5 kHz` from the selected VFO, up to `±50 kHz` |
| `3` / `F`, then `3` | Select the next/previous attenuation step (`0`, `6`, `15`, `27 dB`, `BYP`, `BYP+`) |
| `4` | Return to the selected VFO frequency |
| `5` | Turn the valid-frame decode beep on/off; saved |
| `M` | After a position has been decoded, open GeoNav; `EXIT` there returns with the last frame restored |
| `EXIT` | Restore the selected VFO frequency and exit |

The speaker is not required for decoding and is off by default. The default attenuation is `27 dB`; if a nearby sonde overloads the receiver, continue through the remaining attenuation choices. The four telemetry rows match the other sonde apps: position; altitude and vertical speed; horizontal speed and heading; temperature and humidity. Speaker, attenuation, and decode-beep settings are saved, while the temporary tuning offset is not.

Each valid frame triggers two short flashes of the green LED and, when key `5` enables it, one short decode beep. The FoxHunt-style signal icon in the status bar shows that decode notification is enabled.

Version `1.4` adds the GeoNav hand-off. Only one overlay runs at a time, so sonde reception pauses while GeoNav displays the position snapshot and resumes when it returns.

## Related pages

* [Sonde M10](./App-Sonde-M10)
* [Sonde MRZ](./App-Sonde-MRZ)
* [Sonde RS41](./App-Sonde-RS41)
* [GeoNav](./App-GeoNav)
* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
* [UV Studio](./UV-Studio#apps-labs)
* [Recent changes](./Recent-changes)

