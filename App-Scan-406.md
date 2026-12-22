> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-Scan-406/).

# Scan 406

This page documents the `Scan 406` receive-only overlay application for Fusion in firmware `v8.0.0`. Install it with compatible `EPIRB 406` and `Sig Finder` apps using [UV Studio](./UV-Studio#apps).

`Scan 406` watches the assigned Cospas-Sarsat channels from `406.025` to `406.076 MHz`. This includes the newer `406.076 MHz` channel, which is outside the wide receive window used when EPIRB 406 listens on a single centre frequency. Each channel has its own adaptive noise floor and activity bar.

![Scan 406 waiting for a beacon](images/scan406.png)

When a burst is detected, the app sounds an alarm, blinks the flashlight and green LED, and inverts the display. In `AUTO`, a detected first-generation burst stages the correct channel and opens [EPIRB 406](./App-EPIRB-406) for the next transmission. In `WATCH`, scanning resumes after acknowledgement. Second-generation bursts are counted but are not decoded by EPIRB 406.

An optional ELT watch checks `121.500 MHz` and the `121.375 MHz` exercise frequency for the characteristic AM homing siren. In `AUTO`, a detected siren is handed to [Sig Finder](./App-Sig-Finder). Nearby broadcast-FM transmitters can overload the radio on the airband; an external 88–108 MHz band-stop filter may improve field performance.

## Controls

| Key | Action |
| --- | --- |
| `*` | Switch between `AUTO` and `WATCH`; saved. |
| `0` | Switch between real 406 MHz scanning and the 433 MHz test mode; saved. |
| `1` | Enable/disable the 121.500/121.375 MHz ELT siren watch; saved. |
| `M` | Show help; scanning pauses while help is open. |
| Any key during an alarm | Acknowledge the alarm. |
| `EXIT` | Quit. |

> [!WARNING]
> Distress frequencies are safety-of-life resources. Scan 406 is receive-only: do not transmit test signals on `406 MHz` or `121.500 MHz`. Use the app as an aid, not as certified search-and-rescue equipment, and follow the instructions of the responsible authorities.

## Related pages

* [EPIRB 406](./App-EPIRB-406)
* [Sig Finder](./App-Sig-Finder)
* [Overlay applications](./Overlay-applications)
