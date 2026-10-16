> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-SSTV/).

# SSTV

This page documents the `SSTV` overlay application for the experimental `Labs` edition. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps-labs), then launch it from `F + 7`.

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 or `LEFT` / `RIGHT` on UV-K1. In the controls below, `UP/LEFT` and `DOWN/RIGHT` refer to these equivalent keys.

`SSTV` receives pictures and can transmit the radio's custom boot logo. It recognizes 14 VIS-selected modes: Robot 36/72, Martin M1/M2, Scottie S1/S2/DX, and PD50/90/120/160/180/240/290. Received colour information is converted to monochrome for the radio display; choose a sharp 1-bit threshold or a dithered rendering better suited to photographs.

Set the receive/transmit VFO to FM before launching the app. It begins listening immediately. A recognized VIS starts reception and the picture is drawn progressively across the complete screen, including while K5Viewer is connected through the double-jack cable.

| Key | Action |
| --- | --- |
| `M` | Send the boot logo in the selected TX mode |
| `PTT` | Ignored; never starts an SSTV transmission |
| `1` / `F`, then `1` | Select the next/previous TX mode |
| `2` | Switch between `1-BIT` and `DITHER` rendering |
| `3` | Turn the received audio speaker on/off |
| `4` | Switch between the received picture and information screen |
| `F` | Arm or cancel the reverse direction for the next mode change |
| `EXIT` | Abort an active TX/RX or leave the picture view; from the information screen, exit the app |

The information screen shows the transmit mode, rendering method, receive frequency, speaker state, and reception/transmission status. The transmit mode, rendering method, speaker state, and last received picture—even a partial one—are saved. Updating or reinstalling SSTV clears the saved picture. Transmission begins only when `M` is pressed; `PTT` is deliberately ignored, including spurious PTT events caused by cable/UART activity. Transmission starts with an additional one-second `1900 Hz` lead-in before the VIS sequence, giving a receiver, repeater, squelch, or tone decoder time to open. If no boot logo has been uploaded, the transmitted image is blank/black.

During reception, the app updates the radio LCD page by page without requesting an intermediate K5Viewer frame. This keeps audio sampling continuous and prevents the black bands previously caused by blocking serial transfers. The radio picture remains progressive; K5Viewer receives the completed picture after reception.

> [!WARNING]
> Some SSTV modes keep the transmitter active for several minutes—up to about 289 seconds for PD290. Use an appropriate frequency and power level, respect the radio's duty cycle, and comply with local regulations. For announced ARISS SSTV events, receive only on the published frequency and schedule unless you are separately authorized to transmit.

## Related pages

* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
* [UV Studio](./UV-Studio#apps-labs)
* [Recent changes](./Recent-changes)

