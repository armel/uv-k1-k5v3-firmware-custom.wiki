> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-APRS/).

# APRS

This page documents the `APRS` overlay application for Fusion in firmware `v8.0.0`. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps), then launch it from `F + 7`.

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 V3 or `LEFT` / `RIGHT` on UV-K1.

`APRS` receives and sends APRS on the selected VFO. It replaces the four separate apps of firmware v7: APRS RX, APRS TX, APRS Edit, and APRS DIGI. It can:

* receive and browse the frames recorded by the firmware
* send a position beacon, once or periodically
* send an APRS message and wait for its acknowledgement
* edit your station: callsign, SSID, position, path, symbol, and comment
* repeat nearby frames as a fill-in digipeater

> [!WARNING]
> This app transmits. Check the frequency, power, antenna, callsign, and path before you press `M`, and before you enable periodic beacons, automatic acknowledgements, or the digipeater. Automatic transmission may be restricted where you live.

## Before you start

1. Set the VFO to your regional APRS frequency in FM, for example `144.800 MHz` in Europe.
1. Set `MyCall` in the `Radio` menu, or in the app with the `Call` field of the editor. APRS accepts a callsign of one to six letters or digits, without `/`. Choose the SSID in the editor.
1. For your position, enter a latitude and longitude in the editor.

## Firmware settings

