> 🌐 **Translate**<br>
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-Sonde-MRZ/).

# Sonde MRZ

This page documents the `Sonde MRZ` receive-only overlay application for Fusion in firmware `v8.0.0`. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps), then launch it from `F + 7`.

> [!TIP]
> The [Sonde](./App-Sonde) app decodes the M10, M20, MRZ, and RS41 in one application and can find the type by itself. Install this single-type app only if you want one decoder in fewer Flash pages.

`Sonde MRZ` receives and decodes `MRZ-N1` and `MP3-H1` radiosondes. It validates the frame CRC and displays the compact sonde identifier, latitude, longitude, altitude, vertical speed, horizontal speed, heading, temperature, and relative humidity. Reception has been validated on the radio with an operational MRZ sonde.

![Sonde MRZ showing decoded telemetry](images/sondemrz.png)

Set the receive VFO to the sonde's published frequency in FM with wide bandwidth before launching the app. Operational weather sondes are normally found in the `400–406 MHz` meteorological band. The speaker is not required for decoding and is off by default.

| Key | Action |
| --- | --- |
| `1` | Turn the speaker on/off |
| `2` / `F`, then `2` | Tune `+5 kHz` / `−5 kHz` from the selected VFO, up to `±50 kHz` |
| `3` / `F`, then `3` | Select the next/previous attenuation step (`0`, `6`, `15`, `27 dB`, `BYP`, `BYP+`) |
| `4` | Return to the selected VFO frequency |
| `5` | Turn the valid-frame decode beep on/off; saved |
| `M` | After a position has been decoded, open GeoNav; `EXIT` there returns with the last frame restored |
| `EXIT` | Restore the selected VFO frequency and exit |

Speaker, attenuation, and decode-beep settings are saved per application; the default attenuation is `27 dB`. The temporary tuning offset is not saved. If a nearby sonde overloads the receiver and valid frames stop arriving, use key `3` to try the available front-end gain and attenuation settings.

Version `0.3` supports the two observed MRZ telemetry layouts:

* an ECEF position-and-velocity layout with a `50-byte` logical frame
* a latitude/longitude layout with a `47-byte` logical frame

The ECEF layout provides motion that the app projects into vertical speed, horizontal speed, and heading. The latitude/longitude layout provides horizontal speed and heading but no vertical-speed field, so `VS` is shown as zero. The date and satellite count are not displayed.

MRZ telemetry repeats an update several times. The app uses the UTC field to count, flash, and beep only once per distinct update. Its compact identifier follows the SondeHub convention: configuration words `0xC` and `0xD` are combined into `MRZ` followed by six hexadecimal digits; the status line shows `MRZ` until both words have arrived.

The receiver uses the BK4829 raw/wide path and AF bypass, sampled at `19.2 kHz`. Two adaptive slicers and their DPLLs recover the `2400 chips/s` Manchester stream in either polarity before CRC-16 validation. This receive path and both supported layouts are also covered by synthetic host and radio-path tests.

Only one overlay runs at a time. GeoNav therefore displays the handed-off position snapshot; MRZ reception resumes after `EXIT` returns to the decoder.

## Related pages

* [Sonde M10](./App-Sonde-M10)
* [Sonde M20](./App-Sonde-M20)
* [Sonde RS41](./App-Sonde-RS41)
* [GeoNav](./App-GeoNav)
* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
* [UV Studio](./UV-Studio#apps)
