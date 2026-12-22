> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-Sonde/).

# Sonde

This page documents the `Sonde` overlay application for Fusion in firmware `v8.0.0`. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps), then launch it from `F + 7`.

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 V3 or `LEFT` / `RIGHT` on UV-K1.

`Sonde` receives weather radiosondes. One app decodes four families: Meteomodem `M10` and `M20`, `MRZ-N1` / `MP3-H1`, and Vaisala `RS41`. In `Auto`, it finds which one is on the air. It is receive-only.

![Sonde showing the telemetry of an RS41](images/sonde.png)

## Use

1. Tune the VFO to the sonde's frequency, in FM wide. Weather sondes use 400 to 406 MHz.
1. Open Sonde. The title shows the mode and the decoder, for example `Auto M10` or `Sonde RS41`.
1. If a nearby sonde overloads the receiver, add attenuation with `3`.

`Auto` tries each type for 2.5 seconds. It stays on the one that decodes, and searches again after 10 seconds without a frame.

## Controls

| Key | Action |
| --- | --- |
| `UP` / `DOWN`, or `0` / `F`, then `0` | choose `M10`, `M20`, `MRZ`, `RS41`, or `Auto` |
| `1` | speaker on or off |
| `2` / `F`, then `2` | tune +5 or -5 kHz, up to 50 kHz from the VFO |
| `3` / `F`, then `3` | next or previous attenuation step |
| `4` | return to the VFO frequency |
| `5` | beep on each decoded frame, on or off |
| `7` | show the position as a QR code in [QR Map](./App-QR-Map) |
| `M` | open the position in [GeoNav](./App-GeoNav) |
| `EXIT` | quit |

The mode, speaker, beep, tuning offset, and attenuation are saved.

## Display

The serial number is on the top line. Below it come:

1. the position, or `no position`
1. the altitude and vertical speed
1. the horizontal speed and heading
1. temperature and humidity for M10, M20, and MRZ, or the battery voltage for RS41

The bottom line shows the frequency, signal level, number of frames, and attenuation. The green LED flashes twice for each valid frame.

## The single-type apps

[Sonde M10](./App-Sonde-M10), [Sonde M20](./App-Sonde-M20), [Sonde MRZ](./App-Sonde-MRZ), and [Sonde RS41](./App-Sonde-RS41) use the same decoders. Their pages describe what each type sends and the limits of its decoder.

## Related pages

* [GeoNav](./App-GeoNav)
* [QR Map](./App-QR-Map)
* [Sonde M10](./App-Sonde-M10)
* [Sonde M20](./App-Sonde-M20)
* [Sonde MRZ](./App-Sonde-MRZ)
* [Sonde RS41](./App-Sonde-RS41)
* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
