> 🌐 **Translate**
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/Recent-changes/).

# Recent changes

This page summarizes the main user-visible changes after `v5.5.0`, currently prepared on the `feature_update_v5` branch for the upcoming `v5.6.0` release, and points to the detailed wiki pages for each feature.

For the official release archive, see the [GitHub releases page](https://github.com/armel/uv-k1-k5v3-firmware-custom/releases).

## Upcoming v5.6.0 highlights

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

See [Menu](./Menu#main-menu) and [UVTools2 web tool](./UVTools2-web-tool#custom-boot-logo).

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

### K5Viewer and screenshot updates

Screen-saver frames are synchronized to K5Viewer, and screenshot handling has been optimized to reduce RAM usage and avoid stale chunks.

See [Advanced features](./Advanced-features#k5-viewer).

### Fixes and refinements

The upcoming release also includes several behavior fixes and UI refinements:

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

Up to `32` frequencies can be excluded. These exclusions are temporary and are cleared when the radio restarts or when the range identity changes.

See [Scanning](./Scanning#excluding-frequencies-in-scnrng).

### BEAM transfer mode

Builds with BEAM support can send the current VFO or memory-channel configuration to another radio, or receive a BEAM packet and save it to the first free memory channel.

BEAM is opened through a programmable shortcut action.

See [Advanced features](./Advanced-features#beam-transfer-mode) and [Button functions](./Button-functions#beam-action).

### Custom boot logo

Builds with logo support can display a custom `128x64` monochrome boot logo at startup.

Upload or download the logo with UVTools2, then select `LOGO` in the `POnMsg` menu.

See [UVTools2 web tool](./UVTools2-web-tool#custom-boot-logo), [Menu](./Menu#main-menu), and [Troubleshooting](./Troubleshooting#my-custom-boot-logo-does-not-show).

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

See [Advanced features](./Advanced-features#air-copy).

## Recent v5.x changes also worth knowing

The following changes landed shortly before `v5.5.0` and are documented in the wiki because they affect daily use:

* `SetRxA` selects different RX audio profiles for `FM` and `AM`; in `AM`, it can switch between `SHARP`, `STOCK`, and `OPEN`.
* scan lists support short names, and memory scan can switch between valid non-empty lists while scanning.
* `SysInf`, FM broadcast radio, and the spectrum analyzer UI were refined across recent builds.
* the hidden `SetNav` menu lets the same documentation work for `UV-K1` and `UV-K5 V3` navigation styles.

See [Menu](./Menu), [Scanning](./Scanning), [Radio operation](./Radio-operation), and [FM broadcast radio receiver](./FM-broadcast-radio-receiver).

## Related pages

* [Getting started](./Getting-started)
* [UVTools2 web tool](./UVTools2-web-tool)
* [Scanning](./Scanning)
* [Button functions](./Button-functions)
* [Advanced features](./Advanced-features)
* [Spectrum analyzer](./Spectrum-analyzer)
* [Menu](./Menu)
