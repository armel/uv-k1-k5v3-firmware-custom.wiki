> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/Advanced-features/).

# Advanced features

This page covers specialized or optional features that are not needed for basic radio operation: Air Copy, RescueOps, K5 Viewer, Resume Mode, the built-in game, and the research-oriented TX unlock procedure.

For day-to-day radio usage, see [Radio operation](./Radio-operation). For scan-related features, see [Scanning](./Scanning).

## On this page

* [Air Copy](#air-copy)
* [RescueOps](#rescueops)
* [Game](#game)
* [K5 Viewer](#k5-viewer)
* [Resume Mode](#resume-mode)
* [TX on all bands](#tx-on-all-bands)
* [Related pages](#related-pages)

## Air Copy

Air Copy is activated by holding `PTT` + `SIDE BUTTON 2️⃣` while turning on the radio, then releasing all keys.

This feature allows you to reproduce memory channels from one radio (source) to another (target) using FSK modulation. By default, transmission takes place on the LPD band (`434.000 MHz`) at very low power (a few milliwatts).

On the target radio, press the `EXIT` key to start reception. On the source radio, press the `M` key to start transmission.

Wait for 120 packets to be sent from the source to the target. You may see a few packets lost, but this is not really important. Even if you lose 3 packets, that is a 2.5% loss. Out of 200 memory channels, this means that 195 will have been replicated correctly. It is often enough to repeat the operation a second time to reach 100% replication.

![Air Copy](https://github.com/user-attachments/assets/93307d28-c2e2-4fe3-8bae-fad7f6e817ad)

## RescueOps

### Disclaimer

I would like to clarify that I am not an expert in emergency services; however, this special feature has been developed with the intent to meet the communication needs of first responders as effectively as possible. I am open to improvement suggestions from professionals, within the limits of my abilities, the time available to me, and the technical capabilities of the transceiver.

### Overview

The RescueOps feature has been specifically developed to integrate into a communication system designed for first responders (firefighters, etc.). It does not include the bandscope or FM broadcast reception, which are likely unnecessary in this context. However, it includes support for Air Copy (potentially useful in the field, away from a PC), NOAA weather broadcasts (for North America), and enhanced Flashlight functionality, which can be set to fixed, blinking, or SOS modes. Additionally, a new menu has been added: `SetKey`. This menu allows users to select which key activates RescueOps mode when the transceiver starts. By default the key is `MENU`, but it can also be `UP`, `DOWN`, `EXIT`, or `* SCAN`.

### Usage

> [!NOTE]
> [Emanuele](https://github.com/emanuelegissi), a member of the “[Corpo nazionale dei Vigili del fuoco](https://en.wikipedia.org/wiki/Vigili_del_Fuoco)”, has written [documentation](https://github.com/emanuelegissi/uv-k5-firmware-custom/wiki) specifically dedicated to the use of the RescueOps feature. Many thanks to him.

By default, the transceiver functions like any other firmware version, allowing access to menus (and hidden menus), long presses, or `F` key combinations to activate various functions directly from the keyboard (for example, to start a scan or adjust transmission power), as well as shortcuts.

However, if the transceiver is turned on while pressing both the `PTT` and the key configured in the `SetKey` menu, it will switch to RescueOps mode, triggering the following changes:

* the menu is locked
* long presses and `F` key combinations are disabled (except `A/B` and keypad lock)
* restart in hidden-menu mode is blocked
* the keypad can only be used to change memory channels, just like the `UP` and `DOWN` keys

Short and long presses on `F1` and `F2`, as well as long presses on `M`, remain available for shortcuts. This configuration is the responsibility of the person in charge of setting up the transceiver. If shortcuts are not desired, they can simply be set to the action `NONE`.

Note that the RescueOps feature offers 2 new actions:

* `POWER HIGH`, which lets you quickly switch temporarily to the maximum power of `5 W` if required
* `REMOVE OFFSET`, to temporarily remove the offset of a memory channel if present

These 2 actions were added at the request of rescue professionals and correspond to needs in the field.

Once in RescueOps mode, each normal startup keeps the transceiver in this mode. To return to the default mode, with access to menus and hidden menus, simply repeat the startup operation while pressing both the `PTT` and the key configured in the `SetKey` menu.

## Game

This firmware includes a small breakout game.

* To start the game, press `F+7`
* To exit, press `EXIT`
* You can pause the game with `M`
* Move the paddle using `4` or `UP` to go left, and `0` or `DOWN` to go right

This game has no ambition beyond fun. The idea was simply to explore what is possible on the Quansheng K5 alongside its radio features. Think of it as a playful nod to the Nokia 3310 era.

![Game](https://github.com/user-attachments/assets/45e20b92-3955-4313-84d7-6c831be1e176)

## K5 Viewer

K5Viewer is a lightweight viewer that displays the live screen output of the Quansheng K1 and K5 transceiver (running F4HWN firmware), transmitted via UART to your computer through a Baofeng/Kenwood-style USB-to-Serial cable.

> [!WARNING]
> K5Viewer IS NOT A REMOTE CONTROL TOOL.

Here is a quick tutorial:

1. Flash your Quansheng K1 or K5 with F4HWN firmware
1. Keep the transceiver connected to your PC via the USB cable
1. Go to [https://armel.github.io/k5viewer/](https://armel.github.io/k5viewer/)
1. Click Connect (and select the serial port)

That is it. Nothing to install. Nothing to configure. Just plug in and view.

[Demo video](https://github.com/user-attachments/assets/62f67980-6f86-4b6f-b900-c293655a919c)

## Resume Mode

Your transceiver will restart in the same state it was in before being turned off. So, if it was in Bandscope mode, listening to FM broadcast, or scanning, it will automatically resume that state upon the next startup.

## TX on all bands

### Warning

**This modification is UNTESTED and is for RESEARCH PURPOSES ONLY, to explore the capabilities of the device and its chipset. DO NOT transmit on illegal frequencies. DO use a dummy load. The author(s) and contributor(s) of this repository are NOT liable for any damages, litigation, or other consequences of the misuse of this research firmware and do not accept any culpability. By installing any firmware from this repository, you accept full responsibility for any consequences that may arise and waive the right to pursue legal action against the author(s).**

This option will not allow you to transmit in any modulation other than FM; this is a hardware limitation. Switching to AM or SSB only changes the AF audio output mode of the RF IC. It does not switch the whole IC into AM / SSB mode. This is for listening only. This firmware is also built with an additional lock that blocks TX when AM or SSB is enabled.

As an example of why this should not be used for actual communications, consider the following chart for transmission power at `27.254 MHz`:

![txspectrum](https://github.com/egzumer/uv-k5-firmware-custom/assets/14902414/65cdcb90-01b3-4344-a06b-ac7b8c408899)

* `27.254 MHz` -> **228 microwatts**
* `54 MHz` -> 2.4 milliwatts
* `81 MHz` -> 230 milliwatts
* `109 MHz` -> 558 milliwatts
* `136 MHz` -> 412 milliwatts
* `163 MHz` -> 122 milliwatts
* `190 MHz` -> 14.8 milliwatts
* `218 MHz` -> 2 milliwatts
* `245 MHz` -> 2.6 milliwatts

Credits: [Tunas1337 / UV-K5-Modded-Firmwares](https://github.com/Tunas1337/UV-K5-Modded-Firmwares#even-bigger-warning)

### How to unlock TX on all bands

1. Go to the [hidden menu](./Menu#hidden-menu)
1. Enter menu `F Lock`
1. Choose option `UNLOCK ALL`
1. Repeat steps 2-3 **3 times**. Do it carefully. If you confirm any other option in the process, the counter is reset and you will have to repeat the procedure again.

## Related pages

* [Getting started](./Getting-started)
* [Radio operation](./Radio-operation)
* [Scanning](./Scanning)
* [Menu](./Menu)
* [Button functions](./Button-functions)
* [Troubleshooting](./Troubleshooting)
