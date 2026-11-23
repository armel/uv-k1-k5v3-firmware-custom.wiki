> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/Overlay-applications/).

# Overlay applications

This page is the catalog for applications available in the `Fusion` edition of firmware `v7.0.0`. Each application has a focused documentation page. For installation, compatibility, updates, and app management, see [Overlay apps](./Overlay-apps).

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 or `LEFT` / `RIGHT` on UV-K1.

## Starting an application

1. Install a compatible `.app` file with [UV Studio](./UV-Studio#apps).
1. From the normal radio screen, press `F`, then `7 VOX`.
1. Select an installed application with the navigation keys.
1. Press `M` to launch it.

In most applications, `EXIT` closes the application and returns to the launcher or normal radio screen. Some radio applications can also be assigned directly to a programmable key through the normal action picker.

## Find an application

Applications are grouped by their primary purpose below. Availability depends on the catalog published for the firmware version installed on the radio.

### Radio and RF

| Application | Purpose |
| --- | --- |
| [`Broadcast FM`](./FM-broadcast-radio-receiver) | Full-featured broadcast FM receiver with VFO, memories, and station scanning |
| [`FoxHunt`](./Fox-Hunt) | Signal-strength and direction-finding aid with history, attenuation, and audio guidance |
| [`Beacon`](./Beacon) | Repeating ARDF-style Morse beacon using the selected transmit VFO |
| [`Sig Finder`](./App-Sig-Finder) | Direction-finding aid with relative signal feedback and distress-homer detection |
| [`CW Decode`](./App-CW-Decode) | Decode keyed-carrier Morse (A1A) with crystal correction and audible USB reception |
| [`CW Keyer`](./App-CW-Keyer) | Send manually keyed carrier Morse with PTT or the radio's side keys |
| [`CW USB`](./App-CW-USB) | Use a passive USB-C straight key or paddle with deliberate transmitter arming |
| [`CW Trainer`](./App-CW-Trainer) | Practise Morse locally with free keying, receive exercises, and listen-then-repeat scoring |
| [`CW Mem`](./App-CW-Mem) | Send nine stored Morse messages from CW Keyer or CW USB |
| [`CW Mem Edit`](./App-CW-Mem-Edit) | Edit the callsign and custom messages used by CW Mem |
| [`CW QSO Auto`](./App-CW-QSO-Auto) | Send and repeat up to 16 personalized Morse messages |
| [`SSTV`](./App-SSTV) | Send the boot logo and receive monochrome SSTV pictures in 14 modes |
| [`Spectrum3D`](./App-Spectrum3D) | Live radio spectrum displayed as a scrolling 3D ridge-line landscape |

### Data, signaling, and decoders

| Application | Purpose |
| --- | --- |
| [`Beam`](./App-Beam) | Transfer one channel configuration between compatible radios over the air |
| [`EPIRB 406`](./App-EPIRB-406) | Receive and decode first-generation Cospas-Sarsat 406 MHz beacon messages |
| [`Scan 406`](./App-Scan-406) | Scan all assigned 406 MHz distress-beacon channels and hand detected bursts to EPIRB 406 |
| [`ACARS RX`](./App-ACARS-RX) | Receive and browse VHF ACARS aircraft data-link messages |
| [`AIS RX`](./App-AIS-RX) | Receive AIS 1 or AIS 2 vessel reports and display identity, position, movement, and voyage data |
| [`ATIS DSC RX`](./App-ATIS-DSC-RX) | Receive marine VHF DSC calls on channel 70, including distress, urgency, safety, routine, and test calls |
| [`ATIS RX`](./App-ATIS-RX) | Decode inland-waterway ATIS station identities at the end of transmissions |
| [`POCSAG RX`](./App-POCSAG-RX) | Receive 512- and 1200-baud POCSAG pages, with optional tone-only-page retention |
| [`Sonde M10`](./App-Sonde-M10) | Decode Meteomodem M10 position, motion, temperature, and humidity telemetry |
| [`Sonde M20`](./App-Sonde-M20) | Decode Meteomodem M20 position, motion, temperature, and humidity telemetry |
| [`Sonde MRZ`](./App-Sonde-MRZ) | Decode MRZ-N1 and MP3-H1 position, motion, temperature, and humidity telemetry |
| [`Sonde RS41`](./App-Sonde-RS41) | Decode classic and newer multi-GNSS Vaisala RS41 position, motion, and battery data |
| [`GeoNav`](./App-GeoNav) | Navigate from the APRS home position to a position handed over by a sonde decoder or APRS RX |
| [`APRS TX`](./App-APRS-TX) | Send an APRS position packet from the selected transmit VFO |
| [`APRS Edit`](./App-APRS-Edit) | Edit the callsign, position, path, symbol, and comment used by APRS TX |
| [`APRS RX`](./App-APRS-RX) | Receive, decode, and browse APRS packets, and open valid positions in GeoNav |
| [`APRS DIGI`](./App-APRS-DIGI) | Repeat eligible `WIDE1-1` or `WIDE2-1` APRS packets as a fill-in digipeater |
| [`KISS TNC`](./App-KISS-TNC) | Connect APRSdroid or another KISS client to a Bell 202 AX.25 radio TNC over USB-C |
| [`ToneCall`](./App-ToneCall) | Send editable ZVEI or CCIR sequential selective calls |

### System and diagnostics

| Application | Purpose |
| --- | --- |
| [`SystemInfo`](./App-SystemInfo) | Inspect firmware, hardware, battery, memory, and channel statistics |
| [`ChannelBook`](./App-ChannelBook) | Browse the active Multiconfig bank by scan list, name, or memory-number range |
| [`Flash Map`](./App-Flash-Map) | Inspect the external-Flash layout and the names stored in firmware and app slots |
| [`Resistor`](./App-Resistor) | Calculate resistance, tolerance, and temperature coefficient from 3–6 colour bands |
| [`AF Scope`](./App-AF-Scope) | View demodulated receive audio as an oscilloscope or steady-tone tuner |
| [`AF Spectro`](./App-AF-Spectro) | Analyse demodulated receive audio with a spectrum, sonogram, peak hold, and twist measurement |
| [`QR Map`](./App-QR-Map) | Show a handed-off position as a phone-scannable map QR code |

### Games and visual demos

| Application | Purpose |
| --- | --- |
| [`Breakout`](./App-Breakout) | Brick-breaking game |
| [`Tetris`](./App-Tetris) | Falling-block game with scoring, levels, and a saved best score |
| [`Cube3D`](./App-Cube3D) | Animated 3D shape viewer with solid/wire rendering and adjustable zoom |
| [`Plasma`](./App-Plasma) | Nine animated demoscene-style scenes with three rendering modes |
| [`Minesweeper`](./App-Minesweeper) | Minesweeper game with a first move that is always safe |
| [`Sokoban`](./App-Sokoban) | Push-box puzzle game with 24 levels and undo |
| [`Snake`](./App-Snake) | Classic grid-based snake game with a saved best score |
| [`Rapid Roll`](./App-Rapid-Roll) | Platform game where a rolling ball must keep descending past hazards |
| [`Space Impact`](./App-Space-Impact) | Side-scrolling space shooter with automatic fire, missiles, and bosses |
| [`Hell Maze`](./App-Hell-Maze) | First-person raycasting maze shooter with textured walls, enemies, and sound effects |

## Compatibility links

The short entries below preserve links and bookmarks that previously targeted a section of this page. Follow the application name for the complete documentation.

## Broadcast FM

Full-featured broadcast FM receiver with VFO, memories, and station scanning. See [Broadcast FM documentation](./FM-broadcast-radio-receiver).

## FoxHunt

Signal-strength and direction-finding aid with history, attenuation, and audio guidance. See [FoxHunt documentation](./Fox-Hunt).

## Beacon

Repeating ARDF-style Morse beacon using the selected transmit VFO. See [Beacon documentation](./Beacon).

## Beam

Transfer one channel configuration between compatible radios over the air. See [Beam documentation](./App-Beam).

## Sig Finder

Direction-finding aid with relative signal feedback and distress-homer detection. See [Sig Finder documentation](./App-Sig-Finder).

## EPIRB 406

Receive and decode first-generation Cospas-Sarsat 406 MHz beacon messages. See [EPIRB 406 documentation](./App-EPIRB-406).

## Scan 406

Scan all assigned 406 MHz distress-beacon channels and hand detected first-generation bursts to EPIRB 406. See [Scan 406 documentation](./App-Scan-406).

## ACARS RX

Receive and browse VHF ACARS aircraft data-link messages. See [ACARS RX documentation](./App-ACARS-RX).

## AIS RX

Receive AIS vessel reports on AIS 1 or AIS 2. See [AIS RX documentation](./App-AIS-RX).

## ATIS DSC RX

Receive VHF Digital Selective Calling on marine channel 70. See [ATIS DSC RX documentation](./App-ATIS-DSC-RX).

## ATIS RX

Decode inland-waterway ATIS station identities at the end of transmissions. See [ATIS RX documentation](./App-ATIS-RX).

## POCSAG RX

Receive and browse 512- and 1200-baud POCSAG pages, with optional tone-only retention. See [POCSAG RX documentation](./App-POCSAG-RX).

## Sonde M10

Decode Meteomodem M10 position, motion, temperature, and humidity telemetry. See [Sonde M10 documentation](./App-Sonde-M10).

## Sonde M20

Decode Meteomodem M20 position, motion, temperature, and humidity telemetry. See [Sonde M20 documentation](./App-Sonde-M20).

## Sonde MRZ

Decode MRZ-N1 and MP3-H1 position, motion, temperature, and humidity telemetry. See [Sonde MRZ documentation](./App-Sonde-MRZ).

## Sonde RS41

Decode classic and newer multi-GNSS Vaisala RS41 position, motion, and battery data. See [Sonde RS41 documentation](./App-Sonde-RS41).

## GeoNav

Navigate from the APRS home position to a position handed over by a sonde decoder or APRS RX. See [GeoNav documentation](./App-GeoNav).

## APRS TX

Send an APRS position packet from the selected transmit VFO. See [APRS TX documentation](./App-APRS-TX).

## APRS Edit

Edit the callsign, position, path, symbol, and comment used by APRS TX. See [APRS Edit documentation](./App-APRS-Edit).

## APRS RX

Receive, decode, and browse APRS packets on the selected receive VFO, and open valid positions in GeoNav. See [APRS RX documentation](./App-APRS-RX).

## APRS DIGI

Repeat eligible `WIDE1-1` or `WIDE2-1` APRS packets as a fill-in digipeater. See [APRS DIGI documentation](./App-APRS-DIGI).

## KISS TNC

Connect APRSdroid or another KISS client through USB-C. See [KISS TNC documentation](./App-KISS-TNC).

## ToneCall

Send editable ZVEI or CCIR sequential selective calls. See [ToneCall documentation](./App-ToneCall).

## CW Decode

Decode keyed-carrier Morse (A1A) with crystal correction and audible USB reception. See [CW Decode documentation](./App-CW-Decode).

## CW Keyer

Send manually keyed carrier Morse with PTT or the radio's side keys. See [CW Keyer documentation](./App-CW-Keyer).

## CW USB

Send manually keyed carrier Morse with a passive USB-C straight key or paddle. See [CW USB documentation](./App-CW-USB).

## CW Trainer

Practise Morse locally with free keying, receive exercises, and listen-then-repeat scoring. See [CW Trainer documentation](./App-CW-Trainer).

## CW Mem

Send nine stored Morse messages from CW Keyer or CW USB. See [CW Mem documentation](./App-CW-Mem).

## CW Mem Edit

Edit the callsign and custom messages used by CW Mem. See [CW Mem Edit documentation](./App-CW-Mem-Edit).

## CW QSO Auto

Send and repeat up to 16 personalized Morse messages. See [CW QSO Auto documentation](./App-CW-QSO-Auto).

## SSTV

Send the boot logo and receive monochrome SSTV pictures in 14 modes. See [SSTV documentation](./App-SSTV).

## SystemInfo

Inspect firmware, hardware, battery, memory, and channel statistics. See [SystemInfo documentation](./App-SystemInfo).

## ChannelBook

Browse the active Multiconfig bank by scan list, name, or memory-number range. See [ChannelBook documentation](./App-ChannelBook).

## Flash Map

Inspect the external-Flash layout and the names stored in firmware and app slots. See [Flash Map documentation](./App-Flash-Map).

## Resistor

Calculate resistance, tolerance, and temperature coefficient from 3–6 colour bands. See [Resistor documentation](./App-Resistor).

## AF Scope

Inspect demodulated receive audio in the time domain or tune a steady tone. See [AF Scope documentation](./App-AF-Scope).

## AF Spectro

Inspect demodulated receive audio as a spectrum or sonogram. See [AF Spectro documentation](./App-AF-Spectro).

## QR Map

Show a position handed over by another application as a phone-scannable map QR code. See [QR Map documentation](./App-QR-Map).

## Breakout

Brick-breaking game. See [Breakout documentation](./App-Breakout).

## Tetris

Falling-block game with scoring, levels, and a saved best score. See [Tetris documentation](./App-Tetris).

## Cube3D

Animated 3D shape viewer with solid/wire rendering and adjustable zoom. See [Cube3D documentation](./App-Cube3D).

## Plasma

Nine animated demoscene-style scenes with three rendering modes. See [Plasma documentation](./App-Plasma).

## Spectrum3D

Live radio spectrum displayed as a scrolling 3D ridge-line landscape. See [Spectrum3D documentation](./App-Spectrum3D).

## Minesweeper

Minesweeper game with a first move that is always safe. See [Minesweeper documentation](./App-Minesweeper).

## Sokoban

Push-box puzzle game with 24 levels and undo. See [Sokoban documentation](./App-Sokoban).

## Snake

Classic grid-based snake game with a saved best score. See [Snake documentation](./App-Snake).

## Rapid Roll

Platform game where a rolling ball must keep descending past hazards. See [Rapid Roll documentation](./App-Rapid-Roll).

## Space Impact

Side-scrolling space shooter with automatic fire, missiles, and bosses. See [Space Impact documentation](./App-Space-Impact).

## Hell Maze

First-person raycasting maze shooter with textured walls and enemies. See [Hell Maze documentation](./App-Hell-Maze).

## Related pages

* [Overlay apps](./Overlay-apps)
* [UV Studio](./UV-Studio#apps)
* [Button functions](./Button-functions)
* [Recent changes](./Recent-changes)
