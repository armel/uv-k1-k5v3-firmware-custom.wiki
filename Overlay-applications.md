> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/Overlay-applications/).

# Overlay applications

This page describes the applications in the current `Labs` catalog: what they do and how to control them. Availability in a stable release depends on the app files published for that firmware version. For installation, compatibility, and developer information, see [Overlay apps](./Overlay-apps).

> [!NOTE]
> Navigation keys depend on the radio and the `SetNav` setting: `UP` / `DOWN` on UV-K5, or `LEFT` / `RIGHT` on UV-K1. In the tables below, `UP/LEFT` and `DOWN/RIGHT` refer to these equivalent keys.

## Starting an application

1. Install a compatible `.app` file with [UV Studio](./UV-Studio#apps-labs).
1. From the normal radio screen, press `F`, then `7 VOX`.
1. Select an installed application with `UP/LEFT` or `DOWN/RIGHT`.
1. Press `M` to launch it.

In most applications, `EXIT` closes the application and returns to the launcher or normal radio screen. Some radio applications can also be assigned directly to a programmable key through the normal action picker.

## Application summary

| Application | Purpose |
| --- | --- |
| `Broadcast FM` | Full-featured broadcast FM receiver with VFO, memories, and station scanning |
| `FoxHunt` | Signal-strength and direction-finding aid with history, attenuation, and audio guidance |
| `Beacon` | Repeating ARDF-style Morse beacon using the selected transmit VFO |
| `Beam` | Transfer one channel configuration between compatible radios over the air |
| `EPIRB 406` | Receive and decode first-generation Cospas-Sarsat 406 MHz beacon messages |
| `ACARS RX` | Receive and browse VHF ACARS aircraft data-link messages |
| `APRS TX` | Send an APRS position packet from the selected transmit VFO |
| `APRS RX` | Receive, decode, and browse APRS packets on the selected receive VFO |
| `APRS DIGI` | Repeat eligible `WIDE1-1` or `WIDE2-1` APRS packets as a fill-in digipeater |
| `CW Decode` | Decode keyed-carrier Morse (A1A) from the selected receive VFO |
| `CW Keyer` | Send manually keyed carrier Morse from the selected transmit VFO |
| `SSTV` | Send the boot logo and receive monochrome SSTV pictures in 14 modes |
| `SystemInfo` | Inspect firmware, hardware, battery, memory, and channel statistics |
| `Breakout` | Brick-breaking game |
| `Tetris` | Falling-block game with scoring, levels, and a saved best score |
| `Cube3D` | Animated 3D shape viewer with solid/wire rendering and adjustable zoom |
| `Plasma` | Nine animated demoscene-style scenes with three rendering modes |
| `Spectrum3D` | Live radio spectrum displayed as a scrolling 3D ridge-line landscape |
| `Minesweeper` | Minesweeper game with a first move that is always safe |
| `Snake` | Classic grid-based snake game with a saved best score |
| `Rapid Roll` | Platform game where a rolling ball must keep descending past hazards |
| `Space Impact` | Side-scrolling space shooter with automatic fire, missiles, and bosses |

## Broadcast FM

`Broadcast FM` is a complete BK1080 broadcast receiver. It provides frequency and memory modes, four broadcast bands, manual seek, automatic station discovery, and 48 FM memories shared with the resident FM radio.

While this application is running, the normal BK4819 receive and dual-watch functions are suspended. Changes to FM memories are committed safely when the application exits.

| Key | Action |
| --- | --- |
| `0`–`9` | Enter a frequency in VFO mode, or a two-digit memory number in MR/save mode |
| `UP/LEFT` or `DOWN/RIGHT` | Tune one step in VFO mode; select the previous/next stored station in MR mode; choose a save slot; change seek direction while scanning |
| `*` | Start manual seek; stop an active scan |
| `F`, then `*` or hold `*` | Start automatic scanning and rebuild the FM memory list |
| `M` in VFO mode | Open `SAVE?`; press `M` again to save in the selected slot |
| `M` in MR mode | Open `DEL?`; press `M` again to delete the selected memory |
| `F`, then `1` or hold `1` | Select the next broadcast band |
| `F`, then `3` or hold `3` | Switch between VFO and MR modes |
| `F`, then `0` or hold `0` | Exit the application |
| `EXIT` | Erase the last entered digit, cancel a save/delete prompt, or exit |

> [!WARNING]
> Automatic scanning clears and rebuilds the FM memory list before storing the stations it finds.

## FoxHunt

`FoxHunt` helps locate a transmitter using the selected receive VFO. It shows corrected signal strength in dBm, an IARU-style S-meter, peak and minimum levels, trend information, and either a bar graph or signal history. Selectable attenuation extends the useful range close to a strong transmitter.

| Key | Action |
| --- | --- |
| `1` | Toggle between the bar graph and signal history |
| `2` | Select the next audio mode: off, strength beeps, or continuous station audio |
| `3` | Increase attenuation |
| `F`, then `2` | Select the previous audio mode |
| `F`, then `3` | Decrease attenuation |
| `UP/LEFT` or `DOWN/RIGHT` | Increase/decrease attenuation directly |
| `M` | Reset the peak, minimum, and trend reference values |
| Hold `F` | Lock or unlock the application keypad |
| `EXIT` | Exit while the keypad is unlocked |

The graph, audio mode, and attenuation setting are saved for the next launch. The two navigation keys remain available while the application keypad is locked.

## Beacon

`Beacon` repeatedly transmits an ARDF-style Morse identifier on the selected transmit VFO. It alternates between a configurable transmit window and idle period. Available identifiers are `MOE`, `MOI`, `MOS`, `MOH`, `MO5`, `MO`, and `CALL`; `CALL` sends the configured callsign followed by `MOE`.

For `CALL`, the callsign comes from CHIRP `Message Line 1`, the same setting used by `APRS TX` and `APRS DIGI`. After changing it in CHIRP, upload the settings to the radio before launching the app. See [Programming with CHIRP](./Programming-with-CHIRP#callsign-for-aprs-tx-aprs-digi-and-beacon).

| Key | Action |
| --- | --- |
| `1` | Increase the transmit duration in 5-second steps (`5`–`60` seconds) |
| `2` | Increase the idle duration in 5-second steps (`5`–`240` seconds) |
| `3` | Select the next identifier |
| `4` | Toggle `TONE` / `CARR` keying |
| `F`, then `1` / `2` / `3` / `4` | Change the corresponding setting in the reverse direction |
| `M` during transmission | Stop the current transmit window and begin the idle period |
| `M` while idle | Restart the complete idle countdown |
| Hold `F` | Lock or unlock all application controls |
| `EXIT` | Stop safely and exit while controls are unlocked |

The first transmission starts immediately. Duration, idle time, identifier, and keying mode are saved for the next launch. If the resident firmware refuses transmission, the application displays `TX OFF` and does not transmit.

> [!WARNING]
> Beacon transmits automatically. Check the selected VFO, frequency, power, antenna, callsign, duty cycle, and local regulations before launching it.

## Beam

`Beam` transfers the selected VFO or memory-channel configuration between compatible radios. The sending radio transmits the channel data over the air; the receiving radio stores a valid packet in the first free memory.

| Key | Action |
| --- | --- |
| `UP/LEFT` or `DOWN/RIGHT` | Toggle between transmit (`BEAM TX`) and receive (`BEAM RX`) modes; also stop an active receive operation |
| `M` in TX mode | Send the selected channel configuration |
| `M` in RX mode | Start waiting for a Beam packet |
| `EXIT` | Stop receiving or exit the application |

The display reports `SENT`, `RECEIVED`, `MEM FULL`, or `ERROR` as appropriate. Only one received channel is committed per launch; exit and reopen Beam before receiving another.

## EPIRB 406

`EPIRB 406` is a receive-only decoder for first-generation Cospas-Sarsat 406 MHz distress-beacon messages. It decodes every location format defined by C/S T.001 Issue 4 Revision 11, including standard, national, RLS, ELT(DT), and user-location messages. It displays the beacon's 15-hexadecimal identifier, country code, protocol, position when available, self-test/long/short status, internal or external position source, `121.5 MHz` homing flag, BCH validation results, burst RSSI, and decoder counters.

Before launching the app, select FM with wide bandwidth on the receive VFO. `406.031 MHz` covers the first-generation channels from approximately `406.025` to `406.040 MHz`. Launch the app while no burst is in progress so that it can measure the noise floor. It detects a burst about `10 dB` above that floor and samples it for up to `900 ms`.

The five most recent decoded messages are kept in RAM, newest first. The fixed heading shows the 15-hexadecimal identifier and, when the history contains several messages, the selected position such as `2/5`. Scrollable details show the country and protocol, coordinates, position source and flags, message type, frame number, and burst RSSI. `RAW ID` identifies a spare location code and `CANCEL` an ELT(DT) cancellation message. The two fixed bottom rows show the current receive frequency and tuning offset, live RSSI and noise floor, compact complete-frame and failed-capture counters (`FR` and `ER`), the most recent `NS` or `CUT` error, and the selected message's BCH result. Before the first frame, `WAITING...` blinks on screen.

| Key | Action |
| --- | --- |
| `UP/LEFT` or `DOWN/RIGHT` | Scroll the selected message; at an end, press again to select the newer or older message |
| `*` | Switch between normal and compact views; the selected view is saved on exit |
| `4` or `6` | Tune `−5 kHz` or `+5 kHz` from the selected VFO, up to `±50 kHz` |
| `5` | Return to the selected VFO frequency |
| `1` | Turn the speaker on or off; the setting is saved on exit |
| `M` | Clear all five messages and the decoder counters |
| `EXIT` | Exit and restore normal VFO tuning |

The speaker is off by default and is not required for decoding: the app continues sampling the receiver's audio signal internally while the speaker is muted. The message history is lost when the app exits. The tuning offset is also temporary and exists only while the app is running. The display remains lit while waiting for bursts, and frames with invalid BCH data are identified rather than silently presented as valid messages.

> [!CAUTION]
> `406.0–406.1 MHz` is reserved internationally for satellite distress beacons. Never transmit test frames, activate a real beacon, or perform on-air experiments in this band except under the control of the competent rescue authorities. Use only lawful shielded or alternative-frequency bench tests. The `EPIRB 406` app itself is receive-only.

## ACARS RX

`ACARS RX` is a receive-only decoder for the VHF ACARS aircraft data link. It samples the radio's AM audio, demodulates the `2400 bit/s` MSK signal, checks odd character parity and the complete 16-bit block check sequence, and keeps the three most recent valid messages in RAM. Select an active local ACARS frequency in AM before launching the app; reception depends strongly on nearby air traffic, antenna, and obstructions.

The heading shows the aircraft address and, when present, the flight identifier. The body contains the message label and printable application text. Decoded view recognizes link-test (`Q0`), Media Advisory (`SA`), MIAM (`MA`), and ARINC 622 ATS (`A6`, `AA`, `B6`, `BA`) messages; for `H1`, it also extracts the sublabel and optional Message Function Identifier. Unknown or proprietary content remains available in raw view.

| Key | Action |
| --- | --- |
| `UP/LEFT` or `DOWN/RIGHT` | Scroll within the selected message; at an end, press again to select the newer or older message |
| `*` | Switch between the normal three-row view and compact four-row view |
| `1` | Enable or mute received audio |
| `F` | Switch between decoded and raw payload views |
| `2` | Clear the three-message history and all decoder counters |
| `EXIT` | Exit the application |

The speaker is not required for decoding. When enabled, it opens only after a complete ACARS header has been recognized, which avoids continuous noise while waiting. The selected font size and speaker state are saved; messages and counters are discarded on exit.

After a valid message, the bottom line shows its RSSI, the total valid-frame count (`RX`), and the number repaired before passing the checksum (`FIX`). Before the first valid message, it instead shows audio level (`ADC`), detected headers (`SYN`), checksum failures (`CRC`), and parity failures (`PAR`). A changing `ADC` value with `SYN 0` means that audio reaches the app but the modem has not locked.

> [!NOTE]
> ACARS messages are terse operational data, and many payload fields are airline-specific. The app deliberately does not claim to decode proprietary fields or the complete ASN.1 ARINC 622 payload.

## APRS TX

`APRS TX` sends one APRS position packet on the selected transmit VFO whenever `PTT` or `M` is pressed. It uses an AX.25 UI frame with Bell 202 AFSK at `1200 baud`. The source callsign comes from CHIRP `Message Line 1`, the same setting used by `APRS DIGI` and `Beacon`; the position, SSID, path, and symbol can be edited on the radio. The destination and comment are supplied by the app build.

Before launching the app, select the desired frequency, FM modulation, power, and transmit VFO. In CHIRP, set `Message Line 1` to a plain callsign of one to six letters or digits, then upload the settings to the radio. Spaces are ignored; an empty, longer, or invalid callsign produces `No boot callsign` and transmission is refused. See [Programming with CHIRP](./Programming-with-CHIRP#callsign-for-aprs-tx-aprs-digi-and-beacon).

| Key | Action |
| --- | --- |
| `PTT` or `M` | Send one APRS frame |
| `UP/LEFT` or `DOWN/RIGHT` | Scroll the displayed frame; hold to continue scrolling |
| `1` / `F`, then `1` | Increase/decrease the AFSK tone level (deviation) |
| `2` / `F`, then `2` | Increase/decrease the `2200 Hz` tone twist |
| `3` | Open the position, SSID, path, and symbol editor |
| `*` | Switch between scroll and compact frame views |
| `F` | Arm or cancel the reverse direction for the next adjustable control |
| `EXIT` | Save the settings and exit |

In the editor, use `UP/LEFT` and `DOWN/RIGHT` to move between the latitude digits, `N/S`, longitude digits, `E/W`, SSID, path, and symbol. Number keys replace a selected coordinate digit. Press `*` to change the hemisphere or advance the selected SSID, path, or symbol; use `F`, then `*` for the previous value. Press `M` to validate and keep the changes, or `EXIT` to cancel them. Coordinates use APRS degrees and minutes (`DDMM.hhN` and `DDDMM.hhE`). Available paths are `DIRECT`, `WIDE1-1`, and `WIDE1-1,WIDE2-1`.

The app saves the tone level, twist, position, SSID, path, symbol, and view. It temporarily removes any CTCSS/DCS tone from the transmitted AFSK and restores normal radio operation when it exits.

> [!WARNING]
> APRS TX transmits your configured position and callsign. Check the frequency, VFO, power, path, location, antenna, and local regulations before sending. Use a suitable simplex test frequency rather than an APRS channel while adjusting the tone level or twist.

## APRS RX

`APRS RX` continuously listens for AX.25 UI frames using Bell 202 AFSK at `1200 baud`. Select the APRS frequency and FM modulation before launching it. The app keeps the five most recent valid frames in RAM and shows the source, destination, path, information field, received signal strength, and a `20 × 20` APRS symbol when one is recognized.

Mic-E and standard uncompressed positions are decoded into readable coordinates and related information. Compressed positions and other payloads remain available as frame text. A frame must have a valid FCS and the expected AX.25 UI control and PID fields before it is added to the history.

| Key | Action |
| --- | --- |
| `UP/LEFT` or `DOWN/RIGHT` | Scroll within the current frame; press again at an end to show the newer/older frame |
| `*` | Switch between normal and compact frame views |
| `1` | Turn the received audio speaker on/off |
| `2` | Clear the frame history and counters |
| `EXIT` | Exit the application |

The speaker is not needed for decoding and is off on first use. When enabled, it follows the radio's normal squelch setting, so received packets can be heard without leaving the speaker open on noise; `SQL 0` keeps it open. Squelch never gates the decoder itself. The speaker setting and frame view are saved; received frames are not retained after leaving the app. Packet sampling continues while the app is open, so key and screen updates can be briefly deferred during an incoming frame.

## APRS DIGI

`APRS DIGI` is a deliberately limited fill-in digipeater. It receives valid AX.25 UI frames using Bell 202 AFSK at `1200 baud`, replaces the first eligible unused path address with its own callsign and SSID `-3`, recalculates the FCS, and retransmits the frame. The source, destination, information field, and remaining path are preserved.

Before launching the app, select the desired APRS frequency in FM, choose the transmit power, and set a non-zero squelch level. Set CHIRP `Message Line 1` to a plain callsign of one to six letters or digits and upload the settings to the radio. An empty or invalid callsign leaves the app in `NO CALL` state and prevents operation. See [Programming with CHIRP](./Programming-with-CHIRP#callsign-for-aprs-tx-aprs-digi-and-beacon).

| Key | Action |
| --- | --- |
| `1` | Toggle between `W1` and `W12` modes |
| `EXIT` | Stop the digipeater and exit |

In the default `W1` mode, the first unused path address must be exactly `WIDE1-1`. In `W12` mode, either `WIDE1-1` or `WIDE2-1` is accepted. `WIDE2-2` and larger hop counts are not supported. The selected mode is saved when the app exits.

The app suppresses the eight most recent logical packets for up to `30 seconds`, ignoring path and FCS, and drops a frame that already contains its own used callsign to prevent loops. Only one frame can wait for transmission. After accepting a packet, the app waits for the squelch to remain closed for a randomized `100–227 ms`; if the channel does not become available within `3 seconds`, the packet is dropped. Hearing the same logical packet from another digipeater during that wait cancels the queued copy.

The display reports valid frames (`RX`), retransmissions (`DIGI`), logical duplicates (`DUP`), and all other rejected or expired frames (`DROP`). It also shows the current state, selected `W1`/`W12` mode, receive frequency, and RSSI of the most recently decoded frame.

> [!WARNING]
> `APRS DIGI` transmits automatically. Check the frequency, modulation, power, antenna, callsign, squelch, coverage, local APRS coordination, and regulations before launching it. For bench tests, use minimum power and a lawful simplex test frequency rather than the live APRS channel.

## CW Decode

`CW Decode` is a receive-only Morse decoder for keyed RF carriers (A1A). It detects the carrier from the RSSI envelope and uses the BK4829 USB baseband output as a product detector so the signal can also be heard. The receiver is internally tuned `700 Hz` below the frequency shown on screen; this audio path does not affect RSSI-based decoding. An audio-frequency Morse tone carried by a continuous FM or AM signal does not change the RSSI envelope and therefore is not what this app is designed to decode.

Before launching the app, select the intended receive VFO and frequency. Keep the channel quiet during the approximately `1.2-second` `KEEP CHANNEL QUIET` calibration. The initial detection threshold is `4 dB` above the measured quiet-channel level. Sending `VVV` first gives the adaptive timing estimator a clean pattern from which to settle. Its automatic start-up range is approximately `8` to `22 WPM`; key `2` can bias the initial estimate toward faster sending, or `F`, then `2` toward slower sending.

The upper status row shows the detection threshold (`THR`), adaptive `WPM` estimate, and live `RSSI`; threshold and signal values are in dBm. The bottom row shows the Morse pattern currently being assembled and the receive frequency. Scroll marks indicate text outside the visible area, the speaker icon means that receive audio is enabled, a boxed `F` means that the next adjustable control will run in reverse, and `AGC` indicates that automatic receiver gain is enabled.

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
| `M` | Open the help page; press `M` or `EXIT` to return |
| `F` | Arm or cancel the reverse direction for the next adjustable control |
| `EXIT` | Save the settings and exit |

Decoding and audio continue while the help page is open, but the setting and scrolling controls are inactive until you return. The app recognizes letters `A`–`Z`, digits `0`–`9`, and the symbols `+`, `=`, and `/`; malformed or unsupported patterns appear as `?`. A normal word gap inserts a space when the next carrier starts. A silence of `15` dot units ends the sequence without creating an empty line; any pending space or line break is inserted when the next carrier begins. New input resumes automatic following after manual scrolling. The history holds up to `256` characters and discards the oldest complete display row when full.

The font, threshold margin, AGC mode, and speaker state are saved. The decoded text and learned timing are not retained after exit; timing is relearned on every launch. For transmitter tests, use the lowest practical power or attenuated/dummy-load coupling, choose a lawful quiet frequency, and avoid overloading the receiver.

## CW Keyer

`CW Keyer` sends manually keyed A1A-style carrier Morse on the selected transmit VFO. It supports a straight key and a single-paddle-at-a-time automatic keyer. `PTT` is always a straight key; the two side keys can either act as additional straight keys or send automatic dits and dahs with opposite-element memory.

The main screen shows the operating frequency and six settings: `STRAIGHT` / `PADDLE`, `WPM`, receive `TONE`, semi-break-in delay (`BK`), `DIT-DAH` / `DAH-DIT` side-key order, and crystal correction (`XTAL`). The speaker icon means that the receive CW audio path is enabled. A boxed `F` means that the next setting adjustment will run in reverse.

| Key | Action |
| --- | --- |
| `PTT` | Key a straight carrier in either mode |
| `SIDE1` or `SIDE2` in `STRAIGHT` mode | Key a straight carrier |
| `SIDE1` or `SIDE2` in `PADDLE` mode | Send automatic dits or dahs with element memory |
| `UP/LEFT` or `DOWN/RIGHT` | Tune the app frequency in `100 Hz` steps; hold to repeat |
| `0` | Enable or mute the continuously open CW receive audio path |
| `1` | Switch between `STRAIGHT` and `PADDLE` modes |
| `2` | Increase keyer speed from `5` to `40 WPM` |
| `3` | Increase the receive CW tone from `300` to `900 Hz` in `50 Hz` steps |
| `4` | Increase the semi-break-in delay from `250` to `1500 ms` in `50 ms` steps |
| `5` | Swap the `SIDE1` / `SIDE2` dit and dah assignments |
| `6` | Increase crystal correction in `0.01 ppm` steps |
| `F`, then `1`–`6` | Apply the corresponding setting in reverse; two-state settings toggle |
| `M` | Stop transmitting and open the help page; press `M` or `EXIT` to return |
| `EXIT` | Stop safely, save the settings, and exit |

The frequency adjustment is local to the app, is applied equally to CW receive and transmit, and resets when the app exits; it does not alter the resident VFO. The receive path uses USB and tunes below the carrier by the selected tone frequency. When the speaker is enabled it remains open during reception so the start of a dit is not clipped by FM squelch.

The default settings are `18 WPM`, a `700 Hz` receive tone, a `300 ms` semi-break-in delay, and `+2.77 ppm` crystal correction. A positive correction means that the uncorrected carrier was high, so the app lowers the programmed transmit frequency proportionally. Speed, mode, side-key order, crystal correction, receive tone, break-in delay, and speaker state are saved. A continuous mark is limited to ten seconds; release the key before transmitting again. Paddle mode is not true iambic A/B squeeze keying because the app can read only one key at a time, and no transmit sidetone is generated because that would modulate the carrier and turn the signal into MCW.

> [!WARNING]
> CW Keyer transmits whenever `PTT` or an active side key is pressed. Check the selected VFO, frequency, power, antenna, crystal correction, and local regulations before keying. The first transmitter setup can produce a brief RF transient before the app removes PA drive; verify the signal with a spectrum analyzer or SDR before assuming that the shaped keying envelope is clean on every band and power level.

## SSTV

`SSTV` receives pictures and can transmit the radio's custom boot logo. It recognizes 14 VIS-selected modes: Robot 36/72, Martin M1/M2, Scottie S1/S2/DX, and PD50/90/120/160/180/240/290. Received colour information is converted to monochrome for the radio display; choose a sharp 1-bit threshold or a dithered rendering better suited to photographs.

Set the receive/transmit VFO to FM before launching the app. It begins listening immediately. A recognized VIS starts reception and the picture is drawn progressively across the complete screen.

| Key | Action |
| --- | --- |
| `PTT` or `M` | Send the boot logo in the selected TX mode |
| `1` / `F`, then `1` | Select the next/previous TX mode |
| `2` | Switch between `1-BIT` and `DITHER` rendering |
| `3` | Turn the received audio speaker on/off |
| `4` | Switch between the received picture and information screen |
| `F` | Arm or cancel the reverse direction for the next mode change |
| `EXIT` | Abort an active TX/RX or leave the picture view; from the information screen, exit the app |

The information screen shows the transmit mode, rendering method, receive frequency, speaker state, and reception/transmission status. The transmit mode, rendering method, and speaker state are saved. If no boot logo has been uploaded, the transmitted image is blank/black.

> [!WARNING]
> Some SSTV modes keep the transmitter active for several minutes—up to about 289 seconds for PD290. Use an appropriate frequency and power level, respect the radio's duty cycle, and comply with local regulations. For announced ARISS SSTV events, receive only on the published frequency and schedule unless you are separately authorized to transmit.

## SystemInfo

`SystemInfo` is a read-only diagnostic viewer for the running Labs firmware and radio. It presents a smoothly scrolling report organized into seven sections:

| Section | Information shown |
| --- | --- |
| `FIRMWARE` | Edition, version, build date/time and commit |
| `SYSTEM` | MCU, CPU frequency, overlay ABI/API, uptime, temperature, reset source, Flash/RAM use and live memory statistics, clocks, protection, boot, watchdog, and Flash configuration |
| `BATTERY` | Voltage, estimated percentage, and configured battery type |
| `MEMORY` | Used channels and scan lists; channel counts by band, modulation, bandwidth, and selective-call type |
| `IDENTITY` | MCU unique-ID words |
| `CODE` | QR code for the firmware project |
| `WIKI` | QR code for this documentation |

| Key | Action |
| --- | --- |
| `UP/LEFT` or `DOWN/RIGHT` | Scroll one row; hold to repeat |
| `EXIT` | Exit the application |

Battery, uptime, temperature, and live memory values refresh while they are visible. Other keys have no action. `SystemInfo` does not modify radio settings. It is separate from the resident `SysInf` menu item, which provides a smaller firmware/build overview without installing an overlay app.

## Breakout

`Breakout` is a compact brick-breaking game with 18 bricks, five starting balls, score, and level tracking. Clearing the wall starts the next level and awards an extra ball.

| Key | Action |
| --- | --- |
| `4` or `UP/LEFT` | Move the paddle left |
| `0` or `DOWN/RIGHT` | Move the paddle right |
| `M` | Pause or resume; after `GAME OVER`, start the prepared new game |
| `EXIT` | Exit the application |

Game progress is not retained after leaving the application.

If the screen saver activates during a game, Breakout pauses automatically and resumes after wake-up without advancing the ball or changing the game state.

## Tetris

`Tetris` uses a 16 × 16 visible well, a shuffled seven-piece bag, ghost piece, next-piece preview, score, lines, and levels. The best score is saved between launches.

| Key | Action |
| --- | --- |
| `4` or `UP/LEFT` | Move left |
| `6` or `DOWN/RIGHT` | Move right |
| `M` or `2` | Rotate the piece |
| `8` | Soft drop |
| `*` or `0` | Hard drop |
| `F` | Pause or resume |
| `M`, `*`, or `0` after game over | Start a new game |
| `EXIT` | Exit the application |

Movement and soft drop repeat while their keys are held.

## Cube3D

`Cube3D` renders rotating 3D objects across the complete display. Ten shapes are available: cube, octahedron, tetrahedron, diamond, icosahedron, cuboctahedron, hexagonal prism, pentagonal gem, globe, and dodecahedron. Wire mode draws every edge and dots the far side for depth; solid mode removes hidden back-facing edges. The globe uses a dedicated latitude/longitude renderer.

| Key | Action |
| --- | --- |
| `UP/LEFT` or `DOWN/RIGHT` | Increase/decrease rotation speed (`1`–`16`) |
| `F`, then `UP/LEFT` or `DOWN/RIGHT` | Zoom in/out through eight levels (`62.5%`–`150%`) |
| `1`–`9` | Select a shape directly; `9` selects the globe |
| `*` | Select the next shape |
| `F`, then `*` | Toggle wire/solid hidden-line rendering |
| `F` | Arm or cancel the modified action for the next navigation key or `*` |
| `0` | Reset the orientation and zoom |
| `M` | Pause or resume |
| `EXIT` | Exit the application |

The dodecahedron is shape 10 and is reached with `*` after the globe. The status line shows the current shape, the `F` indicator while a modified action is armed, and `PAUSE` when stopped. Shape, speed, zoom, and rendering mode return to their defaults each time the app is launched.

## Plasma

`Plasma` displays nine animated full-screen scenes: `CLASSIC`, `RIPPLE`, `SILK`, `DUNES`, `WARP`, `MOIRE`, `ZONE`, `BLOBS`, and `LAVA`. The scenes combine moving sine fields, radial ripples, Fresnel-style interference, or metaballs. Three rendering modes are available: sweeping bands, ordered dithering, and iso-contours.

| Key | Action |
| --- | --- |
| `UP/LEFT` or `DOWN/RIGHT` | Increase/decrease animation speed (`1`–`8`) |
| `1`–`9` | Select a scene directly and disable automatic cycling |
| `*` | Cycle `BANDS`, `DITHER`, and `CONTOUR` rendering |
| `0` | Invert the display |
| `F` | Enable or disable automatic pattern cycling |
| `M` | Pause or resume |
| `EXIT` | Exit the application |

A temporary status-line capsule identifies each scene or setting change. The selected scene, rendering mode, speed, inversion, and automatic-cycling state are saved between launches.

## Spectrum3D

`Spectrum3D` turns the live spectrum around the selected receive VFO into a scrolling 3D ridge-line landscape. Each 64-point sweep adds a new line, with signal peaks appearing as mountains. Four spans are available, from `±200 kHz` to `±1.6 MHz`, and the frequency and viewing angle can be adjusted while the display runs.

| Key | Action |
| --- | --- |
| `UP/LEFT` or `DOWN/RIGHT` | Move the center frequency up/down by one spectrum point; hold to repeat |
| `1` / `F`, then `1` | Move the center frequency up/down by `6.25 kHz` |
| `3` / `F`, then `3` | Select a wider/narrower span |
| `4` / `6` | Rotate the landscape left/right |
| `2` / `8` | Increase/decrease the viewing pitch |
| `5` | Reset the viewing angle |
| `0` | Enable or disable automatic listening to the strongest detected peak |
| `*` | Cycle the landscape speed (`1`, `2`, or `4` sweeps per line) |
| `M` | Hold or resume the spectrum |
| `EXIT` | Exit the application |

When listening is enabled, a speaker icon appears in the status line. The app refines the strongest peak's frequency, plays it through the radio, and resumes sweeping after the signal fades. The landscape continues advancing from that signal while it is being heard. Starting the screen saver pauses both sweeping and audio until wake-up.

The span, landscape speed, yaw, and pitch are saved between launches. Spectrum3D keeps its sweep inside the receiver's supported frequency regions and restores the normal receiver settings when it exits.

## Minesweeper

`Minesweeper` is played on a `15 × 6` field containing 12 mines. The mines are placed only when the first tile is revealed, outside that tile and its neighbours, so the first move is always safe. Reveal every safe tile or correctly flag all 12 mines to win.

| Key | Action |
| --- | --- |
| `1`–`9` | Move the cursor in the corresponding keypad direction; `5` keeps it in place |
| `*` | Reveal the selected tile |
| `F` | Place or remove a flag on the selected hidden tile |
| `M`, `*`, or `0` on the title or after a game | Start a new game |
| `EXIT` | Exit the application |

The cursor wraps around at the edges, and holding a direction key repeats the movement. Flood opening automatically reveals the safe area around an empty tile. The status line shows the number of flags remaining; after a loss, it also exposes the mines and marks incorrect flags. Game progress is not retained after leaving the application.

## Snake

`Snake` is a classic Nokia-style game played on a `31 × 13` grid. Eat the food to grow the snake and score `10` points. Hitting the border or the snake's own body ends the game. The best score is saved between launches.

| Key | Action |
| --- | --- |
| `2` or `3` | Move up |
| `4` or `5` | Move left |
| `6` or `0` | Move right |
| `8` or `9` | Move down |
| `F` | Pause or resume |
| `M`, `*`, or `0` after game over | Start a new game |
| `EXIT` | Exit the application |

Holding a direction key repeats it. The application refuses an immediate reversal into the snake's own body. If the screen saver activates during a game, Snake pauses and resumes after wake-up.

## Rapid Roll

`Rapid Roll` is a platform game in which the platforms rise toward a spiked ceiling. Move the ball sideways and drop from one safe platform to the next. Spiked platforms, the ceiling, and the bottom of the screen cost a life; crumbling platforms begin to appear from level 3. Hearts award `50` points and restore one life, up to a maximum of five.

| Key | Action |
| --- | --- |
| `4` or `UP/LEFT` | Roll left |
| `6` or `DOWN/RIGHT` | Roll right |
| `F` | Pause or resume |
| `M` after game over | Start a new game |
| `EXIT` | Exit the application |

The game starts with three lives and becomes faster as the level increases. Safe platforms become narrower at higher levels. Progress is not retained after leaving the application. If the screen saver activates during a game, Rapid Roll pauses and resumes after wake-up.

## Space Impact

`Space Impact` is a side-scrolling shooter. The ship fires its main gun automatically, leaving the controls free for vertical movement. Enemy waves use several movement and attack patterns, followed by a boss with a visible health bar at the end of each level.

| Key | Action |
| --- | --- |
| `2` or `UP/LEFT` | Move the ship up |
| `8` or `DOWN/RIGHT` | Move the ship down |
| `5` or `M` | Launch a piercing missile |
| `F` | Pause or resume |
| `M` after game over | Start a new game |
| `EXIT` | Exit the application |

The game starts with three lives and three missiles. The main gun fires automatically. Every 16 enemy kills awards another missile, up to nine. Defeating a boss awards an extra life and missile when below their respective limits. Progress is not retained after leaving the application. If the screen saver activates during a game, Space Impact pauses and resumes after wake-up.

## Related pages

* [Overlay apps](./Overlay-apps)
* [UV Studio](./UV-Studio#apps-labs)
* [Button functions](./Button-functions)
* [FoxHunt](./Fox-Hunt)
* [Beacon](./Beacon)
* [FM broadcast radio receiver](./FM-broadcast-radio-receiver)
