> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/Getting-started/).

# Getting started

This page is a quick orientation guide for first-time users of the firmware. It does not replace the full documentation, but it should help you find the right page faster and avoid the most common mistakes.

## First 5 minutes

If you only want to program a frequency, test the radio, and save it:

1. Select the active VFO with `F` + `2 A/B`.
1. Switch that VFO to `frequency mode` with `F` + `3 VFO/MR`.
1. Enter a frequency with the keypad.
1. Open the menu with `M`, choose `Channels` (or `All`), and adjust the basic items you need (`Step`, `Power`, tones, offset, bandwidth, `Mode`, `TXLock`).
1. Save the setup with `ChSave` if you want to keep it as a memory channel.
1. Switch back to `channel mode` with `F` + `3 VFO/MR` when you want to browse saved channels.

If you need to view or control the radio from a browser, inspect RF activity, flash firmware, back up calibration, or upload a custom boot logo, use [UV Studio](./UV-Studio). It combines K5Viewer and UVTools2 in one interface. If you prefer programming memories from a computer, use the `CHIRP` driver provided with each firmware release. See [Programming with CHIRP](./Programming-with-CHIRP) for the dedicated `Fusion` workflow.

If you already know the firmware and want the `v5.9.0` highlights or a preview of `v6.0.0`, see [Recent changes](./Recent-changes).

> [!WARNING]
> Do not use Quansheng CPS. It overwrites custom settings.

## Common tasks

### Start scanning frequencies

1. Switch a VFO to `frequency mode`.
1. Set the starting frequency.
1. Set the frequency step with menu `Step`.
1. Long-press `* SCAN`.

For a limited scan range, load the lower and upper limits into the two VFOs, long-press `5 NOAA` to enable `ScnRng`, then long-press `* SCAN`.

For the full scan behavior, scan lists, priority scan, and DCS / CTCSS scan, see [Scanning](./Scanning).

### Start scanning memory channels

1. Switch to `channel mode`.
1. Assign channels to a scan list with menu `ScList`, or by long-pressing `5 NOAA`.
1. Long-press `* SCAN`.

The firmware supports `24` scan lists, plus `ALL`.

See [Scanning](./Scanning) for the full scan-list behavior.

### If you cannot transmit

Check these items first:

1. Make sure `Mode` is `FM` and not `AM` or `USB`.
1. Check whether the frequency is inside the selected `F Lock` plan.
1. If the frequency is outside the selected band plan, check whether `TXLock` is set to `OFF`.
1. Look for a small padlock next to the channel or VFO name.

If that still does not explain it, see [Troubleshooting](./Troubleshooting).

### Save battery

The two main menus to know are:

* `BatSav` for the active/sleep ratio during normal operation
* `SetOff` for deep sleep after a period of inactivity

See [Radio operation](./Radio-operation#battery-display-type-and-calibration) for battery display, battery type, and calibration, and [Radio operation](./Radio-operation#about-the-setoff-menu) for the detailed behavior of sleep mode.

## Model differences

This firmware targets the `UV-K1` and `UV-K5 V3`.

The most visible day-to-day difference in the documentation is navigation:

* `UV-K5`: navigation is usually described with `UP` / `DOWN`
* `UV-K1`: navigation is usually described with `LEFT` / `RIGHT`

The hidden-menu option `SetNav` controls this navigation style.

Some screenshots and examples use UV-K5 terminology first, but the same feature usually exists on UV-K1 with the equivalent navigation keys.

## Core concepts

These terms appear throughout the wiki:

* `VFO mode`: you type frequencies directly and adjust live settings before saving them
* `Channel mode` / `memory mode`: you browse saved memory channels
* `Main VFO`: the active upper or lower line, marked by `►`
* `Menu category`: the first menu level in Fusion `v5.9.0`; `All` restores the original flat order and global numbering
* `F Lock`: the main TX band plan
* `TXLock`: an extra per-channel TX permission when a frequency is outside the selected `F Lock` plan
* `Scan list`: one of the `24` memory-scan groups, or `ALL`
* `ScnRng`: scans only between the frequencies currently loaded into the two VFOs
* `SetOff`: inactivity timeout before deep sleep
* `POnMsg`: startup display mode, including the optional custom boot logo
* `Multiboot`: keeps `Main` plus four additional v6-compatible firmware images in external Flash
* `Config bank`: the isolated channels/settings profile paired with a Multiboot slot by default
* `SetCfg`: changes the config bank without changing the running firmware slot
* `Overlay app`: a small Labs-only `.app` program loaded from external Flash into RAM when launched
* `MO`, `DW`, `DWR`, `XB`: `RxMode` abbreviations shown in the status bar

## Where to go next

* [Radio operation](./Radio-operation) for VFO/channel usage, status bar, `F Lock`, `TXLock`, and sleep behavior
* [Recent changes](./Recent-changes) for the main user-visible changes in recent releases and the current development branch
* [UV Studio](./UV-Studio) for live viewing, RF activity, firmware flashing, Multiboot slots, Labs apps, calibration backup/restore, and custom boot logos
* [Multiboot and Multiconfig](./Multiboot-and-Multiconfig) for firmware slots, the startup selector, configuration banks, and `SetCfg`
* [Overlay apps](./Overlay-apps) for installing and launching experimental Labs apps
* [Programming with CHIRP](./Programming-with-CHIRP) for computer programming with the dedicated driver included in each release
* [Scanning](./Scanning) for frequency scan, memory scan, `ScnRng`, and DCS / CTCSS scanning
* [Menu](./Menu) for every menu item and the hidden menu
* [Button functions](./Button-functions) for shortcuts, long presses, and programmable keys
* [Fox Hunt and Beacon](./Fox-Hunt-and-Beacon) for signal-strength-assisted direction finding and the periodic Morse beacon
* [Advanced features](./Advanced-features) for Air Copy, RescueOps, the standalone K5Viewer and UVTools2 tools, Resume Mode, the built-in game, and TX-on-all-bands research features
* [Spectrum analyzer](./Spectrum-analyzer) for bandscope-style scanning
* [FM broadcast radio receiver](./FM-broadcast-radio-receiver) for the broadcast FM feature
* [Troubleshooting](./Troubleshooting) for common problems and quick checks
