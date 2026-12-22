> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/UV-Studio/).

# UV Studio

UV Studio is the browser-based companion for F4HWN firmware on the UV-K1 and UV-K5 V3. It shows the radio screen, flashes the firmware, installs apps, and backs up or restores the radio. It also supports the UV-K10 Pro and detects the connected radio by itself; this page describes its use with the UV-K1 and UV-K5 V3.

Open it here:

[https://armel.github.io/uvstudio/](https://armel.github.io/uvstudio/)

UV Studio communicates directly with the radio through the `Web Serial` API. Radio data is handled locally in the browser; no application installation, server account, or cloud upload is required.

> [!IMPORTANT]
> UV Studio refuses a firmware image made for the other radio family. Do not try to work around this check: a UV-K10 Pro image cannot run on a UV-K1 or UV-K5 V3.

## Version status

UV Studio `v3.x` supports firmware `v8.0.0`. Compared with the versions made for firmware v7:

* the radio is detected automatically, and the firmware and app catalogs match it
* external-Flash backup, restore, and factory reset work with the normal `Fusion` firmware; there is no `Service` edition to install first
* apps share a pool of pages instead of 64 fixed slots
* all the official apps can be installed at once, and a `Community` tab lists apps written by other users

## Requirements

You need:

* a Quansheng UV-K1 or UV-K5 V3
* a `USB-C` cable that carries data, not only power, or a compatible Baofeng/Kenwood-style double-jack USB-to-Serial cable
* a desktop browser with `Web Serial` support, such as Chrome, Brave, Edge, Opera, or Firefox 151+

A downloaded copy of the complete UV Studio source tree can also be opened locally. It is a static HTML/CSS/JavaScript application and does not require a build step or local web server.

## Feature and radio-mode summary

| Tool | Required radio state | Firmware requirement |
| --- | --- | --- |
| Live Viewer and live RF Log | normal startup | compatible Viewer/RF Log support |
| Flash Firmware | `DFU` / flash mode | none |
| Calibration, Boot Logo, RF Log export | normal startup | compatible F4HWN firmware |
| Firmware Slots | normal startup | `v8.0.0` or newer |
| Apps | normal startup | `v8.0.0` or newer |
| External Flash backup/restore | normal startup | `v8.0.0` or newer |
| Factory software restoration | normal startup, then DFU when prompted | `v8.0.0` or newer for the first stage |

To enter `DFU` mode, switch the radio off, hold `PTT`, and switch it on while continuing to hold `PTT`. Release `PTT`, then connect or reconnect the data cable. No side key is required.

## What UV Studio can do

UV Studio provides:

* a real-time `128x64` radio display
* virtual UV-K1 and UV-K5 keypads with short and long presses
* a detachable keypad window and a radio restart control
* radio-screen screenshots and adjustable LCD rendering
* live RF activity, session markers, filters, and analytics
* export of stored RF Log activity to CSV
* firmware installation from the official stable catalog or a local `.bin` file
* direct download of the matching CHIRP driver for stable versioned F4HWN firmware
* installation, validation, naming, updating, erasure, and configuration reset of Multiboot firmware slots
* installation, updating, and removal of overlay apps from the official catalog, the community, or local `.app` files
* calibration backup and restore
* custom boot-logo download, preview, conversion, and upload
* external-Flash backup, restore, and guided factory-software recovery
* light and dark themes and translations in ten languages

UV Studio owns the serial connection globally. It prevents two operations from using the port at the same time and keeps or re-establishes the connection when switching between compatible normal-mode tools.

## Live Viewer

The Live Viewer mirrors the radio display and provides a virtual keypad.

1. Start the radio normally.
1. Connect the radio to the computer.
1. Open `Live Viewer`, select the UV-K1 or UV-K5 keypad, and click `Connect`.
1. Choose the radio serial port.
1. Use the virtual keypad or computer keyboard.
1. Click `Disconnect` before unplugging the cable.

The toolbar can restart the connected radio, capture a screenshot, change the simulated LCD appearance, and detach the keypad into a floating window. The built-in `Help` panel lists all keyboard shortcuts; common controls include arrow keys for navigation, digits for short presses, `Shift` plus a key for a long press, `Enter` or `M` for Menu, `Esc` for Exit, and `F1` / `F2` for the side buttons.

> [!IMPORTANT]
> Viewer control cannot start a transmission. The displayed `PTT` is unavailable and UV Studio is not a remote-TX tool.

## RF Log

Set `RfLog` to `ON` in the radio menu first. UV Studio then displays live RX and TX sessions with:

* direction, frequency, and channel information
* session duration
* RX signal level or TX power
* battery voltage
* `ALL`, `RX`, and `TX` filters
* activity, airtime, frequency, session, and battery analytics

The separate `Export RF Log` tool reads up to the latest `512` stored activities and power-on markers and creates `rf-log.csv`. Keep the radio in normal mode. If channel names or configuration-bank information are wrong, update to the current firmware.

## Flash Firmware

> [!WARNING]
> Flashing an incompatible or corrupted image can leave the radio unusable. Confirm the model and bootloader compatibility, make a calibration backup, and keep the cable connected until the operation finishes.

The firmware catalog contains the official `Fusion` edition for the detected radio. It does not offer development builds or stock Quansheng firmware; stock firmware is installed only by the guided [factory software restoration](#factory-software-restoration-v160). A local `.bin` file remains available when the catalog cannot be loaded or when using a custom build.

1. Start the radio in `DFU` mode.
1. Open `Flash Firmware`.
1. Select the correct catalog entry or choose a compatible local `.bin` file.
1. Click `Flash firmware` and select the serial port.
1. Wait for the firmware write to finish and for the radio to restart.
1. Leave the cable connected. UV Studio reconnects in normal mode and installs the matching firmware assets.
1. If the automatic second stage is interrupted, reconnect normally and select `Install firmware assets`.

### Firmware assets

The firmware `.bin` package contains the executable firmware plus an asset pack and a small trailer that identifies both. Fonts, menu text, QR codes, and other read-only resources are stored in a `16 KiB` asset zone associated with the Main firmware or the selected Multiboot slot. UV Studio checks the build identifier, size, and CRC before installing them.

Firmware and assets must match. Do not disconnect the cable after the DFU write simply because the radio has restarted; wait for UV Studio to complete the normal-mode asset stage. A radio can boot without the pack, but text or screens that depend on those resources will be unavailable or incorrect.

When a stable versioned F4HWN build is selected, UV Studio offers the shared CHIRP driver published for that firmware version. Local development and stock images do not use that automatic driver link.

## Firmware Slots

UV Studio manages user slots `1` to `4` in external Flash. The protected `Main` backup is maintained by the firmware and is intentionally not exposed as a writable slot. Each firmware location also has its own matching `16 KiB` asset zone.

To install another firmware:

1. Start the radio normally.
1. Open `Firmware Slots` and refresh the table.
1. Select an image from the catalog or load a local `.bin` package.
1. Choose slot `1` to `4` and enter a display name or modify the pre-filled display name, up to `15` characters.
1. Select `Write to slot`, confirm, and wait for the firmware and its matching assets to be written and verified.

Each populated slot has two independent maintenance actions:

* `Erase FW` removes the stored firmware image but does not reset that slot's configuration bank.
* `Reset config` erases the channels and settings bank associated with that slot but leaves its firmware image installed.

After the table is refreshed, UV Studio compares each recognized F4HWN slot with the latest stable catalog build for the same edition. The `Update` column shows `Up to date` when the versions match, or offers `Update to v…` when a newer build is available. Updating downloads that catalog image and runs the normal confirmed erase, write, and full-CRC verification flow; it does not reset the slot's configuration bank.

See [Multiboot and Multiconfig](./Multiboot-and-Multiconfig) for `Main`, slot selection, configuration banks, `SetCfg`, and recovery behavior.

## Apps

The `Apps` view manages the overlay apps. They share `768 KiB` of external Flash, cut into pages of `4 KiB`; up to 96 apps can be installed as long as pages are left.

1. Start the radio normally and open `Apps`.
1. Let UV Studio refresh the installed-app inventory and detect the compatible catalog.
1. Open `Catalog`, then search or filter by `Radio & signals`, `Tools`, `Games`, `Demos`, or `Other`.
1. Select `Install` on an app, or install all the official apps at once; alternatively, load a local `.app` file.
1. On the radio, use `F + 7`, select the app, and press `M`.

The `Installed` view shows app names, versions, sizes, validation state, installed count, and remaining capacity. UV Studio compares each app with the detected firmware's catalog and offers a direct update when a newer compatible build exists. An app built for another firmware ABI/API is reported as incompatible instead of being presented as current.

The `Community` tab lists apps written and maintained by other users. They are not reviewed by F4HWN: install them only if you trust their author.

You can reorder or renumber apps to change the radio launcher's order, remove one app, or remove all apps. These operations refresh the radio and browser inventories when complete. Deleting an app frees only its own pages; firmware slots and the rest of external Flash are not touched.

> [!IMPORTANT]
> Overlay apps are tied to the firmware ABI, API level, RAM address, and capabilities. Select the app catalog version matching the installed firmware. Reinstall compatible apps after a firmware update when required.

See [Overlay apps](./Overlay-apps) for loader compatibility and use the [application catalog](./Overlay-applications) to open each app's purpose and controls.

## Choosing the right backup or copy

These operations protect or copy different parts of the radio and are not interchangeable:

| Operation | What it contains | Best use | Calibration behavior |
| --- | --- | --- | --- |
| UV Studio `Calibration` | device-specific RF and hardware calibration | essential safety backup for one radio | explicitly reads or restores calibration; use only with the same radio |
| CHIRP radio image | channels plus settings understood by that driver version | editing and migrating memories/settings | not a replacement for a calibration backup |
| UV Studio `External Flash` | raw `2 MiB` external-Flash image, including configurations, slots, apps, logs, logo, and calibration data in the backup file | complete file backup and recovery | restoration deliberately preserves the calibration already present on the target radio |
| AirCopy memory or `Settings` | selected memory banks and/or compatible radio settings | synchronizing selected data between two radios | does not copy hardware calibration |
| AirCopy `FLASH 2M` | external Flash cloned directly over a cable | making another radio's shared external-Flash state match the source | excludes and preserves the target radio's calibration sector |

For routine upgrades, make at least a calibration backup and a CHIRP image. Use the full external-Flash backup before experimenting with Multiboot, app slots, factory recovery, or low-level storage.

## External Flash backup and restore (v1.6.0)

This tool works with the normal `Fusion` firmware.

The `External Flash` view reads or restores the complete `2 MiB` external Flash. This includes configuration banks, firmware slots, apps, the RF log, Multiboot state, boot logo, and other shared data.

### Back up

1. Start the radio normally.
1. Open `External Flash` and select `Back up`.
1. Click `Read external flash` and choose the serial port.
1. Wait for the complete chip to be read; this can take several minutes.
1. Download `external-flash.bin`.

The backup is exactly `2 MiB`. Store it safely: it contains radio configuration and device-specific calibration data.

### Restore

1. Start the radio normally.
1. Open `External Flash` and select `Restore`.
1. Choose a complete `2 MiB` backup created by this tool.
1. Click `Restore external flash` and confirm the destructive operation.
1. Keep the radio powered and connected until verification completes and the radio reboots.

UV Studio refuses files that are not exactly `2 MiB`. It works sector by sector in `4 KiB` units and never erases or writes the device-specific calibration sector. With current firmware it compares CRC32 values, skips sectors that are already identical, writes only the remaining sectors, and verifies each one. It falls back to a direct byte comparison when the CRC command is unavailable.

> [!WARNING]
> Restoration replaces almost all external-Flash content, including settings, logs, logo, apps, firmware slots, and Multiboot state. The calibration sector of the receiving radio is preserved, so a full backup from one radio is not a method for copying that radio's calibration to another.

For a direct radio-to-radio copy of external Flash, see the separate cable-only `FLASH 2M` function in [AirCopy](./AirCopy#external-flash-cloning).

## Factory software restoration (v1.6.0)

The `Factory reset` view is a guided two-stage recovery for returning a UV-K1 or UV-K5 V3 to the original Quansheng software:

1. Start the radio normally.
1. Open `Factory reset` and select the exact model: `UV-K1` or `UV-K5 V3`.
1. Confirm the warning. UV Studio loads the matching reconstructed factory external-Flash image and stock firmware, then verifies their size and SHA-256 before writing anything.
1. UV Studio restores and verifies the external Flash while preserving the device-specific calibration sector.
1. When prompted, switch the radio off and enter `DFU` mode. Do not start it normally between the two stages.
1. Select `Continue in DFU`; UV Studio installs the matching stock firmware automatically.

The stock versions are `v7.03.01` for the UV-K1 and `v7.00.11` for the UV-K5 V3.

> [!WARNING]
> This is a destructive software restoration. It removes F4HWN settings, Multiboot state, firmware slots, overlay apps, RF logs, and the custom logo. The external image is a reconstructed factory state, not an untouched physical dump. Select the correct model and do not interrupt either stage.

## Calibration

Calibration is device-specific. Create a backup before firmware experiments or low-level maintenance, and name the file with the radio model or serial number so backups are not mixed between devices.

To back it up:

1. Start the radio normally.
1. Open `Calibration` and select `Back up`.
1. Click `Read calibration data`.
1. Download `calibration.dat`.

To restore it:

1. Start the same radio normally.
1. Open `Calibration` and select `Restore`.
1. Choose its `calibration.dat` file.
1. Click `Restore calibration data` and wait for completion.

> [!WARNING]
> Restore only the calibration belonging to that radio unless you fully understand the consequences.

## Boot Logo

Compatible builds can use a custom `128x64` monochrome image at startup or as a screen saver.

To upload a logo:

1. Start the radio normally.
1. Open `Boot Logo` and select `Upload`.
1. Choose an image in a common format such as PNG, JPEG, or BMP.
1. Adjust `Threshold` and `Invert colors` while checking the preview.
1. Select `Upload logo to radio`.
1. Choose `LOGO` in `POnMsg`, or a compatible logo mode in `SetSav`.

The `Download` tab reads the current image, previews it, and saves it as `logo.png`.

## Troubleshooting

If UV Studio cannot communicate with the radio:

* confirm that the selected operation uses the correct normal or DFU startup mode
* disconnect the cable, restart the radio in that mode, reconnect it, and select the serial port again
* close other programs or browser tabs that may own the serial port
* verify that the cable carries data and is fully inserted
* check that the radio runs `v8.0.0` or newer

The expandable `Console` records protocol and operation details that can help identify an unsupported command, timeout, validation failure, or wrong file.

## Related pages

* [Getting started](./Getting-started)
* [Recent changes](./Recent-changes)
* [Programming with CHIRP](./Programming-with-CHIRP)
* [Multiboot and Multiconfig](./Multiboot-and-Multiconfig)
* [Overlay apps](./Overlay-apps)
* [Application catalog](./Overlay-applications)
* [AirCopy](./AirCopy)
* [Menu](./Menu)
* [Advanced features](./Advanced-features)
* [Troubleshooting](./Troubleshooting)
