> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-ATIS-DSC-RX/).

# DSC RX

This page documents the `DSC RX` overlay application for Fusion in firmware `v8.0.0`. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps), then launch it from `F + 7`.

`DSC RX` is a receive-only decoder for VHF Digital Selective Calling on marine channel 70. It can display distress alerts, distress acknowledgements/relays, urgency, safety, routine, and test calls, including the transmitting MMSI and country, destination, telecommand/proposed channel, and—when carried by a distress call—the nature, UTC time, and position.

![DSC RX showing a distress call](images/atisdscrx.png)

This app is the companion to [ATIS RX](./App-ATIS-RX). Inland-waterway ATIS is a short DSC-format identity sent on the working channel; DSC RX instead reads variable-length calls on the dedicated channel 70.

## Use

1. Select FM and tune the receive VFO to channel 70, `156.525 MHz`.
1. Launch `DSC RX`; `WAIT` and `CH 70` remain visible until the first valid call.
1. A valid call moves to the front of an in-memory list of up to six calls.

Distress and urgency calls trigger three alerts: screen inversion, green LED, and beep. This warning sounds even when monitoring audio is disabled.

| Key | Action |
| --- | --- |
| navigation keys | Select the newer or older call, up to six kept |
| `1` | Turn squelch-gated speaker audio on/off; saved, off by default |
| `2` | Clear the call list |
| `EXIT` | Exit the application |

The country name is inferred from the MMSI MID and is a convenience only. The displayed nine-digit MMSI is the authoritative identity.

> [!CAUTION]
> Marine channel 70 is reserved for DSC and must never carry voice or test transmissions. False distress traffic can trigger rescue action and is unlawful. Use `DSC RX` only for reception; perform decoder tests only in a shielded setup or on a lawful alternative bench frequency.

## Related pages

* [AIS RX](./App-AIS-RX)
* [ATIS RX](./App-ATIS-RX)
* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
* [Recent changes](./Recent-changes)
