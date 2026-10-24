> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-CW-Decode/).

# CW Decode

This page documents the `CW Decode` overlay application for the experimental `Labs` edition. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps-labs), then launch it from `F + 7`.

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 or `LEFT` / `RIGHT` on UV-K1. In the controls below, `UP/LEFT` and `DOWN/RIGHT` refer to these equivalent keys.

`CW Decode` is a receive-only Morse decoder for keyed RF carriers (A1A). It detects the carrier from the RSSI envelope and uses the BK4829 USB baseband output as a product detector so the signal can also be heard. The receiver is internally tuned `700 Hz` below the frequency shown on screen; this audio path does not affect RSSI-based decoding. An audio-frequency Morse tone carried by a continuous FM or AM signal does not change the RSSI envelope and therefore is not what this app is designed to decode.

Firmware `v6.3.0` adds the same step-based crystal correction (`XTAL`) used by CW Keyer and CW USB. Use the same correction value on all three apps on one radio. A positive correction compensates for a synthesizer that runs high by lowering the programmed frequency; the default is `+14` BK4829 steps, about `+2.69 ppm`.

Before launching the app, select the intended receive VFO and frequency. Keep the channel quiet during the approximately `1.2-second` `KEEP CHANNEL QUIET` calibration. The initial detection threshold is `4 dB` above the measured quiet-channel level. Sending `VVV` first gives the adaptive timing estimator a clean pattern from which to settle. Its automatic start-up range is approximately `8` to `22 WPM`; key `2` can bias the initial estimate toward faster sending, or `F`, then `2` toward slower sending.

The reorganized display shows detection threshold (`THR`), adaptive `WPM`, live `RSSI`, and `XTAL` in fixed capsules. The bottom row shows the Morse pattern currently being assembled and the receive frequency. Scroll marks identify text outside the visible area, the speaker icon means that receive audio is enabled, a boxed `F` means that the next adjustable control will run in reverse, and `AGC` indicates that automatic receiver gain is enabled.

| Key | Action |
| --- | --- |
| `UP/LEFT` or `DOWN/RIGHT` | Scroll the decoded-text history smoothly, one pixel at a time |
| `0` | Enable or mute the continuously open CW receive audio path |
| `*` | Switch between normal and compact decoded-text fonts |
| `1` / `F`, then `1` | Increase/decrease the detection-threshold margin |
| `2` / `F`, then `2` | Bias the current speed estimate toward faster/slower Morse |
| `3` | Enable or disable receiver AGC, then repeat quiet-channel calibration |
| `4` | Repeat quiet-channel calibration |
| `5` | Clear the decoded-text history |
| `6` / `F`, then `6` | Increase/decrease crystal correction by one BK4829 step (`−50` to `+50`) |
| `M` | Open the help page; press `M` or `EXIT` to return |
| `F` | Arm or cancel the reverse direction for the next adjustable control |
| `EXIT` | Save the settings and exit |

Decoding and audio continue while the help page is open, but the setting and scrolling controls are inactive until you return. Version `1.1` recognizes letters `A`–`Z`, digits `0`–`9`, and the symbols `+`, `=`, `/`, `-`, `:`, `!`, `'`, `.`, `;`, `@`, `$`, `(`, and `)`. Symbols can contain up to seven marks; malformed, longer, or unsupported patterns appear as `?`. A normal word gap inserts a space when the next carrier starts. A silence of `15` dot units ends the sequence without creating an empty line; any pending space or line break is inserted when the next carrier begins. New input resumes automatic following after manual scrolling. The history holds up to `256` characters and discards the oldest complete display row when full.

The font, threshold margin, AGC mode, speaker state, and crystal correction are saved. The decoded text and learned timing are not retained after exit; timing is relearned on every launch. For transmitter tests, use the lowest practical power or attenuated/dummy-load coupling, choose a lawful quiet frequency, and avoid overloading the receiver.

## Related pages

* [CW Keyer](./App-CW-Keyer)
* [CW USB](./App-CW-USB)
* [CW Trainer](./App-CW-Trainer)
* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
* [UV Studio](./UV-Studio#apps-labs)
* [Recent changes](./Recent-changes)

