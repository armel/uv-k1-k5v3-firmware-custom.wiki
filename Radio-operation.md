> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/Radio-operation/).

# Basic operation & configuration
Radio display is split into upper VFO and lower VFO. You can change upper/lower selection by pressing `F` + `2 A/B` (or by long press `2 A/B`).

Each VFO can operate independently of each other function in either frequency or channel mode. To switch modes select the desired VFO and press `F` + `3 VFO/MR` (or long press `3 VFO/MR`).

![DW](https://github.com/user-attachments/assets/16c40aa2-e6a1-49e1-887c-b3a7b73e78e7)

In the `frequency mode` you manually type in the frequency with the keypad. You can also switch different options for that VFO in the menu (first 13 menu entries). If you setup the VFO, the settings can be saved to a memory channel by going into the menu `ChSave` and choosing the memory channel the VFO should be saved into.

In the `channel mode` you can switch between saved memory channels. Memory channels can be added manually as mentioned before or with a computer with [`CHIRP`](https://github.com/armel/uvk5-chirp-driver).

> [!WARNING]
Do not use Quansheng CPS it overwrites custom settings.

# Status bar

At the top of the screen, on the first line, appears the status bar. It displays many information. Here are some examples:

| Screenshot&nbsp;of&nbsp;the&nbsp;Quansheng&nbsp;K5&nbsp;running&nbsp;the&nbsp;F4HWN&nbsp;firmware                | Description |
| --- | --- |
|![1](https://github.com/user-attachments/assets/ebc5166a-428a-4b9c-981d-2558c7dffbaa) | DWR means RxMode is set to DUAL RX RESPOND, OP means PTT is set to ONEPUSH, the F icon means the F Key has been pressed and you see the battery voltage. |
|![2](https://github.com/user-attachments/assets/4a2bc735-b096-4e36-8d02-5eda53a929ff) | PS means PowerSave is activated, DW means RxMode is set to MAIN TX / DUAL RX, VX means Vox is activated, CL means PTT is set to CLASSIC, the lock icon means the keypad is locked and you see the battery voltage. |
|![3](https://github.com/user-attachments/assets/399961df-47f9-449e-b9ef-034426d66991) | PS means PowerSave is activated, MO means RxMode is set to MAIN ONLY, OP means PTT is set to ONEPUSH and you see the battery percentage. |
|![4](https://github.com/user-attachments/assets/3840b6b6-654a-4670-8f15-49f8ab94121c) | MO means RxMode is set to MAIN ONLY, OP means PTT is set to ONEPUSH, the Light icon means the manual Backlight control is activated, and you see the battery percentage.  |
|![5](https://github.com/user-attachments/assets/36c409d6-6de2-42e3-b7b2-e395bcb4d5b4) | The RX timer on the left indicates how long it has been since you received a signal, OP means PTT is set to ONEPUSH, the Light icon means the manual Backlight control is activated and you see the battery percentage.   |
|![6](https://github.com/user-attachments/assets/94860ea7-dc8b-4cc7-ba50-aa1ad6aa8227) | The small 02 in reverse video and >< means you're currently scanning LIST 02, CL means PTT is set to CLASSIC, the Light icon means the manual Backlight control is activated, and you see the battery percentage.  |
|![7](https://github.com/user-attachments/assets/def900df-05d0-4729-8115-6d909b10bb3f) | The ALL icon and >< means you're currently scanning ALL channels, OP means PTT is set to ONEPUSH, the Light icon means the manual Backlight control is activated and you see the battery percentage.   |

> [!NOTE]
> About RxMode, MO means MAIN ONLY, DW means MAIN TX / DUAL RX, DWR means DUAL RX RESPOND and XB means CROSS BAND. 

# About the FLock and TXLock menus

In the past, there were a few band plans in the F Lock menu to meet various requests: PMR 446, FRS/GMRS/MURS, etc. However, adding new F Lock options always took up a lot of memory: new options in the F Lock menu, storing frequencies (for specialists, these are uint32_t each time, so they are very memory-consuming), etc.

Now, it must be recognized that it was complicated, if not impossible, to offer band plans that could cover and meet all expectations. There are too many variations from one country to another. Additionally, nothing is planned for combining multiple frequency plans from the F Lock menu. For example, opening both the PMR 446 and LPD bands. In summary, F Lock is too limited and not scalable.

Here is the solution:

1 - Select the most suitable band plan from the F Lock menu. For example, if you have a callsign and live in Europe, select CE HAM. If you don’t have a callsign and are just an SWL, select DISABLE ALL, which is safer.

2 - If you still want to transmit on a memory channel that isn’t open by the band plan, go to the TXLock menu and choose OFF. This will create an exception and allow you to transmit on this channel. 

In a nutshell :

* In memory channel or VFO mode, if the frequency is inside the band plan selected in FLock, you can transmit.
* In memory channel or VFO mode, if the frequency is outside the band plan selected in FLock,
  * you can transmit only if TXLock is OFF
  * you cannot transmit if TXLock is ON

Note that if a memory channel or VFO is outside the band plan and TXLock is ON, there will be a small padlock to the left of the name.

# About the SetOff menu

The SetOff menu allows you to configure a timeout before your radio enters sleep mode. This delay can be set between 1 minute and 2 hours. If the SetOff option is set to OFF, the sleep mode will be disabled.

For example, if you set the delay to 5 minutes and during this time there is:

* no reception,
* no transmission,
* no button press,

then your radio will automatically enter sleep mode. You will be notified 10 seconds before, with a screen blinking. 

Note that sleep mode will be activated, even if you are in the scanning phase (without any reception, of course).

Once in sleep mode:

* the screen will be completely off,
* the red LED at the base of the antenna will blink,
* the BK4819 module will go into deep sleep mode, waking up periodically every:
* * 2 seconds if BatSav is set to 1:1
* * 4 seconds if BatSav is set to 1:2
* * 6 seconds if BatSav is set to 1:3
* * 8 seconds if BatSav is set to 1:4
* * 10 seconds if BatSav is set to 1:5

To exit sleep mode, you simply need to:

* receive a signal during the BK4819 periodic wake-up phase,
* initiate a transmission by pressing the PTT button,
* or press any other button.

As an example, I tested the sleep mode on two K5(8) radios with calibrated and fully charged batteries, using the same settings, frequencies, mode (DWR) and BatSav set to 1:5. The only difference was that one of the radios had sleep mode activated, while the other did not. After 36 hours of operation, the radio without sleep mode had only 20% battery remaining, while the one with sleep mode still had 60% battery.

# Frequency / Memory scanning

## Frequency scanning

To start a frequency scan switch a VFO in frequency mode. Set a start frequency. Set a frequency step (menu `Step`). Start scanning with [custom button scan function](https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/Button-functions#custom-button-functions) or by long pressing the `* Scan` button.

### Scan frequency range function
* switch to frequency mode
* set upper and lower VFO frequencies to scan range boundaries
* long-press `5 NOAA`, `ScnRng` label should show up
* start scan with long-press `* Scan`
* it will scan between given boundaries
* long-press `5 NOAA` or `EXIT`, or switch VFOs to exit `ScnRng` mode

![Scran Range](https://github.com/user-attachments/assets/0f6edd44-3086-4f49-8340-8480486e70a5)

`ScnRng` function is also supported by spectrum analyzer. If you activated the function just start [spectrum analyzer](./Spectrum-analyzer).

## Memory channels scanning

Memory scan lets the radio scan saved memory channels instead of stepping through frequencies.

To use it, switch the VFO to **Memory mode**, then start scan with a programmed scan key or by long-pressing `* Scan`.

### Scan Lists

The radio provides **24 scan lists**. Each memory channel can be assigned to:

- `OFF`: the channel is excluded from scan lists
- `1` to `24`: the channel belongs to one specific scan list
- `ALL`: the channel is included in all scan lists

A memory channel can belong to only one of these states at a time.

### Assigning a Channel to a Scan List

To change the scan-list assignment of the current memory channel:

- open the **ScList** menu, or
- long-press `5 NOAA` for the quick assignment shortcut

The quick shortcut cycles the channel through:

- `OFF`
- `1` to `24`
- `ALL`

The current assignment is shown to the right of the channel name.

### Named Scan Lists

Scan lists can have short names.

When a list has a name, the radio shows that **3-character name** instead of the numeric list number where possible:

- in scan-related status indicators
- in list selection menus
- in the channel list-assignment display

If a list has no name, the radio shows the list number instead.

### Active Scan List

Memory scan always uses one **active scan list**.

The currently active list is shown at the top-left of the screen while scanning:

- `01` to `24` for a numbered list
- `ALL` for all listed channels

If the selected list has a name, that short name is displayed instead of the number.

If the selected list is empty or invalid, the radio automatically switches to the next valid, non-empty list.

### Starting Memory Scan

Once channels have been assigned to lists, start memory scan by:

- using a key assigned to the scan function, or
- long-pressing `* Scan`

The radio then scans the memory channels that belong to the currently active scan list.

### Changing the Scan List During Scan

The active scan list can be changed without stopping the scan.

- `F + * Scan`, or long-press `* Scan`: switch to the next valid non-empty scan list
- `F + navigation key`: browse through scan lists while scanning (`UP` / `DOWN` on UV-K5, `LEFT` / `RIGHT` on UV-K1)
- keypad direct entry:
  - `01` to `24`: select that scan list directly
  - `00`: select `ALL`

If the requested list is empty, the radio beeps and jumps to the next valid, non-empty list.

### Changing Scan Direction

While scanning, press a navigation key:

- `UP` / `DOWN` on UV-K5
- `LEFT` / `RIGHT` on UV-K1

This reverses the direction used to step through memory channels in the current scan list.

### Priority Scan

The radio supports two priority channels:

- `PriCh1`
- `PriCh2`

These are configured in the menu and controlled by the **ScPri** setting.

#### How it works

When priority scan is enabled, the radio does not simply scan channels in list order. Instead, it repeatedly inserts the priority channels into the scan cycle.

The scan sequence becomes:

1. `PriCh1`
2. `PriCh2`
3. next regular channel from the active scan list

This cycle then repeats continuously.

This allows the radio to check the two priority channels more often than regular channels, so activity on them is detected faster.

#### Important behavior

When priority scan is enabled:

- priority channels are handled separately from normal list scanning
- if a priority channel also belongs to the active scan list, it is removed from the regular scan path to avoid being scanned twice
- priority channels can still be checked even if they are outside the normal list progression

### Scan Stop and Resume Behavior

When the scanner finds activity on a channel, what happens next depends on the **ScRev** setting.

Depending on this setting, the radio may:

- resume scanning automatically after a delay
- remain stopped on the active channel until scan is restarted manually

Pause and resume behavior are therefore controlled by the scan resume mode, not by the scan list itself.

### Excluding a Channel During Scan

While memory scan is stopped on a received memory channel, long-press `MENU` to exclude that channel from future memory scans.

#### Important note

This exclusion is temporary.

The channel remains excluded until the next restart of the transceiver.

## Scan resume

If you switch off the transceiver while it is scanning, the scan will automatically resume the next time you restart it.

## Common frequency / channel scanning features

The following controls apply to both frequency scan and memory scan:

- press a navigation key while scanning to reverse the scan direction (`UP` / `DOWN` on UV-K5, `LEFT` / `RIGHT` on UV-K1)
- press `EXIT` to stop scan and return to the frequency or channel that was selected before scan began
- press `PTT` or `MENU` to stop scan and keep the last frequency or channel where activity was found

# Single frequency scanning (frequency copy), DCS / CTCSS scanning

This function will allow you to find out and copy frequency and coding settings. The frequency search will only work for strong signals. The transmitting radio has to be close. To start a frequency copy (FC) function use `4 FC` function button. Scanner screen will open. Push and hold a PTT button on the other radio. Wait couple of seconds until frequency and code (if used) appears on the screen. The settings can be saved with the `MENU` button. The settings will be save either to a channel or the main VFO, depending in which mode you started the scan.

You can also search only the DCS / CTCSS code for a frequency set on the main VFO. Choose desired frequency or channel and press `F` + `* SCAN`. The same screen will appear, but the frequency search will be omitted, instead the frequency of the main VFO will be used. Wait for a signal to appear or press the PTT on the other radio. It takes 1-2sec for the code to be found. The save procedure is the same as above.

There is another option of DCS / CTCSS code scanning. Choose desired frequency or a channel. Go to the menu `RxDCS` or `RxCTCS`. Enter the menu option and press `* SCAN` button. A SCAN label will appear. Wait for a radio signal or press the PTT button on the other radio. When code is found the SCAN label will disappear, to save confirm the option with the `MENU` button. It doesn't matter on which of the two menu items you start the scan. Both DCS and CTCSS will always be found, and the menu entry will be changed to the correct one.

# 1750 Hz toneburst for repeater access

When the `PTT` is pressed, the 1750 Hz can be activated by pressing [`Side button 2️⃣`](https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/Button-functions#side-button-2%EF%B8%8F%E2%83%A3).

# Air Copy

Air Copy is activated by holding PTT + SIDE BUTTON 2️⃣ while turning on the radio and than Release All Keys.

This feature allows you to reproduce memory channels from one radio (source) to another (target) using FSK modulation. By default, transmission takes place on the LPD band (434.000 MHz) at very low power (a few milliwats). 

On the target radio, press `EXIT` key to start reception. On the source radio, press the `M` key to start transmission. 

Wait for 120 packets to be sent from the source to the target. You may see a few packets lost, but this is not really important. Even if you lose 3 packets, that's a 2.5% loss. Out of 200 memory channels, this means that 195 will have been replicated correctly. It's often enough to repeat the operation a second time to have 100% of the channels replicated. 

![Air Copy](https://github.com/user-attachments/assets/93307d28-c2e2-4fe3-8bae-fad7f6e817ad)

# RescueOps

## Disclaimer

I would like to clarify that I am not an expert in emergency services; however, this special feature has been developed with the intent to meet the communication needs of first responders as effectively as possible. I am open to improvement suggestions from professionals, within the limits of my abilities, the time available to me and the technical capabilities of the transceiver.

## Overview

The RescueOps feature has been specifically developed to integrate into a communication system designed for first responders (firefighters, etc.). It does not include the bandscope or FM broadcast reception, which are likely unnecessary in this context. However, it includes support for Aircopy (potentially useful in the field, away from a PC), NOAA weather broadcasts (for North America), and enhanced Flashlight functionality, which can be set to fixed, blinking, or SOS modes. Additionally, a new menu has been added: SetKey. This menu allows users to select a key to activate RescueOps mode upon startup of the transceiver. Take a look to menu 68 (default Key is `MENU`, but it's possible too choose between `MENU`, `UP`, `DOWN`, `EXIT` and `* SCAN`).

## Usage

> [!NOTE]
> [Emanuele](https://github.com/emanuelegissi), a member of the “[Corpo nazionale dei Vigili del fuoco](https://en.wikipedia.org/wiki/Vigili_del_Fuoco)”, has written a [documentation](https://github.com/emanuelegissi/uv-k5-firmware-custom/wiki) specifically dedicated to the use of the RescueOps feature. Many thanks to him.

By default, the transceiver functions like any other firmware version, allowing access to menus (and hidden menus), long presses or F key combinations to activate various functions directly from the keyboard (e.g., to start a scan or adjust transmission power), as well as shortcuts.

However, if the transceiver is turned on while pressing both the PTT AND the key configured in SetKey menu, it will switch to RescueOps mode, triggering the following changes:

- Locks the menu,
- Disables long presses and F key combinations (except A/B and Keylock),
- Prevents restarting in Hidden Menus mode.
- The keyboard can only be used to change memory channels, just as with the UP and DOWN keys.

Short and long presses on F1 and F2, as well as long presses on M, remain available for shortcuts. This configuration is the responsibility of the person in charge of setting up the transceiver. If shortcuts are not desired, they can simply be set to the action NONE.

Note that the RescueOps feature offers 2 new actions: 
- POWER HIGH, which lets you quickly switch to the maximum power of 5 Watts, if required,
- REMOVE OFFSET, to remove the offset of a memory channel, if present. 
These 2 actions were added at the request of rescue professionals and correspond to needs in the field. 

Once in RescueOps mode, each normal startup will keep the transceiver in this mode. To return to the default mode, with access to menus and hidden menus, simply repeat the startup operation while pressing both the PTT AND the key configured in SetKey menu.

# Game

This firmware include a small breakout game.

* To start the game, press `F+7`.
* To exit, press `EXIT`.
* You can pause the game with `M`.
* Move the paddle using `4` or `UP` to go left, and `0` or `DOWN` to go right.

This game has no ambition beyond fun — the idea was simply to explore what’s possible on the Quansheng K5, alongside its radio features. Think of it as a playful nod to the Nokia 3310 era.

![Game](https://github.com/user-attachments/assets/45e20b92-3955-4313-84d7-6c831be1e176)

# K5 Viewer

K5Viewer is a lightweight viewer that displays the live screen output of the Quansheng K1 and K5 transceiver (running F4HWN firmware), transmitted via UART to your computer through a Baofeng/Kenwood-style USB-to-Serial cable.

> [!WARNING]
> K5Viewer IS NOT A REMOTE CONTROL TOOL.

Here is a quick tutorial for dummies:

1. Flash your Quansheng K1 or K5 with F4HWN firmware
2. Keep the transceiver connected to your PC via the USB cable
3. Go to [https://armel.github.io/k5viewer/](https://armel.github.io/k5viewer/)
4. Click Connect (and select the serial port)

That’s it. Nothing to install. Nothing to configure. Just plug and view 🤭

https://github.com/user-attachments/assets/62f67980-6f86-4b6f-b900-c293655a919c

# Resume Mode

Your transceiver will restart in the same state it was in before being turned off. So, if it was in Bandscope mode, listening to FM Broadcast, or scanning, it will automatically resume that state upon the next startup. 

# TX on all bands

## Warning

**This modification is UNTESTED and is for RESEARCH PURPOSES ONLY, to explore the capabilities of the device and its chipset. DO NOT transmit on illegal frequencies. DO use a dummy load. The author(s) and contributor(s) of this repository are NOT liable for any damages, litigation, or other consequences of the misuse of this research firmware and do not accept any culpability. By installing any firmware from this repository, you accept full responsibility for any consequences that may arise and waive the right to pursue legal action against the author(s).**

This option won't give you ability to transmit in any other modulation than FM, this is a hardware limitation. Switching to AM or SSB only switches AF audio output mode of a RF IC. It doesn't switch the whole IC into AM / SSB mode. This is for listening only. This firmware is also built with additional lock that blocks TX when AM or SSB is on.

As an example against using this for actual communications, consider the following chart for transmission power for a transmission at 27.254MHz:

![txspectrum](https://github.com/egzumer/uv-k5-firmware-custom/assets/14902414/65cdcb90-01b3-4344-a06b-ac7b8c408899)

- 27.254MHz -> **228 microwatts**
- 54 Mhz -> 2.4 milliwatts
- 81 Mhz -> 230 milliwatts
- 109 Mhz -> 558 milliwatts
- 136 Mhz -> 412 milliwatts
- 163 Mhz -> 122 milliwatts
- 190 Mhz -> 14.8 milliwatts
- 218 Mhz -> 2 milliwatts
- And finally, on 245 Mhz -> 2.6 milliwatts.

CREDITS: https://github.com/Tunas1337/UV-K5-Modded-Firmwares#even-bigger-warning

## How to unlock TX on all bands

1. Go to [hidden menu](https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/Menu#hidden-menu)
1. Enter menu `F-Lock`
1. Choose option `UNLOCK ALL`
1. Repeat steps 2-3 **3 times**. Do it carefully, if you confirm any other option in the process counter will get zeroed and you will have to repeat that **3 times** more.
