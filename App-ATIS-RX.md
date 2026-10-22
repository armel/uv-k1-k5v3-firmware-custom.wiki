> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-ATIS-RX/).

# ATIS RX

This page documents the `ATIS RX` overlay application for the experimental `Labs` edition. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps-labs), then launch it from `F + 7`.

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 or `LEFT` / `RIGHT` on UV-K1. In the controls below, `UP/LEFT` and `DOWN/RIGHT` refer to these equivalent keys.

`ATIS RX` receives the Automatic Transmitter Identification System burst sent when an inland-waterway VHF station releases PTT. It decodes the ten-digit identity and, when possible, reconstructs the callsign and country. This is the inland-waterway ATIS system, not an airport's spoken Automatic Terminal Information Service.

Select an inland-waterway working channel in FM before launching the app. A received station moves to the front of an eight-entry in-memory list. The display shows its callsign or identity, country, receive level, number of times heard, age of the last burst, frequency, and recognized marine-channel number.

| Key | Action |
| --- | --- |
| `UP/LEFT` or `DOWN/RIGHT` | Select the newer or older station |
| `1` | Turn squelch-gated speaker audio on/off |
| `2` | Clear the station list and counters |
| `EXIT` | Exit the application |

The speaker is off by default and is not required for decoding. The speaker setting is saved; the station list exists only while the app is open. The country and callsign reconstruction is provided as a convenience—the decoded ten-digit identity is the authoritative value.

The `v6.3.0` build changes the three demodulator slicer weights to values measured from UV-K1 receive-audio captures. This significantly improves realistic sine-FSK decoding compared with the earlier weights while retaining the same display and controls. Live reception from an operational vessel had not yet been validated at release.

## Related pages

* [Application catalog](./Overlay-applications)
* [ATIS DSC RX](./App-ATIS-DSC-RX)
* [Installing and managing overlay apps](./Overlay-apps)
* [UV Studio](./UV-Studio#apps-labs)
* [Recent changes](./Recent-changes)

