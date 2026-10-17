> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/Overlay-applications/).

# Overlay applications

This page is the catalog for applications available in the `Labs` edition. Each application now has a focused documentation page. For installation, compatibility, updates, and app management, see [Overlay apps](./Overlay-apps).

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 or `LEFT` / `RIGHT` on UV-K1.

## Starting an application

1. Install a compatible `.app` file with [UV Studio](./UV-Studio#apps-labs).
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
| [`CW Decode`](./App-CW-Decode) | Decode keyed-carrier Morse (A1A) from the selected receive VFO |
| [`CW Keyer`](./App-CW-Keyer) | Send manually keyed carrier Morse from the selected transmit VFO |
| [`SSTV`](./App-SSTV) | Send the boot logo and receive monochrome SSTV pictures in 14 modes |
| [`Spectrum3D`](./App-Spectrum3D) | Live radio spectrum displayed as a scrolling 3D ridge-line landscape |

### Data, signaling, and decoders

| Application | Purpose |
| --- | --- |
| [`Beam`](./App-Beam) | Transfer one channel configuration between compatible radios over the air |
| [`EPIRB 406`](./App-EPIRB-406) | Receive and decode first-generation Cospas-Sarsat 406 MHz beacon messages |
| [`ACARS RX`](./App-ACARS-RX) | Receive and browse VHF ACARS aircraft data-link messages |
| [`ATIS RX`](./App-ATIS-RX) | Decode inland-waterway ATIS station identities at the end of transmissions |
| [`POCSAG RX`](./App-POCSAG-RX) | Receive and browse 1200-baud POCSAG pager messages |
| [`Sonde M10`](./App-Sonde-M10) | Decode standard Meteomodem M10 identity, position, altitude, and temperature |
| [`Sonde M20`](./App-Sonde-M20) | Decode Meteomodem M20 radiosonde telemetry and position |
| [`Sonde RS41`](./App-Sonde-RS41) | Decode Vaisala RS41 identity, position, altitude, vertical speed, and GPS satellite count |
| [`APRS TX`](./App-APRS-TX) | Send an APRS position packet from the selected transmit VFO |
| [`APRS Edit`](./App-APRS-Edit) | Edit the callsign, position, path, symbol, and comment used by APRS TX |
| [`APRS RX`](./App-APRS-RX) | Receive, decode, and browse APRS packets on the selected receive VFO |
| [`APRS DIGI`](./App-APRS-DIGI) | Repeat eligible `WIDE1-1` or `WIDE2-1` APRS packets as a fill-in digipeater |
| [`ToneCall`](./App-ToneCall) | Send editable ZVEI or CCIR sequential selective calls |

### System and diagnostics

| Application | Purpose |
| --- | --- |
| [`SystemInfo`](./App-SystemInfo) | Inspect firmware, hardware, battery, memory, and channel statistics |
| [`Flash Map`](./App-Flash-Map) | Inspect the external-Flash layout and the names stored in firmware and app slots |
| [`Resistor`](./App-Resistor) | Calculate resistance, tolerance, and temperature coefficient from 3–6 colour bands |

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

## ACARS RX

Receive and browse VHF ACARS aircraft data-link messages. See [ACARS RX documentation](./App-ACARS-RX).

## ATIS RX

Decode inland-waterway ATIS station identities at the end of transmissions. See [ATIS RX documentation](./App-ATIS-RX).

## POCSAG RX

Receive and browse 1200-baud POCSAG pager messages. See [POCSAG RX documentation](./App-POCSAG-RX).

## Sonde M10

Decode standard Meteomodem M10 identity, position, altitude, and temperature. See [Sonde M10 documentation](./App-Sonde-M10).

## Sonde M20

Decode Meteomodem M20 radiosonde telemetry and position. See [Sonde M20 documentation](./App-Sonde-M20).

## Sonde RS41

Decode Vaisala RS41 identity, position, altitude, vertical speed, and GPS satellite count. See [Sonde RS41 documentation](./App-Sonde-RS41).

## APRS TX

Send an APRS position packet from the selected transmit VFO. See [APRS TX documentation](./App-APRS-TX).

## APRS Edit

Edit the callsign, position, path, symbol, and comment used by APRS TX. See [APRS Edit documentation](./App-APRS-Edit).

## APRS RX

Receive, decode, and browse APRS packets on the selected receive VFO. See [APRS RX documentation](./App-APRS-RX).

## APRS DIGI

Repeat eligible `WIDE1-1` or `WIDE2-1` APRS packets as a fill-in digipeater. See [APRS DIGI documentation](./App-APRS-DIGI).

## ToneCall

Send editable ZVEI or CCIR sequential selective calls. See [ToneCall documentation](./App-ToneCall).

## CW Decode

Decode keyed-carrier Morse (A1A) from the selected receive VFO. See [CW Decode documentation](./App-CW-Decode).

## CW Keyer

Send manually keyed carrier Morse from the selected transmit VFO. See [CW Keyer documentation](./App-CW-Keyer).

## SSTV

Send the boot logo and receive monochrome SSTV pictures in 14 modes. See [SSTV documentation](./App-SSTV).

## SystemInfo

Inspect firmware, hardware, battery, memory, and channel statistics. See [SystemInfo documentation](./App-SystemInfo).

## Flash Map

Inspect the external-Flash layout and the names stored in firmware and app slots. See [Flash Map documentation](./App-Flash-Map).

## Resistor

Calculate resistance, tolerance, and temperature coefficient from 3–6 colour bands. See [Resistor documentation](./App-Resistor).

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

## Related pages

* [Overlay apps](./Overlay-apps)
* [UV Studio](./UV-Studio#apps-labs)
* [Button functions](./Button-functions)
* [Recent changes](./Recent-changes)
