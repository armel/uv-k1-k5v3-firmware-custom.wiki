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

If you need to view or control the radio from a browser, inspect RF activity, flash firmware, back up calibration, or upload a custom boot logo, use [UV Studio](./UV-Studio). If you prefer programming memories from a computer, use the dedicated `CHIRP` driver provided with each firmware release. See [Programming with CHIRP](./Programming-with-CHIRP) for the complete workflow.

In this wiki, `F` is the `#` key.

If you already know the firmware, see [Recent changes](./Recent-changes).

> [!WARNING]
> Do not use Quansheng CPS. It overwrites custom settings.

## Install the firmware

Firmware `v8.0.0` has one official edition, `Fusion`. Install it with [UV Studio](./UV-Studio), which writes the firmware image and its matching assets (fonts, menu text, icons).

1. Make sure the file is for the `UV-K1` and `UV-K5 V3`. Both radios use the same file. It does not work on a UV-K10 Pro or on a UV-K5 V1 / V2.
1. Switch the radio off, then switch it on while holding `PTT` to enter flash mode (DFU).
1. Connect the USB-C cable and follow UV Studio.
1. Once the firmware runs, back up your calibration data with UV Studio.

> [!CAUTION]
> The calibration data are specific to each radio. Keep the backup in a safe place, and never write the calibration of another radio.

FoxHunt, Beacon, Beam, AirCopy, APRS, the decoders, the games and the other optional tools are separate overlay apps, installed with UV Studio. Open the Apps menu with `F` + `7`.

Multiboot can keep several firmware versions and configurations on the same radio. Each firmware slot has its own assets, so always install the image and its assets together.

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

Current firmware supports `24` scan lists, `ALL`, and a configurable `MIX` mode that scans several selected lists together.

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

The `UV-K1` and the `UV-K5 V3` run the same firmware. The difference you notice is the pair of navigation keys:

* `UV-K1`: `LEFT` / `RIGHT`
* `UV-K5 V3`: `UP` / `DOWN`

The firmware cannot tell the two radios apart by itself. The hidden menu item `SetNav` gives the direction of these keys. The default is the UV-K1 layout, so set it once on a UV-K5 V3. See [Menu](./Menu#hidden-menu).

This wiki often writes `UP` / `DOWN` for both. On a UV-K1, `LEFT` is `UP` and `RIGHT` is `DOWN`.

## Main keypad shortcuts

| Key | Long press | `F` + key |
| --- | --- | --- |
| `1 BAND` | next band, or copy the channel to the VFO | same |
| `2 A/B` | switch between VFO A and VFO B | same |
| `3 VFO/MR` | switch between frequency mode and channel mode | same |
| `4 FC` | frequency copy | same |
| `5 NOAA` | scan range, or scan list of the channel | spectrum analyzer |
| `6 H/M/L` | output power | same |
| `7 VOX` | VOX on or off | Apps menu |
| `8 R` | reverse | backlight on demand |
| `9 Call` | call channel | normal backlight |
| `0 FM` | broadcast FM | same |

See [Button functions](./Button-functions) for the details, the side buttons, and the programmable shortcuts.

## Core concepts

These terms appear throughout the wiki:

* `VFO mode`: you type frequencies directly and adjust live settings before saving them
* `Channel mode` / `memory mode`: you browse saved memory channels
* `Main VFO`: the active upper or lower line, marked by `►`
* `Menu category`: the first level of the menu; `All` shows every item in one list, with global numbering
* `F Lock`: the main TX band plan
* `TXLock`: an extra per-channel TX permission when a frequency is outside the selected `F Lock` plan
* `Scan list`: one of the `24` memory-scan groups, or `ALL`
* `MIX`: a scan mode that combines a saved selection of lists `01` to `24`
* `ScnRng`: scans only between the frequencies currently loaded into the two VFOs
* `SetOff`: inactivity timeout before deep sleep
* `POnMsg`: startup display mode, including the optional custom boot logo
* `Multiboot`: keeps `Main` plus four additional compatible firmware images in external Flash
* `Config bank`: the isolated channels/settings profile paired with a Multiboot slot by default
* `SetCfg`: changes the config bank without changing the running firmware slot
* `Firmware assets`: fonts, menu text, icons, and QR data stored in a 16 KiB external-Flash zone matched to each firmware slot
* `Overlay app`: a small `.app` program loaded from external Flash into a 4 KiB RAM workspace when launched
* `App pool`: the 768 KiB of external Flash that holds the installed apps, up to 96 of them
* `SetNav`: the hidden menu item that matches the navigation keys to your radio, UV-K1 or UV-K5 V3
* `MyCall`: your station callsign, shared by the apps
* `MO`, `DW`, `DR`, `XB`, `FR`, `FW`: `RxMode` abbreviations shown in the status bar; `FR` and `FW` add the configured priority channels to the two-VFO receive cycle

## Where to go next

* [Radio operation](./Radio-operation) for VFO/channel usage, status bar, `F Lock`, `TXLock`, and sleep behavior
* [Recent changes](./Recent-changes) for the main user-visible changes in recent releases
* [UV Studio](./UV-Studio) for live viewing, RF activity, firmware-and-asset flashing, Multiboot slots, overlay apps, calibration, boot logos, and external-Flash recovery tools
* [Multiboot and Multiconfig](./Multiboot-and-Multiconfig) for firmware slots, the startup selector, configuration banks, and `SetCfg`
* [Overlay apps](./Overlay-apps) for installing and launching apps
* [Programming with CHIRP](./Programming-with-CHIRP) for computer programming with the dedicated driver included in each release
* [Scanning](./Scanning) for frequency scan, memory scan, `ScnRng`, and DCS / CTCSS scanning
* [Menu](./Menu) for every menu item and the hidden menu
* [Button functions](./Button-functions) for shortcuts, long presses, and programmable keys
* [FoxHunt](./Fox-Hunt) for receive-only signal-strength-assisted direction finding
* [Beacon](./Beacon) for the independent periodic Morse transmitter
* [AirCopy](./AirCopy) for radio-to-radio memory and settings transfer
* [Advanced features](./Advanced-features) for RescueOps, Resume Mode, and other specialized features
* [Spectrum analyzer](./Spectrum-analyzer) for bandscope-style scanning
* [Broadcast FM overlay app](./FM-broadcast-radio-receiver) for installation and use
* [Troubleshooting](./Troubleshooting) for common problems and quick checks
