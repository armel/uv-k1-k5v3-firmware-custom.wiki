> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/Overlay-apps/).

# Overlay apps

Overlay apps are small `.app` programs stored in external Flash and loaded into a dedicated `4 KiB` RAM workspace only when launched. They let the experimental `Labs` edition add tools, radio modes, visual demos, and games without permanently fitting every app into the firmware's internal Flash.

> [!WARNING]
> Overlay apps are an experimental `v6.0.0` feature. At present, only the `Labs` edition contains the app loader. Apps are tied to a firmware ABI, API level, RAM address, and optional resident capabilities; update or reinstall an app if the radio reports a compatibility error.

## How the platform works

The current `v6.2.0` development firmware provides `48` external-Flash app slots; the published `v6.1.0` Labs release provides `16`. Each `8 KiB` slot contains a header sector with up to `3.75 KiB` of read-only assets, plus app code of at most `4 KiB`. Before an app runs, the loader checks:

* the app file/header format and committed state
* the required ABI and minimum API level
* the code size and RAM link address
* the app's required resident firmware capabilities
* the assets' integrity checksum and a CRC-32 of the code after it has been loaded into RAM

The internal firmware Flash is never rewritten when an app is installed, launched, or deleted. A bad or incompatible app is refused cleanly instead of being executed.

The current development collection includes radio, data, and diagnostic tools such as `Broadcast FM`, `FoxHunt`, `Beacon`, `Beam`, `Sig Finder`, `EPIRB 406`, `ACARS RX`, `ATIS RX`, `POCSAG RX`, `Sonde M20`, `APRS TX`, `APRS Edit`, `APRS RX`, `APRS DIGI`, `ToneCall`, `CW Decode`, `CW Keyer`, `SSTV`, `SystemInfo`, `Flash Map`, and `Spectrum3D`, plus games and visual demos. See [Overlay applications](./Overlay-applications) for their purpose and controls. Availability depends on the app binaries distributed for the selected firmware version and on the capabilities compiled into the running Labs firmware; development apps may not be present in the latest stable catalog.

## Installing an app with UV Studio

1. Start the radio normally with the `Labs` edition.
1. Connect it to a desktop browser with a supported USB data connection.
1. Open [UV Studio](https://armel.github.io/uvstudio/) and select `Apps` (`Labs only`).
1. Select the firmware version and a compatible app from the official catalog, or choose a local `.app` file.
1. Choose the target app slot.
1. Select `Install app` and wait for writing and verification to complete.

UV Studio can refresh the slot table, show each app's name, version, size, and status, and delete an app without touching the rest of the radio. It detects the running Labs version and checks installed apps against that version's official catalog. The `Update` column marks matching apps `Up to date`, offers `Update to …` for an older catalog build, and reports an app built for another Labs firmware version as incompatible.

Selecting `Update to …` downloads the compatible catalog file and runs the normal verified installation flow. When an app is updated in place, its small per-app settings block is preserved and returned only to an app with the same name. Deleting an app also leaves this tagged settings block available for a later reinstallation of that app. Installing a different app in the slot does not expose the retained settings and starts the replacement app with its own defaults.

The current development slots are numbered `1` to `48` in UV Studio; older firmware reports its smaller slot table. The on-radio development launcher hides empty slots and lists the installed apps in slot order.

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

## Building apps from source

Developers can build the apps present in the firmware repository with:

```sh
./compile-app.sh
./compile-app.sh All
./compile-app.sh fm foxhunt
```

Generated `.app` files are placed in `build/Apps/`. Each app is linked at the firmware's configured overlay address and packed with its metadata and CRC. Rebuild apps when the ABI, API, required capabilities, or overlay address changes.

## Related pages

* [Overlay applications](./Overlay-applications)
* [UV Studio](./UV-Studio#apps-labs)
* [Multiboot and Multiconfig](./Multiboot-and-Multiconfig)
* [Button functions](./Button-functions)
* [Recent changes](./Recent-changes)
* [Advanced features](./Advanced-features)
