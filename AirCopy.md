> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/AirCopy/).

# AirCopy

AirCopy copies memory channels and settings from one radio to another, over the air or through a cable. With a cable, it can also clone the whole external Flash.

> [!IMPORTANT]
> Since `v8.0.0`, AirCopy is an [overlay app](./Overlay-apps). Install it on both radios with [UV Studio](./UV-Studio#apps). It no longer opens with keys held at power-on, and there is no `Service` edition any more.

> [!WARNING]
> Use the same firmware version and the same AirCopy version on both radios. This version cannot talk to the AirCopy of earlier firmware.

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 V3 or `LEFT` / `RIGHT` on UV-K1.

## Copy channels or settings

1. Open `AirCopy` from `F + 7` on both radios.
1. Press `1` to choose the direction: `RX` on the radio that receives, `TX` on the one that sends.
1. Press `2` to choose the link: `AIR`, or `LINK` for the cable.
1. Use the navigation keys to choose the same range on both radios.
1. Press `M` on the receiving radio, then on the sending radio.
1. Wait for the end of the copy on both screens.

| Key | Action |
| --- | --- |
| `1` | receive or send |
| `2` | air or cable |
| `UP` / `DOWN` | range to copy |
| `M` | start |
| `EXIT` | cancel the copy; press it again to quit |

The bottom of the screen shows the direction, the link, the range, and the frequency or the cable speed. Here, the radio is ready to send channels 1 to 128 through the cable:

![AirCopy ready to send through the cable](images/aircopy-link.png)

The ranges are:

* the 1024 memory channels, in eight banks of 128, with their names and attributes
* `Settings`
* everything: all the channels and the settings
* `FLASH 2M`, the whole external Flash, with the cable only

After a copy that includes the settings, the receiving radio asks you to switch it off and on. Its own calibration, including the battery calibration, is not changed.

### Over the air

AirCopy always uses `434.50000 MHz`, narrow, at the lowest power (`LOW1`). It does not use or change your VFO. Keep the radios close together.

> [!NOTE]
> Both radios transmit: the receiver answers each block. Make sure that you may use this frequency where you are.

### Through the cable

Connect the K-plug serial ports of the two radios, `3.3 V` levels, at 460800 baud: `TX` of one to `RX` of the other in both directions, and ground to ground.

## Reading the progress screen

![AirCopy during a transfer](images/aircopy.png)

| Part of the gauge | Meaning |
| --- | --- |
| empty | not processed yet |
| hatched | already identical on both radios, not sent |
| solid | copied |

The two radios first compare their data, then send only what differs. Copying again after a small change is therefore quick. Each block is checked and sent again up to three times if necessary. The `ER` / `RT` counter appears only after a first error or retry.

## External-Flash cloning

`FLASH 2M` copies the external Flash of one radio to the other, through the cable: channels, settings, firmware slots, apps, logs, and logo.

![AirCopy with the FLASH 2M range](images/aircopy-flash.png)

> [!WARNING]
> Cloning replaces almost everything on the receiving radio. Make a backup with [UV Studio](./UV-Studio#external-flash-backup-and-restore-v160) first, check the direction carefully, and do not switch off or disconnect either radio.

1. Select `LINK`, then `FLASH 2M`, on both radios.
1. Press `M` on the receiver, read the warning, and press `M` again to confirm.
1. Press `M` on the sender.
1. At the end, press `EXIT` on the receiver. It restarts with the copied data.

The receiver keeps its own calibration and battery calibration. If the copy stops before the end, start it again before you use the radio. Radios with a different Flash size, such as a UV-K10 Pro, are refused before anything is erased.

## If a transfer fails

* check that both radios run the same firmware and AirCopy versions
* check that they show the same link and range, and opposite directions
* start the receiver before the sender
* over the air, change the distance or move away from interference
* with the cable, check that `TX` and `RX` are crossed and that ground is connected

## Related pages

* [Overlay apps](./Overlay-apps)
* [UV Studio](./UV-Studio)
* [Beam](./App-Beam)
* [Multiboot and Multiconfig](./Multiboot-and-Multiconfig)
* [Troubleshooting](./Troubleshooting)
