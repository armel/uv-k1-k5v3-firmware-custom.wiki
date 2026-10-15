> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-Spectrum3D/).

# Spectrum3D

This page documents the `Spectrum3D` overlay application for the experimental `Labs` edition. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps-labs), then launch it from `F + 7`.

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 or `LEFT` / `RIGHT` on UV-K1. In the controls below, `UP/LEFT` and `DOWN/RIGHT` refer to these equivalent keys.

`Spectrum3D` turns the live spectrum around the selected receive VFO into a scrolling 3D ridge-line landscape. Each 64-point sweep adds a new line, with signal peaks appearing as mountains. Four spans are available, from `±200 kHz` to `±1.6 MHz`, and the frequency and viewing angle can be adjusted while the display runs.

| Key | Action |
| --- | --- |
| `UP/LEFT` or `DOWN/RIGHT` | Move the center frequency up/down by one spectrum point; hold to repeat |
| `1` / `F`, then `1` | Move the center frequency up/down by `6.25 kHz` |
| `3` / `F`, then `3` | Select a wider/narrower span |
| `4` / `6` | Rotate the landscape left/right |
| `2` / `8` | Increase/decrease the viewing pitch |
| `5` | Reset the viewing angle |
| `0` | Enable or disable automatic listening to the strongest detected peak |
| `*` | Cycle the landscape speed (`1`, `2`, or `4` sweeps per line) |
| `M` | Hold or resume the spectrum |
| `EXIT` | Exit the application |

When listening is enabled, a speaker icon appears in the status line. The app refines the strongest peak's frequency, plays it through the radio, and resumes sweeping after the signal fades. The landscape continues advancing from that signal while it is being heard. Starting the screen saver pauses both sweeping and audio until wake-up.

The span, landscape speed, yaw, and pitch are saved between launches. Spectrum3D keeps its sweep inside the receiver's supported frequency regions and restores the normal receiver settings when it exits.

## Related pages

* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
* [UV Studio](./UV-Studio#apps-labs)
* [Recent changes](./Recent-changes)

