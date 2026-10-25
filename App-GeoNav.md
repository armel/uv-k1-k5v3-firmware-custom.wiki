> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-GeoNav/).

# GeoNav

This page documents the `GeoNav` overlay application for the experimental `Labs` edition in firmware `v6.3.0` or newer. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps-labs).

`GeoNav` is a snapshot navigation display for positions decoded by [Sonde M10](./App-Sonde-M10), [Sonde M20](./App-Sonde-M20), [Sonde MRZ](./App-Sonde-MRZ), or [Sonde RS41](./App-Sonde-RS41). It shows the bearing and approximate surface distance from the home position stored in the APRS TX profile to the last position received from the sonde app.

## Setup and use

1. Set the home latitude and longitude with [APRS Edit](./App-APRS-Edit). GeoNav reads those fields from the APRS TX profile and does not maintain a separate home position.
1. Decode a valid position in one of the supported sonde applications.
1. Press `M` in the sonde application to open GeoNav.
1. Press `EXIT` in GeoNav to return to the calling sonde application with its last decoded frame restored.

Launching GeoNav directly from the app launcher, without a valid handed-off position, cannot provide a navigation target.

## Display

The left half of the screen is a north-up azimuth dial. A radial points from the home position toward the sonde, and the target is placed on that radial at scale. A dotted range ring automatically follows a `1–2–5` sequence so that the target remains inside the dial.

The right half shows:

* surface distance in large digits
* `AZ`, with the whole-degree bearing and its 16-point compass direction
* target altitude
* `EL`, the approximate elevation above a flat horizon for pointing an antenna
* `SCALE`, the radius represented by the dotted range ring

The sonde identifier appears in the status line.

Only one overlay runs at a time. GeoNav therefore displays the position snapshot handed over by the sonde; live sonde reception resumes after `EXIT` returns to the decoder.

## Related pages

* [Sonde M10](./App-Sonde-M10)
* [Sonde M20](./App-Sonde-M20)
* [Sonde MRZ](./App-Sonde-MRZ)
* [Sonde RS41](./App-Sonde-RS41)
* [APRS Edit](./App-APRS-Edit)
* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)

