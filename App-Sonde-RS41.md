> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-Sonde-RS41/).

# Sonde RS41

This page documents the `Sonde RS41` overlay application for Fusion in firmware `v8.0.0`. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps), then launch it from `F + 7`.

> [!TIP]
> The [Sonde](./App-Sonde) app decodes the M10, M20, MRZ, and RS41 in one application and can find the type by itself. Install this single-type app only if you want one decoder in fewer Flash pages.

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 V3 or `LEFT` / `RIGHT` on UV-K1.

`Sonde RS41` is a receive-only decoder for standard Vaisala RS41 radiosondes. It validates the STATUS and position sub-blocks of common `320-byte`, `4800 bit/s` frames, then displays the eight-character serial number, latitude, longitude, altitude, vertical speed, horizontal speed, heading, and battery voltage. Positive vertical speed means that the sonde is climbing. The app supports both the classic GPS layout and the newer multi-GNSS layout used by RSM415 mainboards.

![Sonde RS41 showing decoded telemetry](images/sonders41.png)

Set the receive VFO to the sonde's published frequency in FM with wide bandwidth before launching the app. Operational RS41 sondes are normally found in the `400.15–406 MHz` meteorological band. The speaker is not required for decoding and is off by default.

| Key | Action |
| --- | --- |
| `1` | Turn the speaker on/off |
| `2` / `F`, then `2` | Tune `+5 kHz` / `−5 kHz` from the selected VFO, up to `±50 kHz` |
| `3` / `F`, then `3` | Select the next/previous attenuation step (`0`, `6`, `15`, `27 dB`, `BYP`, `BYP+`) |
| `4` | Return to the selected VFO frequency |
| `5` | Turn the valid-frame decode beep on/off; saved |
| `M` | After a position has been decoded, open GeoNav; `EXIT` there returns with the last frame restored |
| `7` | After a position has been decoded, open QR Map; `EXIT` there relaunches the decoder |
| `EXIT` | Restore the selected VFO frequency and exit |

Each valid STATUS frame triggers two short flashes of the green LED and, when key `5` enables it, one short decode beep. An invalid position sub-block still counts as a received frame and shows the sonde identity, but no position. Speaker, attenuation, and decode-beep settings are saved; the temporary tuning offset is not. If a nearby sonde overloads the receiver, use key `3` to try the available front-end gain/attenuation settings.

> [!IMPORTANT]
> The app does not implement Reed–Solomon error correction, so it requires a clean signal. It also does not yet convert PTU temperature, humidity, or pressure data, and it ignores extended or encrypted sub-blocks.

The app supports the classic GPS position block and the newer multi-GNSS `0x82` position block. Classic RS41 reception has been validated with real sondes in the field; multi-GNSS support is validated with synthetic frames but had not yet been received on a radio at release. Both layouts provide position and ECEF velocity, from which the app derives vertical speed, horizontal speed, and heading. The four telemetry rows match the other sonde apps, with battery voltage on the final row.

## Related pages

* [Sonde M10](./App-Sonde-M10)
* [Sonde M20](./App-Sonde-M20)
* [Sonde MRZ](./App-Sonde-MRZ)
* [GeoNav](./App-GeoNav)
* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
* [UV Studio](./UV-Studio#apps)
* [Recent changes](./Recent-changes)
