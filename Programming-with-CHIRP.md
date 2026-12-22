> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/Programming-with-CHIRP/).

# Programming with CHIRP

This page explains how to use `CHIRP` with the dedicated driver included with each firmware release.

> [!WARNING]
> Use the `CHIRP` driver from the same firmware release as the one installed on your radio.
> Do not use Quansheng CPS.
> Do not use a generic `UV-K5` driver or a driver from another firmware release.

## Compatibility

The driver supports the `Fusion` firmware of the same version on:

* `UV-K1`
* `UV-K5 V3`

It is not for:

* `UV-K10 Pro`, which has its own driver; this one refuses it
* `UV-K5 V1 / V2`
* other Quansheng models
* the stock firmware
* unrelated firmware families

Because this firmware uses its own memory and settings layout, another driver can read or write the wrong data. Always match the driver version to the firmware version.

## Before you start

* make sure the radio runs the matching F4HWN release
* locate the included driver file in that release package
* be ready to save a backup of the radio image before editing anything

> [!NOTE]
> `CHIRP` may show this driver as experimental. That is expected.

## Upgrading to v8.0.0

Before updating from an earlier version of this firmware:

1. Download the radio with the driver matching the currently installed firmware.
1. Save that image and optionally export the memory channels to CSV.
1. Back up the radio calibration with [UV Studio](./UV-Studio#calibration).
1. Flash `v8.0.0` with [UV Studio](./UV-Studio), and let it install the matching firmware assets after the radio restarts.
1. If required by the version you are migrating from, enter the hidden menu and perform `RESET ALL`.
1. Load the driver of the new release and download a fresh image from the updated radio.
1. Copy and paste the old channels into that fresh image, then upload it.

> [!WARNING]
> Do not directly import an old CSV over the complete new radio image. Copy and paste the channel rows into a freshly downloaded image so the new version's settings layout remains intact.

## Load the dedicated driver in CHIRP

1. Open `CHIRP`.
2. If `File > Load Module...` is not available, enable CHIRP `Help > Developer Mode` features first (Help menu), then restart `CHIRP`.

<img width="406" height="307" alt="Capture d’écran 2026-04-06 à 18 41 46" src="https://github.com/user-attachments/assets/7a82cd02-5368-4b08-ac15-3f0ee210bc75" />

3. Use `File > Load Module...` and select the driver from the firmware release, a file whose name starts with `f4hwn.chirp.k1-k5v3`.
4. Once the module is loaded, `CHIRP` should offer the `UV-K1 & UV-K5 V3 (F4HWN)` model entry.

## Download from the radio

1. Turn the radio on.
1. Connect the radio with either a `USB-C` cable that carries data or a compatible double-jack programming cable on the `mic/spkr` connector.
1. Make sure the connector is firmly inserted.
1. In `CHIRP`, choose `Radio > Download From Radio...`
1. Select the correct serial port.
1. Select `Vendor`: `Quansheng`.
1. Select `Model`: `UV-K1 & UV-K5 V3 (F4HWN)`.
1. Start the download and wait until the radio image has been fully read.

<img width="512" height="380" alt="Capture d’écran 2026-10-09 à 19 57 38" src="https://github.com/user-attachments/assets/894b32e3-6a82-4d67-8b1e-4f97e1b01424" />

> [!TIP]
> If communication fails, disconnect the cable, turn the radio on first, then reconnect the cable. The dedicated driver warns that some setups may fail if the radio was powered on with the cable already attached.

## Show the extra fields

After the download, enable `View > Show Extra Fields` in `CHIRP` (View menu).

<img width="258" height="224" alt="Capture d’écran 2026-04-06 à 18 42 06" src="https://github.com/user-attachments/assets/ff30ffd3-2119-42ed-84f3-e69b14903315" />

This is important because the dedicated driver exposes several channel-specific fields through the `Extra` group. Without `Show Extra Fields`, some firmware-specific parameters remain hidden in the channel editor.

Typical examples include:

* `TXLock`
* `BusyCL`
* `FreqRev`
* `PTT ID`
* `Compander`
* `Scanlists`

## Edit and upload

You can then edit memories, names, and the supported settings.

When you are ready:

1. Review your changes.
1. In `CHIRP`, choose `Radio > Upload To Radio...`
1. Use the same port, vendor, and model.
1. Wait until the upload is fully complete before touching the cable or turning the radio off.

> [!WARNING]
> Leave calibration-related or advanced items alone unless you know exactly what they do.

<a id="callsign-for-aprs-tx-and-beacon"></a>

## Callsign for APRS, Beacon, CW Mem, and KISS TNC

In CHIRP, `Station Callsign (MyCall)` sets the radio's `MyCall`: the callsign that APRS, Beacon, CW Mem, and KISS TNC share. It accepts up to 10 characters: letters, digits, and `/`. You can also set it on the radio, with `MyCall` in the [Radio menu](./Menu#main-menu).

APRS accepts only a callsign of one to six letters or digits, without `/`. Set the SSID in the [APRS](./App-APRS#aprs-edit) app. With another value, the app shows `Set MyCall` and does not transmit.

The welcome message lines are no longer used as a callsign.

## Good practice

* always use the driver included with the same firmware release
* always download first, then save a backup
* after a firmware update, reload the newer driver module from that release
* use `CHIRP` for bulk programming, not Quansheng CPS

## If something looks wrong

Check these points:

1. the radio is really a `UV-K1` or `UV-K5 V3`
1. the radio runs the expected F4HWN version
1. `CHIRP` loaded the driver from that same release, not another `UV-K5` or the UV-K10 Pro module
1. the cable is fully inserted
1. the selected serial port is the correct one

## Related pages

* [Getting started](./Getting-started)
* [Radio operation](./Radio-operation)
* [Beacon](./Beacon)
* [Troubleshooting](./Troubleshooting)
