> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/Overlay-apps/).

# Overlay apps

Overlay apps are small programs that you install in the radio's external Flash. They add radio tools, decoders, diagnostics, demos, and games without taking room in the firmware. The [application catalog](./Overlay-applications) lists them.

> [!IMPORTANT]
> Apps built for firmware v7 do not run on `v8.0.0`. Install the v8 version of your apps after the update.

## Installing apps

1. Start the radio normally and connect it to the computer.
1. Open [UV Studio](https://armel.github.io/uvstudio/) and select `Apps`.
1. Open `Catalog`. UV Studio detects the radio and the firmware, and shows the matching apps.
1. Select `Install` on an app, or install all the official apps at once.

You can also install a local `.app` file, or an app from the `Community` tab. Community apps are written by their authors and not reviewed by F4HWN: install them only if you trust the author.

The `Installed` view shows the apps, their versions and sizes, and the room left. There you can update, reorder, renumber, or remove them.

When you update an app, its settings are kept. They also remain after you remove the app, and only an app of the same name can read them. A history, such as the messages of ACARS RX or POCSAG RX, is erased by an update.

## Launching an app

1. Press `F`, then `7`.
1. Select an app with the navigation keys, or type its number.
1. Press `M`.

![App launcher with the size of each app](images/launcher-size.png)

`*` switches the right column between size and version:

![App launcher with the version of each app](images/launcher-version.png)

In most apps, `EXIT` returns to the launcher or the main screen.

Some apps also answer an action that you can assign to a key, such as `FM RADIO`, `FOX HUNT`, `BEACON`, `TONE CALL`, or `RF LOG`. The action shows `N/A` until the app is installed. If two apps answer the same action, the one with the lowest number opens. See [Button functions](./Button-functions#custom-button-functions).

While an app runs, reception and transmission stay on the VFO you selected. The dual-watch state comes back when the app closes.

### Resuming an app

If you switch the radio off inside an app, that app opens again at the next power-on. Hold `EXIT` while switching on to go to the main screen instead. The first start after a firmware update always goes to the main screen.

## Room for apps

The apps share a pool of `768 KiB` in external Flash, cut into 192 pages of `4 KiB`. There is no fixed slot size any more: each app takes the pages it needs, wherever they are free.

| App | Pages |
| --- | --- |
| small app | 2 (one for the header and data, one for the code) |
| app with a history, such as ACARS RX | 4 |
| large app, such as APRS or Spectrum | as many as its code needs |
| Bad Apple | about 46 |

You can install up to 96 apps, as long as pages are left. All the official apps fit together.

An app runs in a `4 KiB` area of RAM. Large apps are *paged*: they load the part they need at each moment. [Writing an overlay app](./Writing-an-overlay-app) explains how this works.

## Compatibility messages

The radio checks an app before running it: format, version of the interface, size, and integrity of the code and data. An app that does not pass is refused.

| Radio message | Meaning / action |
| --- | --- |
| `UPDATE APP` | The app was built for another firmware generation. Install its v8 version. |
| `UPDATE FIRMWARE` | The app needs a newer firmware. |
| `REINSTALL APP` | The app is incomplete or damaged. Install it again. |
| `NOT SUPPORTED` | The app needs a function that this firmware does not include. |
| `NO APP` | There is no valid app at this number. |

Apps can open each other. For example, Sonde and APRS open GeoNav, EPIRB 406 opens QR Map or Sig Finder, and Scan 406 opens EPIRB 406. Install both apps to use such a link.

## API levels

The API level is the list of services that the firmware offers to apps. Each level keeps the previous ones. Firmware `v8.0.0` offers level 5, which adds paged apps, record logs, the shared `MyCall` callsign, the K-plug serial port, and protected access to the external Flash.

To write your own app and share it, see [Writing an overlay app](./Writing-an-overlay-app).

## Related pages

* [Application catalog](./Overlay-applications)
* [Writing an overlay app](./Writing-an-overlay-app)
* [UV Studio](./UV-Studio#apps)
* [Button functions](./Button-functions)
* [Recent changes](./Recent-changes)
