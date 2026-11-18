> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-Sig-Finder/).

# Sig Finder

This page documents the `Sig Finder` overlay application for Fusion in firmware `v7.0.0`. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps), then launch it from `F + 7`.

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 or `LEFT` / `RIGHT` on UV-K1. In the controls below, `UP/LEFT` and `DOWN/RIGHT` refer to these equivalent keys.

`Sig Finder` is a direction-finding aid for any carrier, including a fox, interferer, or the `121.5 / 243 MHz` homing signal of a distress beacon. Unlike FoxHunt's absolute signal display, its main indication is the number of decibels below the strongest recent level. It can also recognize the downward swept audio tone of an ELT or beacon homer and display `ELT`.

Select the signal on the receive VFO before launching the app: use AM for a `121.5 / 243 MHz` homer and the appropriate modulation for other signals. EPIRB 406 can also open Sig Finder directly on either homing frequency and restore the original VFO on return. `FOLLOW` mode lets the peak decay at a selectable rate while moving toward a source; `SWEEP` holds the peak until `M` resets it for a new fixed-position bearing. The automatic attenuator adds attenuation before a strong signal saturates the receiver and removes it again as the signal weakens.

| Key | Action |
| --- | --- |
| `1` | Toggle `FOLLOW` / `SWEEP` and reset the peak |
| `2` / `F`, then `2` | Select the next/previous audio mode: off, proximity beeps, normal listen, or USB listen |
| `3`, `UP/LEFT`, or `DOWN/RIGHT` | Change the attenuation step and enter manual attenuation |
| `F`, then `3` | Select the previous attenuation step |
| `4` | Toggle automatic attenuation |
| `5` / `F`, then `5` | Change the FOLLOW peak-decay rate (`0.5`, `1`, `2`, or `4 dB/s`) |
| `6` | Keep the backlight on or restore its normal timeout |
| `7` | Turn plain-text signal output over USB-C serial on/off |
| `M` | Reset the peak; in SWEEP mode, start a new sweep |
| Hold `F` | Lock or unlock the application keypad |
| `EXIT` | Exit while the keypad is unlocked; when opened by EPIRB 406, restore its VFO and return to it |
| hold `EXIT` | After an EPIRB 406 hand-off, restore its VFO and return to the normal radio screen |

Audio off and listen modes can detect a distress-homer sweep; proximity-beep mode cannot because it mutes the received audio between beeps. Mode, audio, attenuation, automatic attenuation, decay rate, backlight, and serial-output settings are saved.

## USB-C serial output

Key `7` sends about 15 plain-text samples per second while a host has the serial port open. Each line contains a counter, current and peak dBm, attenuator step, and `F`/`S` for FOLLOW or SWEEP. The status bar shows `U` while sending, `H` when no host is open, `W` when the host is not consuming data, or `N` when the firmware has no app serial service.

Most phones need an OTG adapter and a USB-A to USB-C cable; a plain USB-C to USB-C cable usually does not connect the radio. The cable can raise the RF noise floor, so compare weak-signal performance with and without it. UV Studio screen mirroring resumes after Sig Finder releases the serial port on exit.

## Return to EPIRB 406

[EPIRB 406](./App-EPIRB-406) can open Sig Finder with key `8` on `121.500 MHz` AM narrow or key `9` on `243.000 MHz` AM wide. It hands over the original VFO settings before the loader applies the homing frequency.

On a normal `EXIT`, Sig Finder restores that VFO and reopens EPIRB 406. A long `EXIT` restores the VFO but ends the hand-off chain at the normal radio screen. When Sig Finder is launched directly from the app menu or a programmable shortcut, `EXIT` behaves normally and does not open another application.

> [!CAUTION]
> Never transmit a test homer on `121.5`, `243`, or `406 MHz`. These are monitored distress frequencies. Sig Finder is receive-only.

## Related pages

* [FoxHunt](./Fox-Hunt)
* [EPIRB 406](./App-EPIRB-406)
* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
* [UV Studio](./UV-Studio#apps)
* [Recent changes](./Recent-changes)

