> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-KISS-TNC/).

# KISS TNC

This page documents the `KISS TNC` overlay application for the experimental `Labs` edition in firmware `v6.3.0` or newer. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps-labs), then launch it from `F + 7`.

`KISS TNC` turns the radio into a Bell 202 AFSK `1200 baud` AX.25 TNC connected to APRSdroid or another KISS client through USB-C. The host application handles maps, messages, and beacon logic; the radio receives and transmits AX.25 frames on the selected VFO.

## Connection and setup

For a phone, use a USB OTG adapter: the phone is the USB host and the radio is the USB device. A computer can connect without an OTG adapter.

1. Set the VFO to the regional APRS frequency in FM—for example `144.800 MHz` in IARU Region 1—and select the required power/bandwidth.
1. Launch `KISS TNC`.
1. In APRSdroid, set the connection protocol to `TNC (KISS)`, type `USB serial`, leave the KISS initialization string empty, and connect manually after accepting USB permission. The serial baud-rate choice is ignored.
1. In another KISS client, select the radio's USB serial port and standard KISS framing.

The app forwards every received AX.25 frame with a valid FCS to the host, with the FCS removed as KISS expects. Frames from the host wait for a clear channel and p-persistence before transmission. KISS data, `TXDELAY`, and persistence commands are supported; unsupported KISS parameter commands are accepted and ignored.

## Screen and controls

| Display | Meaning |
| --- | --- |
| `USB` / `NO USB` | Host has or has not opened the port |
| `TX` / `RX ONLY` | Current transmit or temporary receive-only state |
| counters | Frames received from air and sent to air |
| station/RSSI | Last AX.25 source heard and its level |
| `drop` | Host frames not transmitted because RX-only mode or radio TX protection refused them |
| `to / ov / re` | USB write timeouts, receive-ring overruns, and USB re-enumerations/resets |

| Key | Action |
| --- | --- |
| `1` | Turn receive audio on/off; saved |
| `2` | Send a fixed test frame to the host without RF |
| `3` | Toggle temporary RX-only mode; host frames are counted but never transmitted |
| `EXIT` | Stop serial/RF activity and exit |

Frequency, power, and bandwidth come from the selected VFO. The app is half-duplex and cannot receive while transmitting. Its busy detection follows the AX.25 demodulator, so an unrelated voice carrier may not be recognized as busy.

## USB RF interference

> [!IMPORTANT]
> RF picked up by the USB cable can reset the radio's USB port at key-up, even at low power. Use a short cable, keep the antenna away from the cable and phone, and fit a VHF-suitable type 31 or 43 clip-on ferrite at the radio end, preferably with two to four cable turns through it.

If the `re` counter rises and APRSdroid reports that the reader ran out of data, unplug/replug the cable and restart the APRSdroid connection service. A USB write that times out drops only that outgoing host frame; the radio re-synchronizes the next KISS frame.

> [!WARNING]
> KISS TNC can transmit positions, messages, or arbitrary AX.25 frames supplied by the host. Verify the frequency, callsign, power, path, host configuration, and licensing rules before enabling tracking or sending. Use RX-only mode until the connection has been verified.

## Related pages

* [APRS TX](./App-APRS-TX)
* [APRS RX](./App-APRS-RX)
* [AF Spectro](./App-AF-Spectro)
* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
* [Recent changes](./Recent-changes)
