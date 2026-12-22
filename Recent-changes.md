> 🌐 **Translate**
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/Recent-changes/).

# Recent changes

This page summarizes the changes of `v8.0.0` and the main changes of earlier versions.

For the official release archive, see the [GitHub releases page](https://github.com/armel/uv-k1-k5v3-firmware-custom/releases).

## v8.0.0 highlights

`v8.0.0` changes how apps are stored, turns several built-in functions into apps, and adds APRS in the background. It comes in a single edition.

### One edition

`Fusion` is now the only edition. `Service` is gone, and its functions moved:

| Former Service function | In v8 |
| --- | --- |
| AirCopy and cable copy | the [AirCopy](./AirCopy) app |
| External-Flash backup and restore, factory reset | [UV Studio](./UV-Studio), with the normal firmware |
| Resident BEAM | the [Beam](./App-Beam) app |

### A new store for apps

Apps no longer use 64 fixed slots of `8 KiB`. They share a pool of `768 KiB`, and each app takes the pages it needs. You can install up to 96 apps, and an app can now be much larger than `4 KiB`. See [Overlay apps](./Overlay-apps#room-for-apps).

> [!IMPORTANT]
> Apps built for v7 do not run on v8. Install the v8 versions with UV Studio after the update.

### Functions that became apps

Install these apps to get the functions back:

* the [spectrum analyzer](./Spectrum-analyzer) is now the `Spectrum` app
* the RF log screen is now the [RF Log](./App-RF-Log) app; logging itself is controlled by the new `RfLog` menu, `OFF` by default
* AirCopy is now an app

### APRS in one app, and in the background

The [APRS](./App-APRS) app replaces APRS RX, APRS TX, APRS Edit, and APRS DIGI. It adds messages with acknowledgement. With `AprsRx`, `AprsAk`, and `AprsBn`, the radio can receive frames, answer messages, and send your beacon while the app is closed. The app also acknowledges messages by itself while its RX or MSG screen is open.

The new `MyCall` menu holds your callsign, shared by APRS, Beacon, CW Mem, and KISS TNC. It replaces the first welcome message line, which these apps used before.

### New and improved apps

* [Sonde](./App-Sonde) decodes four radiosonde families and finds the type by itself
* [PMR446](./App-PMR446) scans and uses the 16 analogue PMR446 channels
* [Bad Apple](./App-Bad-Apple) plays a whole film
* [ACARS RX](./App-ACARS-RX) and [POCSAG RX](./App-POCSAG-RX) keep their messages after you switch the radio off

### For app developers

API level 5 adds paged apps, record logs, the shared callsign, and more. See [Writing an overlay app](./Writing-an-overlay-app#what-changed-since-v7).

### Upgrade checklist

1. Back up the calibration with [UV Studio](./UV-Studio#calibration).
1. Save your channels with the CHIRP driver of the firmware currently installed.
1. Flash `v8.0.0`, and keep the cable connected until UV Studio has installed the assets.
1. Install the v8 apps you need.
1. Set `MyCall` and `RfLog` to your taste.
1. Load `f4hwn.chirp.k1-k5v3.v8.0.0.py` in CHIRP and download a fresh image before you edit your channels.

## v7.0.0 highlights

`v7.0.0` consolidates the firmware around two editions, moves large read-only firmware data into per-slot assets, brings overlay apps into Fusion, expands the app platform to 64 slots, and adds selectable font families. It also updates the application API, catalog, launcher, radio tools, and UV Studio installation workflow.

### Two editions: Fusion and Service

The four-edition v6.x family is replaced by two builds:

| Edition | Intended use | Distinguishing capabilities |
| --- | --- | --- |
| `Fusion` | normal operation | full everyday feature set, RescueOps, and the overlay-app platform |
| `Service` | maintenance and transfer | AirCopy, cable copy, resident BEAM, and external-Flash service access; no overlay apps or RescueOps |

`FieldOps`, `Transfer`, and `Labs` are no longer v7 editions. Their principal functions have either moved into Fusion as apps/features or into Service as maintenance operations.

### Firmware assets and the new installation flow

Fonts, menu strings, icons, QR data, and other large read-only tables are now stored in external Flash rather than consuming the internal firmware image. Every Multiboot firmware slot has its own `16 KiB` asset zone, and the asset pack is matched to the exact firmware build by build ID, size, and CRC.

The official v7 `.bin` is therefore a package containing both the internal-Flash image and its asset pack. Use UV Studio `v2.6.0` or newer:

1. Flash the firmware package in DFU mode.
1. Keep the cable connected while the radio restarts normally.
1. Let UV Studio write and verify the asset pack automatically.
1. If automatic reconnection is not possible, start the radio normally and use `Install firmware assets`.

> [!IMPORTANT]
> A v7 firmware without its matching assets can start with blank fonts or screens. Do not treat the asset step as optional, and do not use the intermediate `.image.bin` build artifact as a release file.

Installing a v7 package into a Multiboot slot also writes that slot's assets. The radio performing that operation must already run v7 or newer because v6 firmware does not provide the asset-zone commands.

### New fonts and `SetFnt`

The new `SetFnt` menu shows a live preview and offers `12` combinations:

* text family: `NORMAL`, `CAPS`, or `BLOCK`
* large digits: `TERMINUS`, `ALT`, `7 SEGMENT`, or `ORIGINAL`

The selection is stored in the active Multiconfig bank. Because the font data is part of the firmware asset pack, a missing or mismatched pack also affects the menu and main-screen typography.

### Fusion apps: 64 slots, keypad selection, and resume

The overlay loader formerly specific to Labs is now part of Fusion. Its capacity grows from 48 to `64` installed app slots. The launcher still opens with `F + 7`, hides empty slots, and toggles version/size with `*`; it now also accepts one- or two-digit slot numbers from the keypad.

`Broadcast FM` is an installable Fusion app rather than a resident Fusion feature. Install the compatible app with UV Studio before using `F + 0 FM`, long-press `0 FM`, or the `FM RADIO` programmable action; those controls are direct app shortcuts and give a double error beep when no compatible app is installed.

If the radio is switched off while an app is running, v7 can resume that app at the next normal power-on, including its last safely saved settings. Hold `EXIT` while switching on to bypass app resume and start on the main radio screen. Flashing a new firmware also starts on the main screen so UV Studio can install its assets.

Overlay API level 4 keeps ABI major 1 and appends services for memory channels/scan lists and for an app to select its own TX power without changing the VFO's saved power. Apps still use a `4 KiB` executable/RAM overlay and up to `3840` bytes of external-Flash assets per slot.

### Application catalog additions

The v7 collection adds or promotes several applications that were not covered by the original v6.3.0 Wiki update:

* [`ChannelBook`](./App-ChannelBook) browses the active memory bank by scan list, alphabetical group, or memory-number range, then loads the selected channel into the current VFO.
* [`CW Mem`](./App-CW-Mem) sends reusable contest/contact messages from CW Keyer or CW USB; [`CW Mem Edit`](./App-CW-Mem-Edit) edits its callsign and custom messages.
* [`CW QSO Auto`](./App-CW-QSO-Auto) provides 16 offline-customizable Morse messages with one-shot or repeating transmission.
* [`Scan 406`](./App-Scan-406) scans the Cospas-Sarsat 406 MHz channels, can watch 121.500/121.375 MHz homing sirens, and hands a detected first-generation burst to EPIRB 406.

See the [application catalog](./Overlay-applications) for the full set. The 64-slot figure is the installed capacity, not a promise that every slot is occupied by the official catalog.

### Radio, UI, and application changes

* `SetRxG` controls the RX audio noise gate. `ON` suppresses hiss between words; `OFF` preserves the weakest modulation. The gate is forced on while the RX compander is active.
* Beacon starts on a safe `READY` screen where only `M` begins the cycle; `PTT` is ignored to reject spurious dual-jack/UART events. It supports `F2A` modulated-CW and `A1A` carrier-CW modes, independent TX power, and A1A crystal correction.
* FoxHunt can monitor either `F2A` or `A1A`; its A1A station-audio mode uses a USB product detector and offers the same crystal-correction adjustment.
* EPIRB 406 can keep the flashlight blinking after a valid decode until a key is pressed. Scan 406 and Sig Finder provide complementary wide-area search and homing workflows.
* Sig Finder can optionally stream signal readings over USB-C for external logging or visualization.
* Sonde RS41 adds RSM415 frame support and can hand a decoded position to QR Map.
* APRS RX can hand the exact Mic-E or standard uncompressed position currently displayed to GeoNav. Ambiguous, compressed, and `0/0` no-fix positions are ignored; Mic-E altitude is included when available.
* AIS RX now keeps the eight most recent vessels and can hold the list while reception continues. POCSAG RX can recognize clear non-standard function-0 text while conservatively retaining ambiguous pages as numeric.
* CW Trainer adds the full punctuation and prosign set to free keying and both training modes.
* The firmware and time-sensitive apps receive LTO, display/viewer, serial, USB re-enumeration, and state-restoration fixes.

### Upgrade checklist from v6.x

1. Save a CHIRP image with the driver matching the currently installed firmware, and back up calibration in UV Studio.
1. Install Fusion or Service `v7.0.0` with UV Studio `v2.6.0` or newer; complete the asset-installation step.
1. Load `f4hwn.chirp.v7.0.0.py`, download a fresh image, and copy old channel rows into that new image rather than uploading the complete old settings image.
1. Fusion users should refresh the v7 app catalog and update/reinstall apps when UV Studio reports an ABI, API, address, or capability mismatch.
1. If Multiboot contains v7 slots, verify that each slot has its matching assets before relying on it away from the computer.

## v6.3.0 highlights

`v6.3.0` was released on 22 October 2026. It turns the Labs overlay platform into a broader radio-application environment with overlay API level 3, a 40-application release catalog, USB serial services, direct receive-audio capture, app-to-app hand-off, safer application-controlled transmission setup, and LCD services designed not to interrupt time-sensitive receivers.

### Release package and upgrade notes

Download the four editions, shared CHIRP driver, and compatible overlay apps from the [v6.3.0 release page](https://github.com/armel/uv-k1-k5v3-firmware-custom/releases/tag/v6.3.0). For most users, `Fusion` remains the recommended edition; use `Labs` when you specifically want the experimental overlay-app platform.

Users already running Fusion `v5.x` or an official `v6.x` edition can flash the chosen `v6.3.0` edition normally. Back up the radio's calibration and save a CHIRP image with the old matching driver first. After the update, load `f4hwn.chirp.v6.3.0.py` and download a fresh image before moving old channel rows into it. A migration from factory firmware or a version earlier than Fusion `v5.x` requires the `RESET ALL` procedure described in the release notes.

Labs users should install applications from the catalog matching `v6.3.0`. Earlier apps remain compatible only when their declared ABI, minimum API level, link address, and capability requirements match; an app requiring API level 3 cannot run on `v6.2.0` or earlier.

### Overlay API v3

API level 3 retains ABI major 1 and its append-only compatibility model, then adds:

* direct RX-audio capture from PA4 and a precise `48 MHz` cycle clock for decoders
* resident integer/frequency formatting and page-level or byte-paced LCD output
* K5Viewer updates separated from LCD writes so screen mirroring does not block audio sampling
* app-to-app hand-off with a bounded payload and protection against hand-off loops
* a quiet transmitter-preparation path for apps that control RF keying themselves
* USB-C serial-port services, initially used by KISS TNC
* deferred VFO changes applied safely when an app exits
* more consistent cleanup of audio capture, serial ownership, hand-off, VFO, and display state

### Ten applications added to the v6.3.0 release catalog

The release package contains `40` apps, compared with `30` in the original `v6.2.0` package. Sonde M10, Sonde RS41, and Resistor had already appeared as compatible catalog updates between the two firmware releases; seven applications are completely new to this wiki:

* [`AIS RX`](./App-AIS-RX) receives `9600 bit/s` AIS on AIS 1 or AIS 2 and combines dynamic and static reports for the four most recent vessels.
* [`ATIS DSC RX`](./App-ATIS-DSC-RX) receives marine VHF Digital Selective Calling on channel 70 and displays distress, urgency, safety, routine, and test calls.
* [`KISS TNC`](./App-KISS-TNC) turns the radio into a Bell 202 AX.25 TNC for APRSdroid or another KISS client over USB-C.
* [`CW USB`](./App-CW-USB) moves passive USB-C straight-key and paddle input out of CW Keyer and adds deliberate arming plus `AUTO`, iambic A, and iambic B keyer modes.
* [`AF Scope`](./App-AF-Scope) is an oscilloscope and steady-tone tuner for demodulated receive audio.
* [`AF Spectro`](./App-AF-Spectro) provides an audio spectrum, sonogram, peak hold, two-tone measurements, and Bell 202 twist.
* [`Hell Maze`](./App-Hell-Maze) is a first-person fixed-point raycasting game with textured walls, enemies, and sound effects.

The three applications first published between releases are now expanded: Sonde M10 adds humidity and GPS-derived motion, Sonde RS41 adds horizontal motion, heading, battery voltage, real classic-RS41 field validation, and newer multi-GNSS position frames, while Resistor remains the 3- to 6-band component-reference tool.

### Existing application improvements

* APRS TX can open APRS Edit with key `0`; saving the profile returns directly to TX, which rebuilds the frame. The `ARISS` path preset remains available for the ISS digipeater.
* POCSAG RX now decodes `512` and `1200 baud` simultaneously, identifies `2400-baud` preambles, keeps ten pages, and can retain tone-only pages. It distinguishes `Tone Only` from `Text Lost`.
* Sonde M10, M20, and RS41 now share a consistent four-row telemetry layout, tuning/attenuation controls, and an optional decode beep. M10 and M20 show GPS-derived vertical/horizontal speed and heading; M10 and M20 also show relative humidity when available.
* CW Decode reaches `v1.0` with a reorganized display, more text space, and the same step-based crystal correction used by CW Keyer.
* CW Keyer now uses only PTT and the radio side keys. Passive USB-C input belongs to the separate CW USB app. RF preparation, sidetone, timing, protection, receive display, and the first keyed mark were refined.
* SSTV uses page-level LCD updates during progressive reception so K5Viewer cannot block audio sampling. `PTT` remains ignored; only `M` starts transmission.
* EPIRB 406 adds a three-beep valid-decode notification and returns to reception without the former amplifier click.
* ATIS RX uses slicer weights measured against the UV-K1 audio path for much better decoding of realistic sine-FSK signals.
* Beacon adds a `600 ms` silent-carrier lead-in, `CALL` and `CALL MOE` identification, and idle intervals up to ten minutes.
* Broadcast FM fixes long-key handling.

### KISS TNC and USB caution

KISS TNC forwards valid AX.25 frames to the USB host and transmits host KISS frames using Bell 202 AFSK 1200. It supports KISS data, `TXDELAY`, and persistence commands, waits for a clear channel, and offers a temporary RX-only mode.

> [!IMPORTANT]
> RF coupled into the USB cable can reset the link during transmission. Use a short cable, keep the antenna away from the cable and phone, and fit a VHF-suitable clip-on ferrite at the radio end when necessary. If APRSdroid loses the device, replug the cable and restart its connection service.

### Reliability fixes

The release hardens overlay serial reads, writes, timeouts, and link-state reporting; prevents stale deferred-VFO state from leaking into the next app; protects against endless hand-off chains; restores the first-mark sidetone in CW Keyer; removes the post-notification click in EPIRB 406; fixes Broadcast FM long presses; and keeps K5Viewer/LCD activity out of time-critical SSTV and audio-analysis sampling.

## v6.2.0 highlights

`v6.2.0` was released on 16 October 2026. It expands Labs into a `48`-slot platform, redesigns app management in UV Studio `v1.9.0`, and fixes keypad-lock timing, S-meter calibration persistence, overlay navigation, and several receive/application issues. The release launched with 30 apps; compatible catalog updates published on 17 October expanded it to 33.

### Release package and upgrade notes

Download the four editions and shared CHIRP driver from the [v6.2.0 release page](https://github.com/armel/uv-k1-k5v3-firmware-custom/releases/tag/v6.2.0). For most users, `Fusion` remains the recommended edition; choose `FieldOps`, `Transfer`, or `Labs` only for their specialized capabilities.

Before upgrading, save a CHIRP image with the driver matching the installed firmware and back up the radio's device-specific calibration in UV Studio. After flashing, load `f4hwn.chirp.v6.2.0.py` and download a fresh image before copying old channel rows into it. Perform `RESET ALL` only when required by the version from which you are migrating. In Labs, install apps from the catalog matching `v6.2.0`; apps are tied to the loader ABI, API, address, and resident capabilities.

The RX/TX log moves from `0x1E0000` to `0x018000`. Existing `v6.1.0` entries are not migrated, so the log starts fresh after the update.

### App catalog updates — 17 October 2026

The compatible `v6.2.0` app catalog now contains `33` applications. Two new receive-only radiosonde decoders and a component-reference tool were added:

* [`Sonde M10`](./App-Sonde-M10) decodes standard Meteomodem M10 identity, GPS position, altitude, and outside temperature. Live reception has been validated with an operational sonde.
* [`Sonde RS41`](./App-Sonde-RS41) decodes common Vaisala RS41 frames and shows identity, GPS position, altitude, vertical speed, and the number of GPS satellites used. Bench reception in both RF polarities is validated; real-sonde field validation remains pending. Reed–Solomon correction and PTU conversion are not yet included.
* [`Resistor`](./App-Resistor) calculates resistance, tolerance, and the optional temperature coefficient from IEC 60062 colour bands. It supports 3-, 4-, 5-, and 6-band resistors, direct numeric colour entry, and restores the last resistor on the next launch.

The same catalog update refreshes several existing apps:

* `Beacon` adds separate `CALL` and `CALL MOE` identifiers, extends `IDLE` to ten minutes, and keys a `600 ms` silent-carrier lead-in before every Morse window so receiving squelch has time to open.
* `CW Keyer v0.5` raises the range to `60 WPM`, adds a debounced passive USB-C paddle input and local sidetone, supports squeeze alternation on that port, and expresses crystal correction in BK4829 steps. Its automatic paddle keyer deliberately has no paddle memory or claimed iambic A/B mode.
* `APRS Edit v1.1` and `APRS TX v1.6` add the `ARISS` path for the ISS packet digipeater, with profile-version checks that prevent an incompatible editor/transmitter pairing.
* `EPIRB 406 v2.7` gives three audible alerts after a decoded burst and now disables the speaker amplifier before returning to RX, eliminating the previous post-beep click.
* `Sonde M20` and the two new sonde apps flash the green LED twice for every valid frame.

The prior SSTV update remains current: `PTT` is ignored, `M` alone starts transmission, the last picture is preserved, and progressive radio-screen reception continues without K5Viewer interrupting audio sampling.

### Larger Labs platform and launcher

Labs now provides `48` external-Flash app slots, up from `16` in `v6.1.0`. The launcher hides empty slots, repeats navigation while a direction key is held, uses `*` to switch the secondary column between app version and size, and refreshes after UV Studio installs or replaces an app. Incompatible apps remain visible and report a clear error.

The loader adds optional saved-screen persistence and a bounded configuration proxy. The proxy lets a companion app update a versioned settings block belonging to another installed app without putting app-specific editing logic into the resident firmware.

### Twelve new overlay applications

The stable catalog grows from `18` to `30` apps:

* `Signal Finder` provides relative direction-finding feedback, automatic attenuation, and detection of the downward swept tone used by `121.5 / 243 MHz` emergency homers.
* `CW Decode` receives A1A keyed carriers from the RSSI envelope with adaptive threshold and speed tracking; `CW Keyer` provides straight-key and paddle transmission with adjustable timing and crystal correction.
* `ACARS RX` receives the `2400 bit/s` VHF AM-MSK aircraft data link, validates parity and checksum, and keeps a three-message history.
* `APRS DIGI` is a limited `WIDE1-1` / `WIDE2-1` fill-in digipeater with duplicate suppression, loop prevention, and channel-busy protection.
* `APRS Edit` edits the callsign, SSID, position, path, symbol, and comment stored in a compatible APRS TX profile.
* `ATIS RX` decodes the identity burst sent by European inland-waterway VHF radios and keeps the eight most recently heard stations.
* `POCSAG RX` receives `1200 baud` pager traffic, corrects recoverable BCH errors, and keeps five numeric or text pages.
* `Sokoban` adds 24 push-box puzzles with undo and a saved current level.
* `Sonde M20` decodes Meteomodem M20 radiosonde identity, position, altitude, temperature, and pressure.
* `ToneCall` sends four editable ZVEI or CCIR sequential-call presets and advertises the new `TONE CALL` programmable action. Every edition preserves that saved action; without a compatible Labs app it is shown as `N/A` rather than replaced by `NONE`.
* `Flash Map` provides a read-only view of the external-Flash map, firmware and app slots, active Multiboot state, and raw data through a hexadecimal viewer.

Use the [application catalog](./Overlay-applications) to open each app's setup, controls, and transmission warnings, and see [Overlay apps](./Overlay-apps) for installation and compatibility.

### Existing app improvements

APRS TX moves its beacon content into a versioned profile editable by APRS Edit and adds automatic intervals of `1`, `5`, `15`, `30`, or `60` minutes. APRS RX follows the configured navigation direction and lets squelch gate optional speaker audio without gating the decoder.

SSTV preserves the last picture across launches, reacquires missed line synchronization, accepts the first line sync anywhere after VIS, and sends a one-second `1900 Hz` lead-in before VIS. EPIRB 406 now covers all supported first-generation Cospas-Sarsat T.001 location formats, with reorganized status pages and expanded validation. SystemInfo reports the UV-K1 battery as `1400 mAh`.

### UV Studio v1.9.0

UV Studio separates `Installed` and `Catalog` app views, detects the connected firmware and compatible catalog automatically, and adds an installed-app counter with a `48`-slot capacity gauge. Search, category filters, richer metadata, inline install/update progress, clearer compatibility reports, app reordering and slot renumbering, individual or bulk removal, and local `.app` installation are available from the redesigned manager.

One-click updates remain available for installed apps and Multiboot firmware slots. See [Apps (Labs)](./UV-Studio#apps) and [Firmware Slots](./UV-Studio#firmware-slots).

### Reliability fixes

The release fixes long auto-keypad-lock delays wrapping around and locking early, preserves S-meter corrections for bands 1 and 2, and repairs those values at startup when a previous build overwrote them. It also corrects overlay scrolling for both keypad layouts, APRS editor navigation, APRS RX speaker noise between frames, several SSTV synchronization edge cases, EPIRB 406 ELT(DT) interpretation, and the UV-K1 battery-capacity label.

## v6.1.0 highlights

`v6.1.0` focuses on faster and safer data transfer, the new `MIX` scan-list mode, expanded Labs maintenance through UV Studio, new receive modes, and a substantially larger overlay-app catalog.

### APRS, SSTV, EPIRB 406, and SystemInfo overlay apps

The `v6.1.0` Labs catalog adds these radio and diagnostic tools:

* `APRS TX` sends an editable APRS position frame using Bell 202 AFSK at `1200 baud`.
* `APRS RX` continuously decodes valid APRS frames, keeps the five most recent packets for browsing, and displays common position formats and Mic-E data.
* `SSTV` receives 14 common modes and transmits the custom boot logo in the selected mode.
* `EPIRB 406` receives and decodes first-generation Cospas-Sarsat distress-beacon messages without transmitting; `v6.2.0` later expands it to every supported T.001 location format.
* `SystemInfo` provides a scrolling, read-only report covering firmware, hardware, battery, memory, channel statistics, device identity, and project links.

Use the [application catalog](./Overlay-applications) to open each app's setup, controls, saved settings, and transmission warnings.

### Full Watch receive modes: FR and FW

`RxMode` adds `FULL RX RESPOND` (`FR`) and `MAIN TX FULL RX` (`FW`). Both modes watch the two displayed VFOs plus the valid memory channels configured in `PriCh1` and `PriCh2`. The main screen identifies one extra channel as `TRIPLE WATCH` and two as `QUAD WATCH`.

When a priority channel receives a signal, it is promoted to the display while the displaced VFO remains in the background. In `FR`, PTT can respond on the promoted channel; in `FW`, transmission stays fixed on the selected main VFO. See [Full Watch: FR and FW](./Radio-operation#full-watch-fr-and-fw) and [`RxMode`](./Menu#main-menu).

### Hot configuration-bank switching

`SetCfg` now changes configuration bank without rebooting. After confirmation, the firmware stops any active scan or broadcast-FM session, discards pending saves from the old bank, remaps external Flash, reloads the selected bank's settings, and reconfigures the display and VFOs before returning to the main screen.

The status bar normally shows the active bank as `CM` or `C1` to `C4`; scan, NOAA, RX/TX-timer, and RF Log information can temporarily reuse that area. `SysInf` continues to show the firmware slot and configuration bank separately. See [Using SetCfg](./Multiboot-and-Multiconfig#using-setcfg).

### Release package

Download firmware and accompanying files from the [v6.1.0 release page](https://github.com/armel/uv-k1-k5v3-firmware-custom/releases/tag/v6.1.0). The release provides the four official editions—`Fusion`, `FieldOps`, `Transfer`, and `Labs`—plus the matching shared CHIRP driver. Choose the edition by capability rather than treating Fusion as a package containing every specialized feature.

### Upgrading from v6.0.0

1. With the old firmware still installed, download the radio using its matching CHIRP driver and save that image. Optionally export the memory-channel rows to CSV.
1. Back up the radio's device-specific calibration with [UV Studio](./UV-Studio#calibration).
1. Flash the chosen `v6.1.0` edition. Perform a factory reset only if the release instructions or the migration path from your installed version explicitly requires it.
1. Load the dedicated `v6.1.0` CHIRP driver and download a fresh image from the updated radio.
1. Copy the old channel rows into that fresh image instead of uploading the complete old settings image.
1. In Labs, select `v6.1.0` in UV Studio's versioned app catalog. Replace any overlay app that the loader reports as incompatible.
1. Before using AirCopy, update both radios to compatible `v6.1.0` firmware; its optimized radio protocol is not wire-compatible with earlier versions.

For an additional safety copy after installing `v6.1.0` Labs, UV Studio can save the complete external Flash. See [Choosing the right backup or copy](./UV-Studio#choosing-the-right-backup-or-copy).

### AirCopy performance and cable cloning

The `v6.1.0` AirCopy protocol sends up to three `64-byte` blocks in one FSK frame, reducing turnaround overhead and making radio transfers approximately twice as fast. It compares CRC32 hashes in groups of up to `24` blocks and sends only blocks that differ on the target.

The `Transfer` edition also adds `CABLE COPY` over UART and a cable-only `Flash 2M` selection for cloning external Flash while excluding the device-specific calibration sector. Sender and receiver selections are validated before data is written.

This is a new protocol: both radios must run the same compatible firmware. See [AirCopy](./AirCopy#through-the-cable).

### MIX scan list

The new `MIX` mode scans a saved selection of lists `01` to `24` as one combined set. Select `MIX` in `ScList`, press `M` to open the editor, toggle lists with `M`, and save with `EXIT`. The editor displays the number of selected lists, and at least one list must remain enabled.

During an active memory scan, entering `25` selects `MIX`; `00` continues to select `ALL`. See [Scanning](./Scanning#mix-scan-list-v610).

### UV Studio v1.7.0

UV Studio `v1.7.0` checks the firmware and app versions already installed in the radio against the official catalogs. In the `Firmware Slots` and `Apps` tables, matching builds are marked `Up to date`; when a newer compatible catalog build exists, `Update to …` downloads it and runs the normal verified write flow in one operation.

For Labs apps, UV Studio selects compatibility information from the detected running firmware version and explicitly identifies an app built for another Labs version. App updates keep the existing tagged per-app settings, while firmware-slot updates leave the associated configuration bank unchanged. See [Firmware Slots](./UV-Studio#firmware-slots) and [Apps (Labs)](./UV-Studio#apps).

### UV Studio v1.6.0

UV Studio `v1.6.0` adds complete `2 MiB` external-Flash backup and restore for Labs. Restoration preserves the device-specific calibration sector, skips identical `4 KiB` sectors using CRC32 when supported, verifies every written sector, and reboots the radio when finished.

A new guided factory-software recovery verifies bundled images by size and SHA-256, restores a reconstructed external-Flash image while preserving calibration, then prompts for DFU mode and installs the matching UV-K1 or UV-K5 V3 stock firmware. The interface also groups calibration and boot-logo operations into clearer backup/restore or download/upload views.

These external-Flash tools require `v6.1.0` Labs. See [UV Studio](./UV-Studio#version-status), [external-Flash backup and restore](./UV-Studio#external-flash-backup-and-restore-v160), and [factory software restoration](./UV-Studio#factory-software-restoration-v160).

### Other v6.1.0 changes

The release also adds the [`Snake`](./App-Snake), [`Rapid Roll`](./App-Rapid-Roll), and [`Space Impact`](./App-Space-Impact) overlay games. Overlay apps now retain their tagged settings across updates, and radio apps start with RX and TX pinned to the user-selected VFO. Breakout pauses safely during the screen saver, while RescueOps gains a predictable direct-off flashlight action after a pause between presses.

Additional fixes cover RF Log across configuration banks, overlay-app storage, wiped calibration, and DCS squelch tail handling.

## v6.0.0 highlights

`v6.0.0` was released on 10 September 2026. It introduced four official editions, Multiboot and Multiconfig, the Labs overlay-app platform, reliable AirCopy, and independent FoxHunt and Beacon applications.

### Four official editions

| Edition | Intended use | Additional features |
| --- | --- | --- |
| `Fusion` | everyday use | balanced reference edition; recommended for most users |
| `FieldOps` | field and first-responder work | RescueOps, resident FoxHunt, and resident Beacon |
| `Transfer` | radio-to-radio data transfer | AirCopy and resident Beam |
| `Labs` | experimentation | RescueOps, AirCopy, and overlay apps including FoxHunt, Beacon, and Beam |

Fusion `v6.0.0` no longer includes the specialized v5.x AirCopy, Beam, RescueOps, Fox Hunt / Beacon, or Breakout features. Choose the appropriate specialized edition when one of those capabilities is required.

### Independent FoxHunt and Beacon applications

The former combined `FOX HUNT / BEACON` action was split before the `v6.0.0` release. `FOX HUNT` and `BEACON` are separate programmable actions, separate resident applications in FieldOps, and separate overlay apps in Labs.

See [FoxHunt](./Fox-Hunt) and [Beacon](./Beacon).

### Multiboot

Compatible editions can store four additional F4HWN firmware images in external Flash. Hold `M` (`MENU`) by itself while switching on the radio to open the startup selector, validate the stored images, and restore `Main` or slot `1` to `4`.

The firmware automatically protects the normally flashed image as `Main`, verifies the complete CRC of a slot before erasing internal Flash, and records its active state redundantly. UV Studio's `Firmware Slots` view installs, verifies, names, and erases the four user slots while the radio is in normal mode.

Only Multiboot-capable `v6.0.0` or newer F4HWN images should be installed in these slots. See [Multiboot and Multiconfig](./Multiboot-and-Multiconfig).

### Multiconfig and SetCfg

Each firmware slot selects a separate configuration bank by default. Memory channels, channel names, VFOs, scan lists, and radio settings therefore remain isolated when switching editions. Calibration, the boot logo, firmware/app slots, Multiboot state, and RF log remain shared.

The new `SetCfg` menu can deliberately pair the running firmware with another bank. `SysInf` shows independent `SLOT` and `CFG` badges, and UV Studio can reset a user slot's configuration without erasing its firmware.

See [Multiboot and Multiconfig](./Multiboot-and-Multiconfig#multiconfig-one-configuration-bank-per-slot) and [Menu](./Menu).

### Reliable AirCopy with acknowledgements

Air Copy now waits for an acknowledgement after every block. The receiver verifies the packet before writing it and can request a resend; the sender retries lost, damaged, or unacknowledged blocks up to three times. Duplicate blocks are acknowledged safely, so a lost ACK no longer desynchronizes the transfer.

A new `All (Mem+Set)` choice transfers all eight 128-channel banks and Settings in one continuous run. The screen reports `TX`/`RX` progress plus retry or error counts.

See [AirCopy](./AirCopy#reading-the-progress-screen).

### Overlay apps in Labs

The experimental `Labs` edition can install small `.app` programs in external Flash and execute them from a checked `4 KiB` RAM overlay. UV Studio's `Apps` view, marked `Labs only`, installs, verifies, lists, and removes apps; `F + 7` opens the on-radio launcher.

The loader validates the app format, ABI/API compatibility, required capabilities, RAM address, size, and code CRC before execution. Available apps include radio tools such as Broadcast FM, FoxHunt, Beacon, and Beam, plus Breakout, Tetris, Cube3D, and Plasma.

See [Overlay apps](./Overlay-apps) for installation and compatibility, and use the [application catalog](./Overlay-applications) to open the purpose and controls of each app.

### Beacon keying mode (TONE / CARR)

Beacon gains a keying-mode setting on key `4`. `TONE` (default) is the previous behaviour — a continuous FM carrier with the `1000 Hz` tone keyed for each Morse element (MCW / F2A). `CARR` interrupts the carrier itself for every element, reproducing the carrier-interrupted pattern many ARDF foxes use in the field: the signal disappears between elements, making direction finding harder and letting a plain AM receiver copy it. The setting is saved by both implementations; the resident FieldOps setting is included in AirCopy transfers, while the Labs overlay keeps it in tagged per-app configuration. See [Beacon](./Beacon#timing-and-keying).

## v5.9.0 highlights

These changes were developed after `v5.8.0` and released in `v5.9.0`.

### Categorized menu browser

Fusion development builds open the menu on a category screen instead of immediately showing the original flat list. The available categories are `Channels`, `Scan`, `Keys`, `Power`, `Display`, `Timers`, `Audio`, `Radio`, and `DTMF`. The hidden-menu startup also adds a `Service` category.

The `All` category keeps the original flat-menu order and global numbering. Entering a menu number directly from the category screen also switches to `All`, so existing numbered-menu shortcuts continue to work. The firmware remembers the last selected category and the last item used in each category for the current session.

See [Menu](./Menu#categorized-menu-browser).

### Side-key action picker

After pressing `F`, hold either side button to open a temporary action picker. Use `UP` / `DOWN` on UV-K5, or `LEFT` / `RIGHT` on UV-K1, to browse the available compiled shortcut actions and press `M` to run the highlighted action. `EXIT` or `F` cancels the picker; pressing `PTT` closes it and continues with normal transmit handling.

The picker closes automatically after approximately five seconds or when reception starts. Each side button remembers its last picker selection until the radio restarts. A normal short `F` + side-button press keeps its existing Step-up / Step-down behavior.

See [Button functions](./Button-functions#side-key-action-picker).

### Fox Hunt / Beacon improvements

Fox Hunt adds two deeper front-end-gain steps after the original `ATT 0`, `ATT 6`, `ATT 15`, and `ATT 27` settings. They are shown as `BYP` and `BYP+`; these names describe convenient close-range modes, not a literal hardware bypass. The navigation keys (`UP` / `DOWN` on UV-K5, or `LEFT` / `RIGHT` on UV-K1) now change attenuation directly.

After a gain change, the firmware briefly lets the RSSI detector settle and then resets the peak, minimum, trend, and signal-history references. This avoids stale peaks and artificial jumps when moving between gain ranges.

Holding `F` for approximately 0.5 seconds toggles a temporary keypad lock shared by Fox Hunt and Beacon. In Fox Hunt, the navigation keys remain available for attenuation while locked. In Beacon, all normal controls are blocked until the same long press unlocks the keypad, including during an active transmission.

Fox Hunt and Beacon now both ignore the normal `SetOff` inactivity timer and remain active until explicitly exited. Their ordinary backlight timeout and battery updates continue to operate.

See [Fox Hunt and Beacon](./Fox-Hunt-and-Beacon).

### Scan and FM broadcast fixes

During memory scan, changing the active scan list temporarily holds scan resumption while the scan-list name is actually displayed. This keeps the hidden progress gauge and the scan position synchronized. Frequency and range scans are not paused because they do not show the name overlay.

An active FM broadcast station scan now ignores an incoming signal detected on the main radio channel, so the FM scan is not interrupted. Normal FM listening still yields to main-channel reception as before.

See [Scanning](./Scanning#changing-the-scan-list-during-scan) and [FM broadcast receiver](./FM-broadcast-radio-receiver#scanning-for-stations-from-fm-vfo).

## v5.8.0 highlights

These changes are based on commits after the `v5.7.0` tag in `feature_update_v5`.

### Fox Hunt / Beacon

Fusion builds add a programmable `FOX HUNT / BEACON` action with two complementary modes:

* Fox Hunt provides a calibrated `dBm` display, S-meter and peak readings, a one-second signal trend, selectable attenuation, Geiger-style or received-station audio, and a choice between a staircase gauge and an approximately 18-second signal history.
* Beacon uses the active TX VFO to transmit an ARDF identifier or `<CALLSIGN> MOE` in Morse, with adjustable `5` to `60-second` TX windows and `5` to `240-second` silent intervals.

Beacon takes its callsign from CHIRP `Message Line 1` and begins its first transmission immediately when selected. Before every burst, the firmware checks the applicable TX frequency lock, per-VFO `TXLock`, battery state, and modulation restriction.

The attenuation, gauge, audio mode, and Beacon interval are saved in external flash and are included in Air Copy `Settings` transfers.

See the historical [Fox Hunt / Beacon compatibility page](./Fox-Hunt-and-Beacon). For current firmware, use the separate [FoxHunt](./Fox-Hunt) and [Beacon](./Beacon) pages.

## v5.7.0 highlights

These changes are based on commits after the `v5.6.1` tag in `feature_update_v5`.

### UV Studio

[UV Studio](./UV-Studio) provides a unified browser-based interface for radio viewing, control, maintenance, and recovery.

It provides live screen mirroring and non-TX keypad control, compatible RF-log viewing and analytics, RF-log CSV export, firmware flashing, calibration backup/restore, and custom boot-logo management. It runs locally through `Web Serial` without an installation, server, or account.

UV Studio is the browser-based companion for the Fusion firmware.

### RF log

Builds with RX/TX logging add a programmable `RF LOG` shortcut action.

The RF log records receive, monitor, and transmit sessions in external flash, then shows them in a newest-first history view. Each entry can show the channel name or frequency, RX/TX direction, duration, RX S-meter or TX power level, and lowest battery voltage seen during the session.

The log screen supports:

* `ALL`, `RX`, and `TX` filters
* up to 512 visible traffic entries
* jump-to-newest and jump-to-oldest shortcuts with `F` plus the navigation keys (`UP` / `DOWN` on UV-K5, or `LEFT` / `RIGHT` on UV-K1)
* a clear confirmation flow before erasing the log

See [Advanced features](./Advanced-features#rf-log) and [Button functions](./Button-functions#rf-log-action).

### ScanRange exclusions

`ScnRng` can now keep up to `64` temporary excluded frequencies, instead of `32`.

As before, the list is circular, is not written to memory, and is cleared when the radio restarts or when the range identity changes.

See [Scanning](./Scanning#excluding-frequencies-in-scnrng).

### SetLck lock scope

`SetLck` now has four choices instead of two:

* `KEYS`
* `KEYS + ACTIONS`
* `KEYS + PTT`
* `KEYS + ACTIONS + PTT`

`ACTIONS` covers the programmable shortcuts assigned to the two side buttons and `M Long`. This makes it possible to keep those shortcuts available while locking the front keypad, or to disable them as part of the lock. `PTT` can be locked independently to prevent accidental transmission.

See [Menu](./Menu#main-menu) and [Button functions](./Button-functions#keypad-lock-and-setlck).

### UV Studio maintenance

The firmware-side screen streaming code has been renamed internally from screenshot handling to UV Studio handling. Builds that enable the optional RX/TX-log UV Studio bridge can also stream recent RF-log rows to compatible viewer tooling.

See [Advanced features](./Advanced-features#uv-studio).

## v5.6.0 highlights

These changes are based on the post-`v5.5.0` commits in `feature_update_v5`.

### SetSav screen saver

Builds with screen-saver support add the `SetSav` menu.

Available modes:

* `OFF`: no screen saver
* `LOGO`: show the stored boot logo as an idle screen
* `LOGO+`: show the stored boot logo with a scrolling effect
* `MATRIX`: show a matrix-style animated idle screen

`SetSav` is tied to the backlight timeout. It can display on the main screen and FM broadcast screen when the radio is idle, and it is suspended during RX, TX, PTT, BEAM, and active FM scanning.

See [Radio operation](./Radio-operation#screen-saver-and-backlight-timeout) and [Menu](./Menu#main-menu).

Because `SetSav` is inserted before the hidden menu, hidden-menu indices move by one in `v5.6.0`: `F Lock` starts at `72` instead of `71`.

### Boot logo startup sound

When `POnMsg = LOGO`, the startup logo mode can still keep the normal boot beep behavior.

See [Menu](./Menu#main-menu) and [UV Studio](./UV-Studio#boot-logo).

### Scan RSSI indicator

Fast scan builds can display a small RSSI sparkline while scanning. It gives a compact view of recent RSSI samples so strong candidates stand out visually while the scan is running.

See [Scanning](./Scanning#scan-indicators-and-detection).

### Scan-range subaudible detection

`ScnRng` can detect CTCSS / DCS while stopped on a received signal. The detected subaudible code is shown in the scan UI when available.

See [Scanning](./Scanning#scan-indicators-and-detection).

### Frequency copy UI

The `F+4` frequency-copy scanner screen now separates the search state and the result more clearly:

* `Search Freq`
* `Search Tone`
* `Scan Complete`
* `Scan Failed`
* detected `Freq:` and `Tone:` details

See [Scanning](./Scanning#frequency-copy-and-dcs--ctcss-scanning).

### UV Studio and screenshot updates

Screen-saver frames are synchronized to UV Studio, and screenshot handling has been optimized to reduce RAM usage and avoid stale chunks.

See [Advanced features](./Advanced-features#uv-studio).

### Fixes and refinements

That release also included several behavior fixes and UI refinements:

* bandscope / spectrum frequency rounding for `8.33 kHz` steps
* AM-to-FM dual-watch RX reconfiguration
* VFO lock icon placement while scanning
* screen-saver wake/sleep edge cases
* hollow manual-backlight icon when manual light is off

## v5.5.0 highlights

### Faster scan engine

Current builds can use the newer `FAST` scan engine for memory scan and `ScnRng`.

The `SetScn` menu selects between:

* `NORMAL`: the conservative scan path
* `FAST`: a faster path that pre-checks channels or range steps with RSSI before doing the full receive setup

In favorable conditions, `ScnRng` in `FAST` mode can scan around `150+` frequencies per second.

See [Scanning](./Scanning#scan-engine-mode-normal-vs-fast) and [Menu](./Menu#main-menu).

### Temporary scan-range exclusions

While a `ScnRng` scan is stopped on a received frequency, long-press `MENU` to exclude that frequency from the current range scan.

This was introduced with `32` slots in `v5.5.0`; current post-`v5.6.1` builds allow `64` temporary exclusions. These exclusions are cleared when the radio restarts or when the range identity changes.

See [Scanning](./Scanning#excluding-frequencies-in-scnrng).

### BEAM transfer mode

Builds with BEAM support can send the current VFO or memory-channel configuration to another radio, or receive a BEAM packet and save it to the first free memory channel.

BEAM is opened through a programmable shortcut action.

See [Advanced features](./Advanced-features#beam-transfer-mode) and [Button functions](./Button-functions#beam-action).

### Custom boot logo

Builds with logo support can display a custom `128x64` monochrome boot logo at startup.

Upload or download the logo with UV Studio, then select `LOGO` in the `POnMsg` menu.

See [UV Studio](./UV-Studio#boot-logo), [Menu](./Menu#main-menu), and [Troubleshooting](./Troubleshooting#my-custom-boot-logo-does-not-show).

### DCS / CTCSS display improvements

The `RxDCS`, `TxDCS`, `RxCTCS`, and `TxCTCS` menus now show both the selected entry position and the homologated index when one exists.

This makes it easier to distinguish normal list position, PMR446-homologated entries, extra tones, and inverted DCS entries.

See [Menu](./Menu#main-menu).

### Channel-name editing

`ChName` editing has been improved with multi-tap input, uppercase/lowercase switching, direct numeric entry with long key presses, and clearer `EXIT` behavior.

See [Menu](./Menu#main-menu).

### Spectrum analyzer persistence

The spectrum analyzer now saves more settings when leaving the sweep screen with `EXIT`, including trigger mode, automatic sensitivity profile, manual scale, and trigger level.

Starting the analyzer from `ScnRng` no longer overwrites the saved scan step or bar-count preference.

See [Spectrum analyzer](./Spectrum-analyzer#saving-settings-on-exit).

### SysInf and build information

`SysInf` is now paginated in current builds. Depending on build options, it can show identity, build date/time, commit identifier, battery information, memory usage, and QR-code project links.

See [Menu](./Menu#main-menu).

### Air Copy settings coverage

Air Copy `Settings` transfers now include the VFO area used by features such as `ScnRng`, so scan-range boundary frequencies are replicated when copying settings.

See [AirCopy](./AirCopy).

## Recent v5.x changes also worth knowing

The following changes landed shortly before `v5.5.0` and are documented in the wiki because they affect daily use:

* `SetRxA` selects different RX audio profiles for `FM` and `AM`; in `AM`, it can switch between `SHARP`, `STOCK`, and `OPEN`.
* scan lists support short names, and memory scan can switch between valid non-empty lists while scanning.
* `SysInf`, FM broadcast radio, and the spectrum analyzer UI were refined across recent builds.
* the hidden `SetNav` menu lets the same documentation work for `UV-K1` and `UV-K5 V3` navigation styles.

See [Menu](./Menu), [Scanning](./Scanning), [Radio operation](./Radio-operation), and [FM broadcast radio receiver](./FM-broadcast-radio-receiver).

## Related pages

* [Getting started](./Getting-started)
* [UV Studio](./UV-Studio)
* [Multiboot and Multiconfig](./Multiboot-and-Multiconfig)
* [Overlay apps](./Overlay-apps)
* [Application catalog](./Overlay-applications)
* [Scanning](./Scanning)
* [FoxHunt](./Fox-Hunt)
* [Beacon](./Beacon)
* [AirCopy](./AirCopy)
* [Button functions](./Button-functions)
* [Advanced features](./Advanced-features)
* [Spectrum analyzer](./Spectrum-analyzer)
* [Menu](./Menu)
