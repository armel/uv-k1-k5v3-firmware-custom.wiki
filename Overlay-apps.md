> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/Overlay-apps/).

# Overlay apps

Overlay apps are small `.app` programs stored in external Flash and loaded into a dedicated `4 KiB` RAM workspace only when launched. They let the experimental `Labs` edition add tools, radio modes, visual demos, and games without permanently fitting every app into the firmware's internal Flash.

> [!WARNING]
> Overlay apps are an experimental `v6.0.0` feature. At present, only the `Labs` edition contains the app loader. Apps are tied to a firmware ABI, API level, RAM address, and optional resident capabilities; update or reinstall an app if the radio reports a compatibility error.

## How the platform works

The stable `v6.3.0` Labs firmware provides `48` external-Flash app slots, first introduced in `v6.2.0` and up from `16` in `v6.1.0`. Each `8 KiB` slot contains a header sector with up to `3.75 KiB` of read-only assets, plus app code of at most `4 KiB`. Before an app runs, the loader checks:

* the app file/header format and committed state
* the required ABI and minimum API level
* the code size and RAM link address
* the app's required resident firmware capabilities
* the assets' integrity checksum and a CRC-32 of the code after it has been loaded into RAM

The internal firmware Flash is never rewritten when an app is installed, launched, or deleted. A bad or incompatible app is refused cleanly instead of being executed.

The current `v6.3.0` catalog contains `44` applications. The release initially contained `40`; subsequent compatible catalog updates added `CW Trainer`, `GeoNav`, `QR Map`, and `Sonde MRZ`. Use the [application catalog](./Overlay-applications) to find all radio, data, diagnostic, game, and visual applications and open their purpose and controls. Availability depends on the app binaries distributed for the selected firmware version and on the capabilities compiled into the running firmware.

### Overlay API v3

Firmware `v6.3.0` raises the append-only overlay API from level 2 to level 3 while retaining ABI major 1. Existing apps that only require an earlier API level remain compatible. API level 3 adds resident services for direct RX-audio capture, the precise `48 MHz` cycle counter, integer and frequency formatting, USB-C serial communication, quiet transmitter preparation, page-level and paced LCD output, K5Viewer updates independent of LCD writes, deferred VFO changes, and app-to-app hand-off with a bounded message.

These services are used by the new decoders, KISS TNC, the split CW USB input app, and the AF Scope / AF Spectro pair. The loader protects against app hand-off loops and cleans up audio capture, serial ownership, staged VFO changes, screen state, and other shared resources when an app exits.

## Installing an app with UV Studio

1. Start the radio normally with the `Labs` edition.
1. Connect it to a desktop browser with a supported USB data connection.
1. Open [UV Studio](https://armel.github.io/uvstudio/) and select `Apps` (`Labs only`).
1. Open `Catalog`; UV Studio detects the connected firmware and selects its compatible app catalog automatically.
1. Search or filter the catalog, then select `Install`. You can also install a local `.app` file.
1. Wait for writing and verification to complete.

UV Studio v1.9.0 or newer separates the `Installed` and `Catalog` views. It shows the installed-app count and slot-capacity gauge, supports search and category filters, and displays descriptions, authors, versions, code/assets sizes, and compatibility. It detects the running Labs version and checks installed apps against the matching official catalog. The `Installed` view offers direct updates, individual or bulk removal, and app reordering or slot renumbering so the launcher order can be changed without reinstalling every app.

Selecting an update downloads the compatible catalog file and runs the normal verified installation flow. When an app is updated in place, its small per-app settings block is preserved and returned only to an app with the same name. Deleting an app also leaves this tagged settings block available for a later reinstallation of that app. Installing a different app in the slot does not expose the retained settings and starts the replacement app with its own defaults.

The `v6.2.0` and `v6.3.0` slots are numbered `1` to `48`; older firmware reports its smaller slot table. The on-radio launcher hides empty slots and lists the installed apps in slot order. It refreshes after UV Studio installs or replaces an app.

## Launching an app

1. From the normal radio screen, press `F`, then `7 VOX`.
1. Use `UP` / `DOWN` on UV-K5, or `LEFT` / `RIGHT` on UV-K1, to select an installed app. The active layout follows `SetNav`; hold the key to repeat.
1. Press `M` to run the selected app.
1. Use the controls shown by that app; in most apps, `EXIT` returns to the app launcher or normal radio screen.

Press `*` in the launcher to switch its secondary column between app version and app size. Empty slots are hidden. The selected app and scroll position are remembered until the radio restarts. The launcher and compatible apps are mirrored in UV Studio.

Some apps can also advertise one of the normal programmable actions: `FM RADIO`, `FOX HUNT`, `BEACON`, `BEAM`, or `TONE CALL`. When the matching app is installed and valid, that action can launch it directly from an assigned key or the side-key action picker. If more than one installed app advertises the same action, the lowest-numbered compatible slot is used. `TONE CALL` appears as `N/A` in Labs until a compatible ToneCall app is installed. In another edition, a `TONE CALL` assignment loaded from a shared configuration bank remains selected and is shown as `N/A`; it is not converted to `NONE`.

Immediately before an app starts, the loader pins both reception and transmission to the VFO selected by the user. This prevents dual watch from leaving a radio app on the other VFO. The previous receive, transmit, and dual-watch state is restored after the app exits.

## Compatibility messages

| Radio message | Meaning / action |
| --- | --- |
| `UPDATE APP` | the app format, ABI, size, or link address is older or incompatible; install a matching app build |
| `UPDATE FIRMWARE` | the app requires a newer app API; update the Labs firmware |
| `REINSTALL APP` | the write is incomplete or an asset/code integrity check failed; install the `.app` file again |
| `NOT SUPPORTED` | the app needs a resident capability that this Labs build does not include |
| `NO APP` | the selected slot is empty or has no valid app header |

After an app exits, the loader restores the selected VFO, receive/dual-watch tuning, backlight handling, and external-Flash cache. Apps that modify supported shared data, such as Broadcast FM presets or Beam channel data, ask the resident firmware to commit it after the overlay code has stopped running.

In `v6.3.0`, an app can also ask the loader to start another installed app and pass it a small message. APRS TX uses this to open APRS Edit and return directly to the rebuilt transmitter profile; AF Scope and AF Spectro use it to switch views while keeping their common audio-path settings. EPIRB 406 can hand a decoded position to QR Map or open Sig Finder on a homing frequency, and the sonde decoders can hand their latest position to GeoNav. `EXIT` in those helper apps can return to the caller. Missing or incompatible target apps are reported without leaving the current app in an undefined state.

## Building apps from source

Developers can build the apps present in the firmware repository with:

```sh
./compile-app.sh
./compile-app.sh All
./compile-app.sh fm foxhunt
```

Generated `.app` files are placed in `build/Apps/`. Each app is linked at the firmware's configured overlay address and packed with its metadata and CRC. Rebuild apps when the ABI, API, required capabilities, or overlay address changes.

To write your own app and share it through UV Studio's Community tab, see [Writing an overlay app](./Writing-an-overlay-app).

## Related pages

* [Application catalog](./Overlay-applications)
* [Writing an overlay app](./Writing-an-overlay-app)
* [UV Studio](./UV-Studio#apps-labs)
* [Multiboot and Multiconfig](./Multiboot-and-Multiconfig)
* [Button functions](./Button-functions)
* [Recent changes](./Recent-changes)
* [Advanced features](./Advanced-features)
