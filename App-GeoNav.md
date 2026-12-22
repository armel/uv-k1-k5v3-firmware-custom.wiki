> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-GeoNav/).

# GeoNav

This page documents the `GeoNav` overlay application for Fusion in firmware `v8.0.0`. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps).

`GeoNav` shows the bearing and approximate surface distance from your position to a target decoded by another app: [Sonde](./App-Sonde) or one of the single-type sonde apps, or [APRS](./App-APRS).

![GeoNav showing the direction and distance of a sonde](images/geonav.png)

## Your position

GeoNav takes the first of these sources that is available:

1. a recent position sent by K5Viewer
1. the latitude and longitude of the APRS profile, set in the [APRS](./App-APRS#aprs-edit) editor

GeoNav checks the live source once per second and follows you as you move. If the source stops for a moment, it keeps the last live position instead of jumping back to the stored one. A live position is never written to the APRS profile.

## Setup and use

1. Enter your position in the [APRS](./App-APRS#aprs-edit) editor.
1. Decode a valid position in a sonde app, or display a frame with a Mic-E or uncompressed position in APRS RX.
1. Press `M` in the receiver application to open GeoNav.
1. Press `EXIT` in GeoNav to return to the calling application. A sonde decoder restores its last frame.

Launching GeoNav directly from the app launcher, without a handed-off position, shows `NO TARGET` and `From Sonde/APRS RX`.

## Display

The left half of the screen is a north-up azimuth dial. A radial points from your position toward the target, and the target is placed on that radial at scale. A dotted range ring automatically follows a `1–2–5` sequence so that the target remains inside the dial.

The right half shows:

* surface distance in large digits
* `AZ`, with the whole-degree bearing and its 16-point compass direction
* target altitude, or `--` when the source packet has none
* `EL`, the approximate elevation above a flat horizon for pointing an antenna, or `--` without altitude
* `SCALE`, the radius represented by the dotted range ring

The sonde identifier or APRS source callsign appears in the status line.

Only one overlay runs at a time. The target is therefore a snapshot, while your own position stays live: a moving sonde or APRS station is not updated until `EXIT` returns to the receiver.

## Related pages

* [Sonde](./App-Sonde)
* [Sonde M10](./App-Sonde-M10)
* [Sonde M20](./App-Sonde-M20)
* [Sonde MRZ](./App-Sonde-MRZ)
* [Sonde RS41](./App-Sonde-RS41)
* [APRS](./App-APRS)
* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)

