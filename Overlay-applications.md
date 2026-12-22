> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/Overlay-applications/).

# Overlay applications

This page lists the applications available for firmware `v8.0.0`. Each one has its own page. To install, update, and manage them, see [Overlay apps](./Overlay-apps).

## Starting an application

1. Install a compatible `.app` file with [UV Studio](./UV-Studio#apps).
1. From the normal radio screen, press `F`, then `7`.
1. Select an installed application with the navigation keys.
1. Press `M` to launch it.

![App launcher](images/launcher-size.png)

In most applications, `EXIT` closes the application and returns to the launcher or normal radio screen. Some radio applications can also be assigned directly to a programmable key through the normal action picker.

## Find an application

Applications are grouped by their primary purpose below. Availability depends on the catalog published for the firmware version installed on the radio.

### Radio and RF

| Application | Purpose |
| --- | --- |
| [`Broadcast FM`](./FM-broadcast-radio-receiver) | Full-featured broadcast FM receiver with VFO, memories, and station scanning |
| [`PMR446`](./App-PMR446) | Scan, listen, and talk on the 16 analogue PMR446 channels, with CTCSS/DCS codes and an emergency channel |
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
| [`Spectrum`](./Spectrum-analyzer) | Spectrum analyzer with adjustable step, bandwidth, trigger, and blacklist |
| [`Spectrum3D`](./App-Spectrum3D) | Live radio spectrum displayed as a scrolling 3D ridge-line landscape |

### Data, signaling, and decoders

| Application | Purpose |
| --- | --- |
| [`Beam`](./App-Beam) | Transfer one channel configuration between compatible radios over the air |
| [`APRS`](./App-APRS) | Receive frames, send beacons and messages, edit your station, and run a fill-in digipeater |
| [`EPIRB 406`](./App-EPIRB-406) | Receive and decode first-generation Cospas-Sarsat 406 MHz beacon messages |
| [`Scan 406`](./App-Scan-406) | Scan all assigned 406 MHz distress-beacon channels and hand detected bursts to EPIRB 406 |
| [`ACARS RX`](./App-ACARS-RX) | Receive and browse VHF ACARS aircraft data-link messages |
| [`AIS RX`](./App-AIS-RX) | Receive AIS 1 or AIS 2 vessel reports and display identity, position, movement, and voyage data |
| [`DSC RX`](./App-ATIS-DSC-RX) | Receive marine VHF DSC calls on channel 70, including distress, urgency, safety, routine, and test calls |
| [`ATIS RX`](./App-ATIS-RX) | Decode inland-waterway ATIS station identities at the end of transmissions |
| [`POCSAG RX`](./App-POCSAG-RX) | Receive 512- and 1200-baud POCSAG pages, with optional tone-only-page retention |
| [`Sonde`](./App-Sonde) | Decode M10, M20, MRZ, and RS41 radiosondes in one app, with automatic detection |
| [`Sonde M10`](./App-Sonde-M10) | Decode Meteomodem M10 position, motion, temperature, and humidity telemetry |
| [`Sonde M20`](./App-Sonde-M20) | Decode Meteomodem M20 position, motion, temperature, and humidity telemetry |
| [`Sonde MRZ`](./App-Sonde-MRZ) | Decode MRZ-N1 and MP3-H1 position, motion, temperature, and humidity telemetry |
| [`Sonde RS41`](./App-Sonde-RS41) | Decode classic and newer multi-GNSS Vaisala RS41 position, motion, and battery data |
| [`GeoNav`](./App-GeoNav) | Navigate from your position to one decoded by a sonde app or APRS |
| [`KISS TNC`](./App-KISS-TNC) | Connect APRSdroid or another KISS client to a Bell 202 AX.25 radio TNC over USB-C |
| [`ToneCall`](./App-ToneCall) | Send editable ZVEI or CCIR sequential selective calls |

### Position and maps

| Application | Purpose |
| --- | --- |
| [`QR Map`](./App-QR-Map) | Show a handed-off position as a phone-scannable map QR code |

### System and diagnostics

| Application | Purpose |
| --- | --- |
| [`AirCopy`](./AirCopy) | Copy channels, settings, or the whole external Flash to another radio |
| [`RF Log`](./App-RF-Log) | Browse the log of receptions and transmissions |
| [`SystemInfo`](./App-SystemInfo) | Inspect firmware, hardware, battery, memory, and channel statistics |
| [`ChannelBook`](./App-ChannelBook) | Browse the active Multiconfig bank by scan list, name, or memory-number range |
| [`Flash Map`](./App-Flash-Map) | Inspect the external-Flash layout and the names of the stored firmware and apps |
| [`Resistor`](./App-Resistor) | Calculate resistance, tolerance, and temperature coefficient from 3–6 colour bands |
| [`AF Scope`](./App-AF-Scope) | View demodulated receive audio as an oscilloscope or steady-tone tuner |
| [`AF Spectro`](./App-AF-Spectro) | Analyse demodulated receive audio with a spectrum, sonogram, peak hold, and twist measurement |

### Games and visual demos

| Application | Purpose |
| --- | --- |
| [`Breakout`](./App-Breakout) | Brick-breaking game |
| [`Tetris`](./App-Tetris) | Falling-block game with scoring, levels, and a saved best score |
| [`Bad Apple`](./App-Bad-Apple) | The Bad Apple!! film on the radio screen |
| [`Cube3D`](./App-Cube3D) | Animated 3D shape viewer with solid/wire rendering and adjustable zoom |
| [`Plasma`](./App-Plasma) | Nine animated demoscene-style scenes with three rendering modes |
| [`Minesweeper`](./App-Minesweeper) | Minesweeper game with a first move that is always safe |
| [`Sokoban`](./App-Sokoban) | Push-box puzzle game with 24 levels and undo |
| [`Snake`](./App-Snake) | Classic grid-based snake game with a saved best score |
| [`Rapid Roll`](./App-Rapid-Roll) | Platform game where a rolling ball must keep descending past hazards |
| [`Space Impact`](./App-Space-Impact) | Side-scrolling space shooter with automatic fire, missiles, and bosses |
| [`Hell Maze`](./App-Hell-Maze) | First-person raycasting maze shooter with textured walls, enemies, and sound effects |

## Related pages

* [Overlay apps](./Overlay-apps)
* [UV Studio](./UV-Studio#apps)
* [Button functions](./Button-functions)
* [Recent changes](./Recent-changes)
