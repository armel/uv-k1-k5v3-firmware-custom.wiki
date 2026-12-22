> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-CW-Mem/).

# CW Mem

This page documents the `CW Mem` overlay application for Fusion in firmware `v8.0.0`. Install it together with a compatible `CW Keyer` or `CW USB` app using [UV Studio](./UV-Studio#apps).

`CW Mem` is a nine-message Morse keyer. Press `7` in CW Keyer or in an armed CW USB session to open it with the keyer's speed, tone, break-in, crystal correction, speaker, and tuning offset. After a message, touch the key or paddle—or press `PTT` or `EXIT`—to return to the keyer on the same frequency.

![CW Mem with its nine messages](images/cwmem.png)

Opening CW Mem directly from the app launcher does not provide keyer settings or a return target; the app therefore asks you to open it from a keyer.

## Stored messages

| Key | Default message |
| --- | --- |
| `1` | `CQ CQ CQ DE <call> <call> K` |
| `2` | `<call>` |
| `3` | `5NN <NR>` |
| `4` | `TU <call>`; increments the serial number after the complete message |
| `5` | `TU 73` |
| `6` | `QRZ?` |
| `7`–`9` | Custom messages edited with CW Mem Edit |

`<call>` is the radio's [`MyCall`](./Menu#main-menu) callsign. When it is empty, the app shows `Set MyCall` and the messages go out without a callsign. `<NR>` is a saved serial number from 1 to 9999.

## Controls

| Key | Action |
| --- | --- |
| `1`–`9` | Send the corresponding message. |
| `0` | Open CW Mem Edit, if installed. |
| `UP` / `DOWN` | Tune in 100 Hz steps; the offset is returned to the keyer. |
| `F`, then `UP` / `DOWN` | Decrease/increase the serial number. |
| `M` | Show or close help. |
| `EXIT`, `PTT`, key, or paddle | Stop and return to the keyer. |

> [!CAUTION]
> CW Mem can transmit. Check the frequency, antenna, power, licence privileges, and local regulations before selecting a message. Any other key stops a running message, and a refused transmission stops it immediately.

## Related pages

* [CW Keyer](./App-CW-Keyer)
* [CW USB](./App-CW-USB)
* [CW Mem Edit](./App-CW-Mem-Edit)
* [Overlay applications](./Overlay-applications)
