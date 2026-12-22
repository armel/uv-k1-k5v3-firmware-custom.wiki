> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/Button-functions/).

# Button functions

Buttons can trigger functions in two ways:

1. press the `F #` button first, then the target button (written below as `F+`)
2. long-press the target button directly

In many cases, the long press duplicates the `F+` action, but some buttons have a different long-press behavior: see [Number keys](#number-keys).

## Quick reminders

* `F+` means: press `F #`, then press the target button
* `F` is the `#` key
* navigation labels may be `UP` / `DOWN` or `LEFT` / `RIGHT`, depending on the model and `SetNav`
* the programmable shortcuts are listed in [Custom button functions](#custom-button-functions)
* pressing `F` and then **holding** side button 1️⃣ or 2️⃣ opens the [side-key action picker](#side-key-action-picker)

## Front keypad

### `M`
* short press - enter menu
* short press while channel/frequency scanning - last found channel is preserved on the screen
* long press while channel scanning - temporarily exclude a memory channel (not working with `* SCAN ALL`)
* long press - user programmable in the menu: `M Long`
### `EXIT`
* short press - exits current menu/function, deletes one digit in an input box
* long press - deletes all input, exits DTMF input box, exits monitor mode, exits `ScnRng`
### `UP` and `DOWN`
* move up and down in menus, frequency, settings, and other lists
* `F+` - increases or decreases the Squelch value.
### `* SCAN`
* short press - enters DTMF input mode
* `F+` - turns on the DCS / CTCSS scanner for the current frequency
* long press
   * in **channel mode** - turns on channel scanner
   * in **frequency mode** - turns on frequency scanner (can use the [scan range feature](./Scanning#scan-frequency-range-function))
* while memory scan is in progress, `F+` or long-press `* SCAN` switches to the next valid non-empty scan list
### `F #`
* short press - toggles the `F+` function modifier
* long press - turns the keypad lock on or off; the `SetLck` menu selects whether the lock also covers programmable shortcut actions and/or `PTT`

### Number keys

A short press enters a digit. The long press and `F+` give these functions:

| Key | Long press | `F+` |
| --- | --- | --- |
| `1 BAND` | band / copy | band / copy |
| `2 A/B` | VFO A/B | VFO A/B |
| `3 VFO/MR` | frequency / channel mode | frequency / channel mode |
| `4 FC` | frequency copy | frequency copy |
| `5 NOAA` | scan range / scan list | spectrum |
| `6 H/M/L` | power | power |
| `7 VOX` | VOX | Apps menu |
| `8 R` | reverse | backlight on demand |
| `9 Call` | call channel | normal backlight |
| `0 FM` | FM radio | FM radio |

What these functions do:

* **FM radio** - launches the installed `Broadcast FM` overlay app
* **band / copy**
  * in **frequency mode** - switches frequency bands `1` to `7`; there is also band `7+` for frequencies above `1 GHz`
  * in **channel mode** - channel settings are copied to frequency mode
  * in the **Broadcast FM app** - cycles the FM broadcast ranges; see [FM broadcast radio receiver](./FM-broadcast-radio-receiver#change-the-fm-broadcast-range)
* **VFO A/B** - switches main VFO upper/lower (marked by `►`)
* **frequency / channel mode** - switches between frequency mode and channel mode
* **VOX** - turns VOX mode on or off
* **reverse** - turns on reverse mode for channels that have a frequency offset set. It replaces the TX frequency with the RX frequency
* **frequency copy** - turns on frequency and CTCSS copy mode. Start transmitting with the other radio and the frequency and CTCSS code will be detected. You can save those settings with the `M` button
* **scan range / scan list**
  * in **channel mode** - cycles the selected memory channel through its scan-list assignment: `OFF`, `1` to `24`, then `ALL`
  * in **frequency mode** - activates the [scan range function](./Scanning#scan-frequency-range-function)
* **spectrum** - launches the installed `Spectrum` overlay app
* **power** - switches the power level of the current channel
* **Apps menu** - opens the [overlay-app launcher](./Overlay-apps)
* **backlight on demand** - enables manual backlight management and switches the backlight on or off
* **normal backlight** - disables manual backlight management
* **call channel** - switches the current channel to the `1 Call` channel set in the menu

A shortcut that launches an app gives the double error beep when the app is not installed. Install or update apps with [UV Studio](./UV-Studio#apps).

### Keypad lock and SetLck

The keypad lock always disables the front keypad, except that long-pressing `F #` remains available to unlock the radio. The `SetLck` menu extends the lock to other controls:

* `KEYS`: the side-button shortcuts, `M Long`, and `PTT` remain available
* `KEYS + ACTIONS`: the programmable shortcuts assigned to `F1Shrt`, `F1Long`, `F2Shrt`, `F2Long`, and `M Long` are also disabled; `PTT` remains available
* `KEYS + PTT`: `PTT` is also disabled to prevent accidental transmission; programmable shortcuts remain available
* `KEYS + ACTIONS + PTT`: the front keypad, programmable shortcuts, and `PTT` are all disabled

## Side buttons

### `PTT`
* Push-To-Talk button. There are 2 modes: CLASSIC and ONEPUSH (see menu `SetPTT`)
  * CLASSIC - PTT works as usual. Press the PTT to start transmitting and release it to stop.
  * ONEPUSH - PTT works like a switch. Press the PTT to start transmitting, and release it whenever you like. The transmission is still active. Press the PTT again when you want, then release it to stop transmitting. It works like on OpenGD77 (if you know it).

* when this button is used to stop channel/frequency scanning, the last found channel is preserved on the screen
* held together with `Side button 2️⃣`, transmits the `1750 Hz` tone
* held together with any of the front keypad buttons transmits DTMF codes

### `Side button 1️⃣`
* short press - user programmable in the menu: `F1Shrt`
* long press - user programmable in the menu: `F1Long`
* `F` then short press - increases the Step value in VFO mode
* `F` then hold - opens the side-key action picker

### `Side button 2️⃣`
* short press - user programmable in the menu: `F2Shrt`
* long press - user programmable in the menu: `F2Long`
* this button can also be used to send the `1750 Hz` tone by holding it together with the `PTT` button
* `F` then short press - decreases the Step value in VFO mode
* `F` then hold - opens the side-key action picker

### Side-key action picker

The action picker runs an available shortcut without changing the functions saved in `F1Shrt`, `F1Long`, `F2Shrt`, or `F2Long`.

From the normal radio screen:

1. Short-press `F` so the `F` indicator appears.
1. Hold side button 1️⃣ or side button 2️⃣ until the picker opens.
1. Use `UP` / `DOWN` to highlight an action.
1. Press `M` to run it immediately.

The screen shows the previous, selected, and next action. `EXIT` or `F` cancels without running anything. Pressing `PTT` closes the picker and continues with normal PTT handling, so it does not block an urgent transmission.

The picker also closes automatically after approximately five seconds, when reception begins, if the keypad becomes locked, or when another screen takes over. Each side button remembers its last highlighted picker action for the current session; the selections reset when the radio restarts.

The picker lists the same compiled actions documented below, except `NONE`. Normal action restrictions still apply: an action that is unavailable in the current radio state is refused with the usual error beep.

## External microphone
### External microphone `PTT`
* Push-To-Talk button.
* The `PTT on the external microphone` works differently than the internal side `PTT` button.

> [!NOTE]
> On some hardware revisions, the external microphone `PTT` behaves differently:
> - when pressing the PTT, TX waits until no RX signal is received (_observed with radio PCB revision V1.4 and OK with V1.6_). This works well with the internal `PTT`
> - a DTMF tone (`key press`) or 1750 Hz tone (`function button`) can be cut off within a second. This works well with the internal `PTT`

## Custom button functions
Five shortcut actions can be customized in the menu:
* `F1Shrt` - side button 1️⃣, short press
* `F1Long` - side button 1️⃣, long press
* `F2Shrt` - side button 2️⃣, short press
* `F2Long` - side button 2️⃣, long press
* `M Long` - menu button, long press

Available functions:
* NONE - no action
* FLASH LIGHT - switch to the next flashlight function: ON / OFF
* POWER - switch radio output power between [LOW 1 / LOW 2 / LOW 3 / LOW 4 / LOW 5 / MID / HIGH]
* MONITOR - switch monitor mode ON / OFF
* SCAN - start channels/frequency scanning
* VOX - turn voice activation function ON / OFF
* FM RADIO - launch the installed `Broadcast FM` overlay app
* `1750 Hz` - send the `1750 Hz` tone burst
* LOCK KEYPAD - lock / unlock the keypad
* VFO A VFO B - change main VFO to upper/lower
* VFO MEM - change current VFO mode, frequency mode or memory channel mode
* MODE - switch to the next demodulation mode between [FM / AM / USB]
* RX MODE - cycle the receive mode through [MO / DR / XB / DW / FR / FW]: see [Full Watch: FR and FW](./Radio-operation#full-watch-fr-and-fw)
* MAIN ONLY - toggle between MO and the previously selected receive mode, including FR or FW
* PTT - switch PTT mode CLASSIC / ONEPUSH
* WIDE NARROW - switch between WIDE and NARROW
* MUTE - mutes speaker volume
* RxA - switch the RX audio profile for the current modulation: in `FM`, `FLAT` / `CLEAN` / `MID` / `BOOST` / `MAX`; in `AM`, `SHARP` / `STOCK` / `OPEN`
* POWER HIGH - temporarily switch to the maximum power of `5 W`
* REMOVE OFFSET - temporarily remove the offset of a memory channel, if present
* BEAM - opens the BEAM app, which sends the current VFO/memory-channel settings to another radio or receives them from another radio
* FOX HUNT - opens the receive-only direction-finding app
* BEACON - opens the independent Morse beacon app
* TONE CALL - opens the ToneCall app
* RF LOG - opens the RF Log app, the RX/TX history
* APRS - opens the APRS app on its RX screen

![The F2Long item set to FLASH LIGHT](images/menu-flashlight.png)

An action that opens an app shows `N/A` in the menu until a compatible app is installed.

### BEAM action

Assign `BEAM` to one of the customizable shortcuts (`F1Shrt`, `F1Long`, `F2Shrt`, `F2Long`, or `M Long`), then trigger that shortcut to open BEAM mode.

In BEAM mode:

* `UP` / `DOWN` toggles between `BEAM TX` and `BEAM RX`
* `M` starts the selected operation
* `EXIT` leaves BEAM mode

`BEAM TX` sends the current VFO or memory-channel configuration. The packet includes the RX frequency, TX offset, RX/TX DCS or CTCSS settings, modulation, bandwidth, output power, scan-list assignment, compander, DTMF-related settings when enabled, and the channel name.

`BEAM RX` waits for a BEAM packet from another radio. When a valid packet is received, the radio saves it to the first free memory channel. If memory is full, the status shows `MEM FULL`. Pressing `EXIT` after a successful receive switches to the newly saved channel; otherwise it restores the previous VFO/channel state.

### TONE CALL action

Install a compatible `ToneCall` app, assign `TONE CALL` to one of the customizable shortcuts, then trigger that shortcut to open the app directly. The action is marked `N/A` while no compatible app advertises it, and triggering it then gives the normal double error beep. ToneCall also remains available from the `F + 7` app launcher.

ToneCall stores four user-defined presets of up to eight digits in `ZVEI-1`, `ZVEI-2`, `CCIR-1`, or `CCIR-2`. Select a preset and press `M` or `PTT` to send it with the current channel's normal TX frequency, power, and CTCSS/DCS setting. The app then listens on that channel for an acknowledgement. See [ToneCall](./App-ToneCall) for setup, editing, operating rules, and warnings.

### FOX HUNT action

Assign `FOX HUNT` to one of the customizable shortcuts (`F1Shrt`, `F1Long`, `F2Shrt`, `F2Long`, or `M Long`), then trigger that shortcut to open FoxHunt on the selected VFO.

In Fox Hunt mode:

* `1` toggles between the S-meter staircase and recent signal-history graph
* `2` cycles between silent, Geiger-style beep, and received-station audio
* `3` cycles through `ATT 0`, `ATT 6`, `ATT 15`, `ATT 27`, `BYP`, and `BYP+`
* `4` switches between `F2A` and `A1A` beacon audio/keying modes
* `6` adjusts crystal correction while using `A1A`
* `UP` / `DOWN` changes the receiver attenuation directly
* `M` resets the peak, minimum, and signal-trend references
* holding `F` for approximately 0.5 seconds locks or unlocks the FoxHunt controls; attenuation arrows remain available while locked
* `EXIT` leaves FoxHunt

See [FoxHunt](./Fox-Hunt) for the screen readings, gain settings, controls, and direction-finding guidance.

### BEACON action

Assign `BEACON` to one of the customizable shortcuts, then trigger that shortcut to open the independent Beacon application in `READY`. Only `M` starts the first transmission; `PTT` is deliberately ignored.

Keys `1`, `2`, `3`, and `4` adjust the TX window, silent interval, fox identifier, and keying mode (`F2A` / `A1A`). Key `5` selects transmit power and key `6` adjusts A1A crystal correction. Holding `F` for approximately 0.5 seconds locks or unlocks all Beacon controls, including during an active transmission. `M` stops the current transmission and starts a fresh idle interval; `EXIT` stops safely and leaves Beacon.

See [Beacon](./Beacon) for identification, timing, transmit protections, saved settings, and safety information.

### RF LOG action

Assign `RF LOG` to one of the customizable shortcuts (`F1Shrt`, `F1Long`, `F2Shrt`, `F2Long`, or `M Long`), then trigger that shortcut to open the RF Log app.

The firmware records receive, monitor, and transmit sessions in external Flash while the `RfLog` menu is `ON`. It is `OFF` by default, and assigning the action does not turn it on. The app shows the existing log even when `RfLog` is `OFF`. Each traffic row shows:

* the channel name, when the entry comes from a memory channel; otherwise the frequency
* whether the entry was `RX` or `TX`
* a newest-first index badge
* a detail badge that can show duration, signal/power, or battery voltage

On the `RF LOG` screen:

* `UP` / `DOWN` scrolls through the log, newest entries first
* `F` + `UP` jumps to the newest entry
* `F` + `DOWN` jumps to the oldest visible entry
* short-press `M` cycles the filter: `ALL`, `RX`, `TX`
* short-press `* SCAN` cycles the detail badge: duration, RX S-meter / TX power level, lowest battery voltage during the session
* long-press `M` asks for log clearing confirmation; long-press `M` again on `CLEAR LOG / SURE?` clears the log
* `EXIT` leaves the log screen, or cancels the clear confirmation

The app shows the 512 newest RX and TX entries. Session separator lines mark radio restarts when the `ALL` filter is active.

## Related pages

* [Getting started](./Getting-started)
* [Menu](./Menu)
* [Radio operation](./Radio-operation)
* [Scanning](./Scanning)
* [FoxHunt](./Fox-Hunt)
* [Beacon](./Beacon)
* [Advanced features](./Advanced-features)
* [Overlay apps](./Overlay-apps)
* [Application catalog](./Overlay-applications)
* [Troubleshooting](./Troubleshooting)
