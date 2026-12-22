> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-QR-Map/).

# QR Map

This page documents the `QR Map` overlay application for Fusion in firmware `v8.0.0`. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps).

`QR Map` displays a position handed over by another overlay application as a QR code. A phone can scan the code and open the decoded position on a map without requiring the coordinates to be typed manually. [EPIRB 406](./App-EPIRB-406) opens QR Map with key `7` after a valid beacon position has been selected.

![QR Map showing a position as a QR code](images/qrmap.png)

## Use

1. In EPIRB 406, select a decoded message containing a position.
1. Press `7`, then `M` on the confirmation page.
1. Scan the QR code with the phone's camera or a QR reader.
1. Press `EXIT` to return to EPIRB 406. Hold `EXIT` to leave the hand-off chain and return to the normal radio screen.

The backlight stays on while the QR code is displayed. When QR Map is launched directly from the app launcher, or receives no valid position, it shows an explanatory page instead of a code.

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 V3 or `LEFT` / `RIGHT` on UV-K1.

| Key | Format | QR-code content |
| --- | --- | --- |
| `1` | `GOOGLE` | Google Maps HTTPS link with a marker |
| `2` | `APPLE` | Apple Maps HTTPS link with a pin |
| `3` | `GEO` | `geo:` URI for a compatible Android map application, including offline apps |
| `4` | `OSM` | OpenStreetMap HTTPS link with a marker |
| `5` | `TEXT` | Decimal latitude and longitude as plain text |
| navigation keys |  | Select the previous or next format |
| `EXIT` |  | Return to the application that supplied the position |
| hold `EXIT` |  | Return to the normal radio screen |

The selected format is saved on exit; `GOOGLE` is the initial default. HTTPS formats are generally the most reliable with the built-in Android and iPhone cameras. Handling of the `geo:` format depends on the camera or QR-reader application.

## Position accuracy

The sending application passes latitude and longitude in centi-arcseconds. QR Map converts them to decimal degrees with six digits after the decimal point, rounded to the nearest value. This adds no meaningful error compared with the precision of a decoded 406 MHz beacon position.

The optional label shown beside the code is supplied by the calling application; EPIRB 406 uses the beacon's 15-hexadecimal identifier.

## Related pages

* [EPIRB 406](./App-EPIRB-406)
* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)

