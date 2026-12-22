> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-ACARS-RX/).

# ACARS RX

This page documents the `ACARS RX` overlay application for Fusion in firmware `v8.0.0`. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps), then launch it from `F + 7`.

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 V3 or `LEFT` / `RIGHT` on UV-K1.

`ACARS RX` is a receive-only decoder for the VHF ACARS aircraft data link. It samples the radio's AM audio, demodulates the `2400 bit/s` MSK signal, checks odd character parity and the complete 16-bit block check sequence, and keeps the valid messages in external Flash, about 30 to 200 of them depending on their length. Select an active local ACARS frequency in AM before launching the app; reception depends strongly on nearby air traffic, antenna, and obstructions.

![ACARS RX showing a decoded aircraft message](images/acarsrx.png)

The heading shows the aircraft address and, when present, the flight identifier. The body contains the message label and printable application text. Decoded view recognizes link-test (`Q0`), Media Advisory (`SA`), MIAM (`MA`), and ARINC 622 ATS (`A6`, `AA`, `B6`, `BA`) messages; for `H1`, it also extracts the sublabel and optional Message Function Identifier. Unknown or proprietary content remains available in raw view.

| Key | Action |
| --- | --- |
| `UP` or `DOWN` | Scroll within the selected message; at an end, press again to select the newer or older message |
| `*` | Switch between the normal three-row view and compact four-row view |
| `1` | Enable or mute received audio |
| `F` | Switch between decoded and raw payload views |
| `2` | Clear the message history, in Flash too, and all decoder counters |
| `EXIT` | Exit the application |

The speaker is not required for decoding. When enabled, it opens only after a complete ACARS header has been recognized, which avoids continuous noise while waiting. The selected font size and speaker state are saved; the counters are discarded on exit.

The message history survives `EXIT` and a switch-off; only messages not yet written are lost if the radio is switched off inside the app. When the log is full, the oldest half is dropped at once. Reinstalling or updating the app erases the history. A capsule shows the selected message and the total, for example `2/30`.

After a valid message, the bottom line shows its RSSI, the total valid-frame count (`RX`), and the number repaired before passing the checksum (`FIX`). Before the first valid message, it instead shows audio level (`ADC`), detected headers (`SYN`), checksum failures (`CRC`), and parity failures (`PAR`). A changing `ADC` value with `SYN 0` means that audio reaches the app but the modem has not locked.

> [!NOTE]
> ACARS messages are terse operational data, and many payload fields are airline-specific. The app deliberately does not claim to decode proprietary fields or the complete ASN.1 ARINC 622 payload.

## Related pages

* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
* [UV Studio](./UV-Studio#apps)
* [Recent changes](./Recent-changes)

