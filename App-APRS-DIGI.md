> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-APRS-DIGI/).

# APRS DIGI

This page documents the `APRS DIGI` overlay application for the experimental `Labs` edition. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps-labs), then launch it from `F + 7`.

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 or `LEFT` / `RIGHT` on UV-K1. In the controls below, `UP/LEFT` and `DOWN/RIGHT` refer to these equivalent keys.

`APRS DIGI` is a deliberately limited fill-in digipeater. It receives valid AX.25 UI frames using Bell 202 AFSK at `1200 baud`, replaces the first eligible unused path address with its own callsign and SSID `-3`, recalculates the FCS, and retransmits the frame. The source, destination, information field, and remaining path are preserved.

Before launching the app, select the desired APRS frequency in FM, choose the transmit power, and set a non-zero squelch level. Set CHIRP `Message Line 1` to a plain callsign of one to six letters or digits and upload the settings to the radio. An empty or invalid callsign leaves the app in `NO CALL` state and prevents operation. See [Programming with CHIRP](./Programming-with-CHIRP#callsign-for-aprs-tx-aprs-digi-and-beacon).

| Key | Action |
| --- | --- |
| `1` | Toggle between `W1` and `W12` modes |
| `EXIT` | Stop the digipeater and exit |

In the default `W1` mode, the first unused path address must be exactly `WIDE1-1`. In `W12` mode, either `WIDE1-1` or `WIDE2-1` is accepted. `WIDE2-2` and larger hop counts are not supported. The selected mode is saved when the app exits.

The app suppresses the eight most recent logical packets for up to `30 seconds`, ignoring path and FCS, and drops a frame that already contains its own used callsign to prevent loops. Only one frame can wait for transmission. After accepting a packet, the app waits for the squelch to remain closed for a randomized `100–227 ms`; if the channel does not become available within `3 seconds`, the packet is dropped. Hearing the same logical packet from another digipeater during that wait cancels the queued copy.

The display reports valid frames (`RX`), retransmissions (`DIGI`), logical duplicates (`DUP`), and all other rejected or expired frames (`DROP`). It also shows the current state, selected `W1`/`W12` mode, receive frequency, and RSSI of the most recently decoded frame.

> [!WARNING]
> `APRS DIGI` transmits automatically. Check the frequency, modulation, power, antenna, callsign, squelch, coverage, local APRS coordination, and regulations before launching it. For bench tests, use minimum power and a lawful simplex test frequency rather than the live APRS channel.

## Related pages

* [Programming with CHIRP](./Programming-with-CHIRP#callsign-for-aprs-tx-aprs-digi-and-beacon)
* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
* [UV Studio](./UV-Studio#apps-labs)
* [Recent changes](./Recent-changes)

