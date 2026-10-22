> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-AIS-RX/).

# AIS RX

This page documents the `AIS RX` overlay application for the experimental `Labs` edition in firmware `v6.3.0` or newer. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps-labs), then launch it from `F + 7`.

`AIS RX` is a receive-only `9600 bit/s` Automatic Identification System decoder. It listens to one VFO at a time and keeps the four most recent vessels, merging dynamic position reports and static/voyage data by MMSI. Real reception has been validated on AIS 1.

## Setup and display

1. Select FM and tune the receive VFO to AIS 1 (`161.975 MHz`) or AIS 2 (`162.025 MHz`).
1. Launch `AIS RX`; `WAIT` remains in the status bar until a valid CRC frame is received.
1. A valid report moves that vessel to the front of the list and updates any earlier data stored for the same MMSI.

Depending on the message types a vessel has sent, the display can show its MMSI, name, navigation status, latitude/longitude, speed over ground (`SOG`), course over ground (`COG`), true heading, destination, and age of the latest report. European Inland AIS reports can also provide ENI, dimensions/draught, load state, and blue-cone/B-flag information. Unavailable AIS values are not presented as valid positions or movement.

Supported message types include Class A position reports 1/2/3, static/voyage type 5, Class B position/static types 18/19/24, and Inland AIS type 8 DAC 200 FI 10.

## Controls

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 or `LEFT` / `RIGHT` on UV-K1.

| Key | Action |
| --- | --- |
| hold navigation key | Scroll the selected vessel's detail rows |
| press again at the first/last row | Select the newer/older vessel, up to four kept |
| `*` | Switch between normal and compact views; saved on exit |
| `1` | Turn raw receive audio on/off; saved, off by default |
| `2` | Clear the vessel list and counters |
| `EXIT` | Exit and restore the receiver registers |

The speaker is not required for decoding and is not squelch-gated: when enabled, it plays hiss between bursts and the short AIS buzz itself. Before the first vessel, receive diagnostics count detected synchronizations and valid-CRC frames.

> [!CAUTION]
> AIS 1 and AIS 2 are protected maritime safety channels. `AIS RX` is receive-only. Never transmit test traffic on these frequencies; use lawful shielded or alternative-frequency bench tests.

## Related pages

* [ATIS DSC RX](./App-ATIS-DSC-RX)
* [ATIS RX](./App-ATIS-RX)
* [AF Scope](./App-AF-Scope)
* [AF Spectro](./App-AF-Spectro)
* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
