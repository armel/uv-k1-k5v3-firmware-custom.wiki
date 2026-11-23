> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/Overlay-apps/).

# Overlay apps

Overlay apps are small `.app` programs stored in external Flash and loaded into a dedicated `4 KiB` RAM workspace only when launched. In firmware `v7.0.0`, the app platform is part of the normal `Fusion` edition. It adds radio tools, decoders, diagnostics, visual demos, and games without permanently fitting every app into the firmware's internal Flash.

> [!IMPORTANT]
> `Labs` was the experimental app edition in v6.x. It is no longer a v7 edition: use `Fusion` for overlay apps. Apps remain tied to a firmware ABI, API level, RAM address, and optional resident capabilities, so install the catalog version that matches the running firmware.

## How the platform works

Fusion `v7.0.0` provides `64` external-Flash app slots. Each `8 KiB` slot contains a header sector with up to `3840 bytes` of read-only assets and app code of at most `4 KiB`. Before an app runs, the loader checks:

* the app file/header format and committed state
* the required ABI and minimum API level
* the code size and RAM link address
* the app's required resident firmware capabilities
* the assets' integrity checksum and a CRC-32 of the code after it has been loaded into RAM

The internal firmware Flash is never rewritten when an app is installed, launched, or deleted. A bad or incompatible app is refused cleanly instead of being executed. The `64` slots are the platform capacity, not a promise that exactly 64 different apps are present in every catalog; the catalog can evolve independently.

Use the [application catalog](./Overlay-applications) to find the available radio, data, diagnostic, game, and visual applications.

### Overlay API v4

Firmware `v7.0.0` extends the append-only overlay API to level 4 while retaining ABI major 1. It keeps the API v3 audio, USB serial, display, VFO staging, and app-to-app hand-off services, and adds resident access used by new apps for memory/scan-list browsing and app-controlled transmit power.

The loader protects against app hand-off loops and cleans up audio capture, serial ownership, staged VFO changes, screen state, and other shared resources when an app exits.

## Installing an app with UV Studio

1. Start the radio normally with the `Fusion` edition.
1. Connect it to a desktop browser with a supported USB data connection.
1. Open [UV Studio](https://armel.github.io/uvstudio/) and select `Apps`.
1. Open `Catalog`; UV Studio detects the connected firmware and selects its compatible app catalog automatically.
1. Search or filter the catalog, then select `Install`. You can also install a local `.app` file.
1. Wait for writing and verification to complete.

The `Installed` view shows app names, versions, sizes, validation state, installed count, and remaining capacity. It offers compatible updates, individual or bulk removal, and app reordering or slot renumbering.

When an app is updated in place, its small per-app settings block is preserved and returned only to an app with the same name. Deleting an app also leaves this tagged settings block available for a later reinstallation. Installing another app in the slot does not expose the retained settings.

The slots are numbered `1` to `64`. The on-radio launcher hides empty slots and lists installed apps in slot order; it refreshes after UV Studio installs or replaces an app.

## Launching an app

1. From the normal radio screen, press `F`, then `7 VOX`.
1. Use `UP` / `DOWN` on UV-K5, or `LEFT` / `RIGHT` on UV-K1, to select an installed app. The active layout follows `SetNav`; hold the key to repeat.
1. Press `M` to run the selected app.
1. Use the controls shown by that app; in most apps, `EXIT` returns to the launcher or normal radio screen.

The v7 launcher also accepts a one- or two-digit slot number for quick selection. Press `*` to switch its secondary column between app version and app size. Empty slots are hidden.

When the radio is switched off while an overlay app is active, v7 can resume that app at the next normal power-on. Hold `EXIT` while powering on to bypass the resume and start on the main screen. The first start after flashing new firmware goes to the main screen so that its matching firmware assets can be installed.

Some apps advertise a normal programmable action such as `FM RADIO`, `FOX HUNT`, `BEACON`, `BEAM`, or `TONE CALL`. In Fusion, the action becomes available when the matching app is installed and valid, and an assigned key or the side-key action picker can launch it directly. If more than one installed app advertises the same action, the lowest-numbered compatible slot is used. Service has no overlay launcher; actions that depend on an installed app display `N/A` if retained in a shared configuration bank.

Immediately before an app starts, the loader pins reception and transmission to the VFO selected by the user. The previous receive, transmit, and dual-watch state is restored after the app exits.

## Compatibility messages

| Radio message | Meaning / action |
| --- | --- |
| `UPDATE APP` | The app format, ABI, size, or link address is incompatible; install the matching v7 app build. |
| `UPDATE FIRMWARE` | The app requires a newer app API; update Fusion. |
| `REINSTALL APP` | The write is incomplete or an asset/code integrity check failed; install the `.app` file again. |
| `NOT SUPPORTED` | The app needs a resident capability that the running build does not include. |
| `NO APP` | The selected slot is empty or has no valid app header. |

After an app exits, the loader restores the selected VFO, receive/dual-watch tuning, backlight handling, and external-Flash cache. Apps that modify supported shared data ask the resident firmware to commit it after the overlay code has stopped running.

Compatible apps can hand off to another installed app with a bounded message. For example, APRS TX opens APRS Edit, EPIRB 406 opens QR Map or Sig Finder, sonde decoders and APRS RX open GeoNav, and Scan 406 opens EPIRB 406 after detecting a burst. Missing or incompatible targets are reported cleanly.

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
* [UV Studio](./UV-Studio#apps)
* [Multiboot and Multiconfig](./Multiboot-and-Multiconfig)
* [Button functions](./Button-functions)
* [Recent changes](./Recent-changes)
* [Advanced features](./Advanced-features)
