> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-PMR446/).

# PMR446

This page documents the `PMR446` overlay application for Fusion in firmware `v8.0.0`. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps), then launch it from `F + 7`.

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 V3 or `LEFT` / `RIGHT` on UV-K1.

`PMR446` puts the 16 analogue PMR446 channels on one screen: scan, listen, talk, CTCSS/DCS codes for each channel, and detection of the received code. It was written by Johan F4WAT.

![PMR446 scanning the 16 channels](images/pmr446.png)

> [!WARNING]
> This app transmits. PMR446 is reserved for approved handhelds with a fixed antenna and at most 500 mW ERP. The UV-K1 and the UV-K5 V3 have a removable antenna and are not approved for PMR446: use the app to listen. You are responsible for any transmission.

## Screen

* channel number and frequency
* `RX` and `TX` codes, signal level in dBm, and power
* the state and the last code received
* one column per channel, from 1 to 16: a dot until the channel is measured, then its last level. The current channel is underlined

| State | Meaning |
| --- | --- |
| `RX` | receiving, audio on |
| `CODE?` | a signal without your RX code; the audio stays off |
| `TX` | transmitting |
| `TX OFF` | [`F Lock`](./Menu#hidden-menu) or the battery does not allow transmission |

CTCSS codes show their PMR446 number and frequency, for example `07 85.4`. DCS codes show their usual value, for example `D023N`.

## Controls

| Key | Action |
| --- | --- |
| `UP` / `DOWN` | previous or next channel, with the scan between 16 and 1; or change the selected field |
| `0` to `9` | go to a channel; type `1`, then `2`, for channel 12 |
| `*` | scan on or off; on a code: off, CTCSS, DCS normal, DCS inverted |
| `M` | select the channel, the RX code, the TX code, or the power |
| `F` | copy the received code to the RX and TX codes of the channel; without a received code, copy the RX code to TX |
| `PTT` | talk, for 180 seconds at most |
| side button 1️⃣ | monitor: open the audio, whatever the squelch and the code |
| side button 2️⃣ | emergency channel, on or off |
| `EXIT` | stop the scan, leave the emergency channel or the field, then quit |

The channel, the codes, and the power are saved. The power goes up to 500 mW.

## Scan

The scan stops on a signal and starts again 3 seconds after it ends. If the channel has an RX code and the signal does not carry it, the scan moves on after 2 seconds. Press `*`, `M`, or `EXIT` to stay on the current channel.

## Emergency channel

The side button 2️⃣ selects channel 7 with code 7 (85.4 Hz) for transmission, and listens without a code. It does not transmit by itself: press `PTT` to talk.

> [!CAUTION]
> On the emergency channel, the radio transmits at full power, about 5 W. This is far above the PMR446 limit.

## Related pages

* [Scanning](./Scanning)
* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
