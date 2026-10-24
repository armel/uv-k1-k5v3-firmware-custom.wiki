> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-APRS-Edit/).

# APRS Edit

This page documents the `APRS Edit` overlay application for the experimental `Labs` edition. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps-labs), then launch it from `F + 7`.

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 or `LEFT` / `RIGHT` on UV-K1. In the controls below, `UP/LEFT` and `DOWN/RIGHT` refer to these equivalent keys.

`APRS Edit` is the companion profile editor for compatible APRS TX builds. It changes the source callsign, SSID, latitude, longitude, digipeater path, APRS symbol, and comment without containing a second transmitter. [GeoNav](./App-GeoNav) also uses this latitude and longitude as its home position, so there is no separate navigation-origin setting. The configuration-proxy service first appeared in `v6.2.0`; the current APRS Edit `v1.2` build also uses API-level-3 hand-off and therefore requires firmware `v6.3.0`. Install a matching APRS TX before launching the editor; if the target app or firmware does not support profile updates, APRS Edit remains read-only and reports the mismatch.

| Key | Action |
| --- | --- |
| `UP/LEFT` or `DOWN/RIGHT` | Select a profile field; hold to repeat |
| `M` | Open the selected editor; validate the draft and return to the field list |
| `EXIT` in an editor | Discard that field's draft |
| `EXIT` in the field list | Save a changed profile; return directly to APRS TX when opened from TX, otherwise exit |

The callsign and comment use multi-tap text entry. `*` changes the input mode, a long number-key press inserts its digit, `F` deletes, and the navigation keys move the cursor. An empty callsign displays `AUTO` and falls back to CHIRP `Message Line 1`. Coordinates use number keys and `*` for the hemisphere; paths are `DIRECT`, `WIDE1-1`, `WIDE1-1,WIDE2-1`, and `ARISS`; the symbol editor includes 48 graphical choices. `ARISS` selects the ISS digipeater path—use it with the published `145.825 MHz` packet frequency during a pass, and remember that the digipeater is not always active. The comment editor accepts up to 64 displayed characters and `PTT` opens the custom and predefined-message choices.

`ARISS` requires compatible APRS Edit and APRS TX profile versions. The direct edit round trip requires firmware `v6.3.0` plus matched APRS TX `v1.7` / APRS Edit `v1.2` or later: TX passes a hand-off request to the editor, the loader commits the staged profile on exit, and TX is relaunched with the rebuilt frame. If the installed APRS TX uses an incompatible profile format, APRS Edit reports `TX/FW MISMATCH` / `UPDATE REQUIRED` instead of saving it.

## Related pages

* [APRS TX](./App-APRS-TX)
* [GeoNav](./App-GeoNav)
* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
* [UV Studio](./UV-Studio#apps-labs)
* [Recent changes](./Recent-changes)

