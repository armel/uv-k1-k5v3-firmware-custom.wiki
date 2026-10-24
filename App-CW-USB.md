> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-CW-USB/).

# CW USB

This page documents the `CW USB` overlay application for the experimental `Labs` edition in firmware `v6.3.0` or newer. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps-labs), then launch it from `F + 7`.

`CW USB` is the passive USB-C straight-key and paddle variant of [CW Keyer](./App-CW-Keyer). It sends manually keyed A1A-style carrier Morse on the selected transmit VFO. `PTT` remains a straight key; USB-C D+ and D− read the external key contacts. The VFO must use FM even though the emitted signal is an unmodulated carrier that a CW/SSB receiver hears as a tone. Since version `1.4`, the red TX LED lights for each mark that is actually transmitted and goes out between marks.

## Transmitter arming

CW USB starts locked every time. The padlock remains in the status bar and no contact can transmit until you deliberately arm it:

1. Release PTT and every USB contact for at least `20 ms`.
1. Hold the tip/D+ contact closed for five seconds. This is the straight key, dit paddle, or both paddles together; nothing is transmitted during the gesture.
1. When a check mark replaces the padlock, release every contact again for at least `20 ms`.

Arming lasts only until the app exits and is never saved. Opening the help page cancels an arming gesture in progress.

## Controls

| Key or contact | Action |
| --- | --- |
| `PTT` | Straight-key carrier in every mode, once armed |
| USB-C D+ / tip | Straight key in `STRAIGHT`; dit in `PADDLE` |
| USB-C D− / ring | Dah in `PADDLE` |
| `1` | Select `STRAIGHT` or `PADDLE` |
| `8` | Select `AUTO`, `IAMB A`, or `IAMB B` paddle behavior |
| `0` | Enable or mute receive audio and sidetone |
| `2` | Increase speed from `5` to `60 WPM` |
| `3` | Increase receive/sidetone pitch by `50 Hz` |
| `4` | Increase semi-break-in delay by `50 ms` |
| `5` | Swap dit and dah contacts |
| `6` | Increase crystal correction by one BK4829 step |
| `F`, then `2`, `3`, `4`, or `6` | Decrease that setting |
| navigation keys | Tune locally in `100 Hz` steps, up to `±50 kHz` |
| `M` | Open or close the help page |
| `EXIT` | Stop safely, save settings, and exit |

`AUTO` repeats held elements and alternates a squeeze without paddle memory. `IAMB A` remembers a deliberate opposite-paddle tap and stops an alternating squeeze on release. `IAMB B` adds the opposite element when a squeeze is released during an element. Speed, tone, break-in, mode, keyer mode, contact order, crystal correction, and speaker preference are saved; arming and the local frequency offset are not.

## Passive USB-C adapter

| USB-C line | 3.5 mm jack | Function |
| --- | --- | --- |
| `D+` | tip | dit or straight key |
| `D−` | ring | dah |
| `GND` | sleeve | common |
| `VBUS`, `CC`, shield | not connected | keep insulated |

Contacts close to ground and the app supplies pull-ups. The adapter works in both plug orientations. A mono plug is suitable only for `STRAIGHT`; in `PADDLE` it shorts the ring contact permanently.

> [!DANGER]
> Never connect this passive key adapter to a charger, computer, or powered USB accessory. `VBUS` and `CC` must remain disconnected, and a USB host can actively drive the D+/D− lines that the app expects to be passive contacts. The radio has no PC USB connection while CW USB is open.

> [!WARNING]
> After arming, CW USB transmits as soon as PTT or a valid contact is closed. Verify the selected VFO, frequency, power, antenna, crystal correction, and applicable regulations. A known hardware timing behavior can delay the first USB contact after a long idle period by roughly `200 ms`; practice with a dummy load or monitor before relying on the first element.

CW USB and CW Keyer keep separate tagged settings. On first installation, copy the desired values manually—especially `XTAL`—even if CW USB replaces an old CW Keyer slot.

## Related pages

* [CW Keyer](./App-CW-Keyer)
* [CW Decode](./App-CW-Decode)
* [CW Trainer](./App-CW-Trainer)
* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
* [Recent changes](./Recent-changes)