These items of the [Radio menu](./Menu#main-menu) work together with the app:

| Setting | Effect |
| --- | --- |
| `MyCall` | your callsign, up to 10 characters, shared by all the apps that send one |
| `AprsRx` | keep receiving and logging APRS frames while the app is closed |
| `AprsAk` | acknowledge automatically the numbered messages addressed to you |
| `AprsBn` | keep sending the periodic beacon while the app is closed, at the interval chosen on the TX screen |

Opening the RX screen starts the decoder even when `AprsRx` is off. After you close the app, reception continues only when `AprsRx` is on.

> [!NOTE]
> The firmware itself only decodes frames and keeps the time. When a beacon or an acknowledgement is due and no app is open, it runs the APRS app silently for the time of the transmission. `AprsAk` and `AprsBn` therefore need the APRS app to be installed.

## Screens

The RX, TX, and MSG screens form a cycle. The editor and the digipeater open on top of the current screen.

| Key | Action |
| --- | --- |
| side button 1️⃣ | go to the next screen: RX, TX, MSG, then RX again |
| side button 2️⃣, short press | open the editor |
| side button 2️⃣, held for half a second | open the digipeater |
| `EXIT` | close APRS; from the editor or the digipeater, return to the previous screen |
| `PTT` | no action: `PTT` never transmits in this app |

## APRS RX

This screen shows the frames from the firmware's log. The newest is number `1`, and a new frame is displayed at once. Depending on the frame, you see the source, destination, path, position, speed, course, symbol, frequency, and signal level. Mic-E and uncompressed positions are decoded.

![APRS RX showing a received frame](images/aprsrx.png)

| Key | Action |
| --- | --- |
| `UP` / `DOWN` | scroll through the frame; at the first or last row, go to the newer or older frame |
| `*` | switch between normal and compact text |
| `1` | speaker on or off; it follows the squelch |
| `2` | erase the whole APRS log |
| `M` | open the displayed position in [GeoNav](./App-GeoNav) |

## APRS TX

This screen previews and sends your position beacon. It uses the position of your profile. A recent live position sent by K5Viewer replaces it for the transmission, without changing the profile.

![APRS TX showing the beacon to send](images/aprstx.png)

| Key | Action |
| --- | --- |
| `M` | send the beacon now |
| `UP` / `DOWN` | scroll through the preview |
| `1` / `F`, then `1` | raise or lower the modulation level by 4, from 10 to 127 |
| `2` / `F`, then `2` | raise or lower the twist, from -4 to +8 |
| `3` | beacon interval: off, 1, 5, 15, 30, or 60 minutes |
| `F`, then `3` | turn the periodic beacon off |
| `*` | switch between normal and compact text |

The interval runs while this screen is open. With `AprsBn` on, the firmware continues it after you close the app. Level, twist, and interval are saved.

You can check the level and twist on a second radio with [AF Spectro](./App-AF-Spectro).

## APRS MSG

This screen sends a message to another station. It works like the editor: a list of three entries on the left, `To`, `Text`, and `Send`, and the content of the selected one on the right.

![APRS MSG ready to send a message](images/aprsmsg.png)

| Key | Action |
| --- | --- |
| `UP` / `DOWN` | select `To`, `Text`, or `Send` |
| `M` on `To` or `Text` | open the field |
| `M` on `Send` | send the message |
| `EXIT` | close APRS |

`Send` shows the destination, the transmit frequency, the message number (`ID`), and the attempts already made (`TRY`). If something is missing, it shows `Set To` or `Set Text`.

### Writing the message

The destination holds up to 9 characters, for example `F4HWN-7`, and the text up to 67.

![APRS MSG with the text field open](images/aprsmsg-edit.png)

| Key | Action |
| --- | --- |
| `0` to `9` | type a letter by repeated presses; hold the key to type its digit |
| `UP` / `DOWN` | move the cursor |
| `*` | input mode: `ABC` or `123` for the destination; `ABC`, `abc`, or `123` for the text |
| `F` | erase the character before the cursor |
| `M` | confirm the field |
| `EXIT` | cancel the changes |

In the destination, `1` types the dash. `Invalid value` means that the destination is not a valid callsign.

The destination and the text are kept after you close the app or switch the radio off. Updating the app erases them.

### Sending and acknowledgement

The message is sent up to three times, 30 seconds apart, and stops as soon as the acknowledgement arrives. A capsule at the top of the screen shows the state:

| State | Meaning |
| --- | --- |
| `TRANSMIT` | transmitting |
| `WAIT ACK` | sent, waiting for the acknowledgement |
| `ACK` | the other station acknowledged the message |
| `NO ACK` | no answer 30 seconds after the third transmission |
| `Set MyCall` | `MyCall` is empty, or is not usable for APRS |
| `NOT SENT` | the transmission was refused |

Opening a field, sending again, or leaving the screen cancels the remaining attempts. Moving through the list does not.

### Automatic acknowledgements

With `AprsAk` on, the radio answers the numbered messages addressed to you, whether the app is open or closed:

* on the RX and MSG screens, the app sends the acknowledgement itself, as soon as the channel is clear and no key is pressed. It takes less than a second, and you do not lose the message you are writing
* with the app closed, the firmware runs the app silently. `AprsRx` must be on
* on the TX screen and in the editor, the receiver is off, so messages are not received
* the digipeater does not acknowledge messages. The acknowledgement leaves only if you close the app within 30 seconds

An acknowledgement that could not be sent within 30 seconds is dropped. The other station gets it when it repeats its message.

## APRS DIGI

The digipeater repeats nearby frames once, to help weak stations reach a main digipeater. It identifies with your `MyCall` and SSID `-3`.

![APRS DIGI with its counters](images/aprsdigi.png)

| Key | Action |
| --- | --- |
| `1` | accepted paths: `W1` for `WIDE1-1` only, `W12` for `WIDE1-1` and `WIDE2-1` |
| side button 2️⃣ held, or `EXIT` | stop the digipeater and return |

It runs only while its screen is open. A frame is repeated only when the squelch stays closed for a short random time, so use a squelch other than 0. Duplicates heard within 30 seconds are ignored. `WIDE2-2` and longer paths are not repeated.

The counters show the accepted frames (`RX`), the repeats (`DIGI`), the duplicates (`DUP`), and the other dropped frames (`DROP`). The state is `WAIT`, `HOLD` (a frame waits for a clear channel), `TX`, `DENIED`, or `Set MyCall`.

> [!CAUTION]
> A digipeater in the wrong place makes a busy channel worse. Coordinate with the local APRS community before you use one.

## APRS Edit

The editor has seven fields. Select one with `UP` / `DOWN` and press `M` to open it. In a field, `M` saves and `EXIT` cancels.

![APRS Edit on the Call field](images/aprsedit.png)

| Field | How to edit it |
| --- | --- |
| `Call` | your `MyCall` callsign, for all the apps; `*` switches between `ABC` and `123` |
| `SSID` | `0` to `9`, or `UP` / `DOWN` for 0 to 15 |
| `Lat`, `Lon` | type the digits, move with `UP` / `DOWN`, and press `*` for N/S or E/W |
| `Path` | `DIRECT`, `WIDE1-1`, `WIDE1-1,WIDE2-1`, `ARISS`, `WIDE2-2`, or `WIDE1-1,WIDE2-2` |
| `Symbol` | `UP` / `DOWN` through 49 symbols; the number keys jump through the list; on an alternate symbol, `*` chooses an overlay and `F` removes it |
| `Comm.` | up to 64 characters; `*` cycles through `ABC`, `abc`, and `123` |

`F` erases the character before the cursor in `Call` and `Comm.`. Holding a number key there types the digit.

## Testing messages between two radios

1. Give each radio its own `MyCall` and SSID, on the same simplex frequency, with low power.
1. On radio B, set `AprsAk` to `ON` and open the RX screen. To test with the app closed, also set `AprsRx` to `ON`.
1. On radio A, open the MSG screen, enter the callsign and SSID of B in `To`, type a `Text`, then select `Send` and press `M`.
1. Radio A shows `WAIT ACK`, then `ACK`.

## Related pages

* [GeoNav](./App-GeoNav)
* [KISS TNC](./App-KISS-TNC)
* [Menu](./Menu)
* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
