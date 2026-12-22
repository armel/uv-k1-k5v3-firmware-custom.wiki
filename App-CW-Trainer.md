> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-CW-Trainer/).

# CW Trainer

This page documents the `CW Trainer` overlay application for Fusion in firmware `v8.0.0`. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps), then launch it from `F + 7`.

`CW Trainer` provides local Morse practice with a passive USB-C straight key or paddle. It generates sidetone and decoded text locally and does not request radio transmission. It provides three practice modes:

* `TX FREE`: free keying with local sidetone and decoded letters, digits, punctuation, and prosigns
* `RX TRAIN`: listen to a hidden random group drawn from the same complete sign set, optionally write it down, then reveal it
* `RX>TX`: listen to a group, reproduce it, and compare the decoded response with the target

![CW Trainer in free keying mode](images/cwtrainer.png)

The punctuation set is `. , ? ' ! / ( ) & : ; = + - _ " $ @`. Common prosigns use their equivalent printable signs where possible (`AR` as `+`, `AS` as `&`, `BT` as `=`, and `KN` as `(`); the other supported prosigns include `CT/KA`, `SK/VA`, `VE/SN`, `HH`, `SOS`, `CL`, `BK`, `AA`, and `DO`. An unrecognized Morse sequence is displayed as `*`, so it cannot be confused with a real question mark.

RX and TX have independent speed and tone settings. Speed ranges from `5` to `60 WPM`, tone from `300` to `1000 Hz` in `50 Hz` steps, and generated groups contain one to five characters. The shared training gap can be `1×`, `1.5×`, `2×`, or `3×`.

## Controls

Where shown below, `F`, then a number runs that number's reverse adjustment. Number and side keys act once per press; only the navigation keys repeat while held.

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 V3 or `LEFT` / `RIGHT` on UV-K1.

| Key | Action |
| --- | --- |
| `0` | Cycle `TX FREE` → `RX TRAIN` → `RX>TX` |
| `1` | Select `STRAIGHT`, `IAMB A`, or `IAMB B` in TX FREE and RX>TX; disabled in RX TRAIN |
| `2` / `F`, then `2` | Increase/decrease the active RX or TX speed |
| `3` / `F`, then `3` | Increase/decrease the active RX or TX tone |
| `4` / `F`, then `4` | Increase/decrease group length in the two RX modes |
| `5` | Swap USB dit/dah contacts; disabled in RX TRAIN |
| `6` | Clear decoded text or the current answer; disabled in RX TRAIN |
| `7` | Generate and play a new group in the two RX modes |
| `8` | Select the training gap in the two RX modes |
| `9` | Reveal the group in RX TRAIN; check the answer in RX>TX after keying stops |
| `SIDE1` | Replay the target in RX>TX; disabled in TX FREE and RX TRAIN |
| `PTT` | Replay in RX TRAIN; act as a straight key in STRAIGHT mode elsewhere |
| navigation keys | Change the speed of the active RX or TX setting |
| `EXIT` | Stop the current exercise or sound; release and press again to exit |

`M` is reserved and does not open a help page. In RX TRAIN, `PTT` replays an existing group but does not create one; use key `7` first. A replay command received during playback restarts the same target cleanly.

Speed, tone, group length, gap, keyer mode, and contact order are saved on exit. The default settings are `18 WPM`, `700 Hz` TX tone, `600 Hz` RX tone, group length `5`, and gap `1×`.

## Passive USB-C adapter

The straight key or paddle uses `D+` for dit/tip, `D−` for dah/ring, and `GND` for the common contact. Keep `VBUS`, `CC`, and the shield disconnected.

> [!DANGER]
> Never connect the passive key adapter to a charger, computer, or powered USB accessory. CW Trainer expects passive contacts on the USB data lines.

CW Trainer does not intentionally transmit RF. This is an application design property, not an instrumental certification of the absence of RF; initial hardware checks also used a second receiver to confirm that no signal was detected.

## Related pages

* [CW Decode](./App-CW-Decode)
* [CW Keyer](./App-CW-Keyer)
* [CW USB](./App-CW-USB)
* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)

