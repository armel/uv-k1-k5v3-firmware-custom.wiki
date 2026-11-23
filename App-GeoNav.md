> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-GeoNav/).

# GeoNav

This page documents the `GeoNav` overlay application for Fusion in firmware `v7.0.0`. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps).

`GeoNav` is a snapshot navigation display for positions decoded by [Sonde M10](./App-Sonde-M10), [Sonde M20](./App-Sonde-M20), [Sonde MRZ](./App-Sonde-MRZ), [Sonde RS41](./App-Sonde-RS41), or [APRS RX](./App-APRS-RX). It shows the bearing and approximate surface distance from the home position stored in the APRS TX profile to the target handed over by the receiver app.

## Setup and use

1. Set the home latitude and longitude with [APRS Edit](./App-APRS-Edit). GeoNav reads those fields from the APRS TX profile and does not maintain a separate home position.
1. Decode a valid position in one of the supported sonde applications, or display an exact Mic-E or standard uncompressed position in APRS RX.
1. Press `M` in the receiver application to open GeoNav.
1. Press `EXIT` in GeoNav to return to the calling application. A sonde decoder restores its last frame; APRS RX restarts with an empty history.

Launching GeoNav directly from the app launcher, without a valid handed-off position, shows `NO TARGET` and `From Sonde/APRS RX`.

## Display

The left half of the screen is a north-up azimuth dial. A radial points from the home position toward the target, and the target is placed on that radial at scale. A dotted range ring automatically follows a `1–2–5` sequence so that the target remains inside the dial.

The right half shows:

* surface distance in large digits
* `AZ`, with the whole-degree bearing and its 16-point compass direction
* target altitude, or `--` when the source packet has none
* `EL`, the approximate elevation above a flat horizon for pointing an antenna, or `--` without altitude
* `SCALE`, the radius represented by the dotted range ring

The sonde identifier or APRS source callsign appears in the status line.

Only one overlay runs at a time. GeoNav therefore displays the position snapshot handed over by the receiver; live reception resumes after `EXIT` returns to the decoder. A moving APRS station is not updated while GeoNav is open.

## Related pages

* [Sonde M10](./App-Sonde-M10)
* [Sonde M20](./App-Sonde-M20)
* [Sonde MRZ](./App-Sonde-MRZ)
* [Sonde RS41](./App-Sonde-RS41)
* [APRS RX](./App-APRS-RX)
* [APRS Edit](./App-APRS-Edit)
* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)

