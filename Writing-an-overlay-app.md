> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/Writing-an-overlay-app/).

# Writing an overlay app

This page is for authors who want to write their own [overlay app](./Overlay-apps)
for the firmware and share it. It explains what an app is, how to build one
from the firmware repository and how to get it onto a radio and into
[UV Studio](./UV-Studio).

> [!NOTE]
> This page describes firmware `v8.0.0`: overlay API level 5 and `.app` header
> version 2. If you wrote apps for v7, start with
> [What changed since v7](#what-changed-since-v7).

The source of truth is the code:

- [`App/apps/app_api.h`](https://github.com/armel/uv-k1-k5v3-firmware-custom/blob/main/App/apps/app_api.h):
  the services an app can call;
- [`App/apps/app_overlay.h`](https://github.com/armel/uv-k1-k5v3-firmware-custom/blob/main/App/apps/app_overlay.h):
  the `.app` format, the storage and the loader;
- [`App/apps/`](https://github.com/armel/uv-k1-k5v3-firmware-custom/tree/main/App/apps):
  the apps themselves. Paths such as `snake/` below are folders of it.

## What changed since v7

| | v7 | v8 |
|---|---|---|
| Storage | 64 fixed slots of 8 KiB | a pool of 192 pages of 4 KiB (768 KiB), 96 apps at most |
| Code | 4 KiB at most | 4 KiB in RAM **at a time**; a paged app loads the rest part by part |
| Assets | 3840 bytes at most | 65,535 bytes at most |
| Data written while the app runs | none | a record log of the app's own, 1 to 15 sectors |
| API level | 4 | 5 |
| Header version | 1 | 2 |

An app packed for v7 has a version 1 header, which v8 refuses. If it only uses
services of levels 1 to 4, its source does not have to change: build it again
with the v8 tree and reinstall it.

## What an overlay app is

An overlay app is native Cortex-M0+ code stored in the radio's external flash.
To run it, the loader checks its header and CRCs, copies its code into a 4 KiB
RAM overlay at `0x20000280` and calls `app_main()`. The app then owns the radio
until `app_main()` returns; the loader commits what the app staged (its
configuration, a VFO or memory selection) and goes back to the Apps menu.

- **4 KiB of RAM.** The overlay holds the code, the constants, the initialised
  data **and** the zero-initialised data (`.bss`) that are loaded at one time.
  Large buffers go on the stack, which is outside the overlay.
- **Assets.** Texts, tables and bitmaps packed with the app stay in external
  flash; the app reads them with `asset_read()`.
- **Configuration, 16 bytes.** `cfg_load()` / `cfg_save()` keep a few bytes
  per app across launches.
- **No sandbox.** An app runs privileged with full access to memory and
  peripherals, transmitter included. A buggy app can crash the radio into a
  watchdog reset; a malicious one could brick it. The CRC is an integrity
  check, not an authentication.

There are two kinds of app:

| | Classic app | Paged app |
|---|---|---|
| Code | one image, 4 KiB at most with its data | a root that stays in RAM, plus 1 to 64 leaves loaded one at a time |
| Minimum API level | the level of the services it uses | 5 |
| Examples | `snake/`, `resistor/`, `rflog/` | `sonde/`, `spectrum/`, `aprs/` |

Start with a classic app. Go to a [paged app](#paged-apps) when the code no
longer fits.

## How apps are stored

The external flash keeps the apps in a pool of 192 pages of 4 KiB. An app takes:

| Part | Pages |
|---|---|
| header page: header, saved configuration, page map, first 3840 bytes of assets | 1 |
| code | as many as needed, 1 for a classic app |
| assets past the first 3840 bytes | as many as needed |
| record log | the number the app asks for, 0 to 15 |

An app takes at most 64 pages past its header page. Its pages can be anywhere
in the pool, in any order: a page map in the header page lists them, so the
pool never has to be defragmented. The installer (UV Studio or
`install_app.py`) chooses the pages. The app never sees them: it uses offsets
in its own assets, leaf numbers and record numbers.

The slot of an app is the number of its header page, 0 to 95. The Apps menu
does not show it: it lists the apps in their own order, which UV Studio can
change.

## Start from an existing app

Each app is a folder of `App/apps/`:

| File | Role |
|---|---|
| `<name>_app.c` | the app, or the root of a paged app |
| `leaf*.c` | paged app only: the leaves |
| `build.sh` | its name, version, API level and packing options |
| `app.ld` | the linker script: what goes in the 4 KiB overlay |
| `gen_assets.py` | optional: builds `<name>_assets.bin` and the `<name>_assets.h` of offsets |
| `README.md` | what the app does and how to use it |

Copy a small app close to yours and rename it: `snake/` (a game with assets, a
title screen and a saved best score) or `resistor/` (a tool). In `build.sh`,
set `APP_NAME` (15 characters at most: it is the name the radio and UV Studio
show), `APP_VER` and `APP_API_MIN`. In `app.ld`, only the comment and the
overflow message name the app.

## The entry point

```c
#include "../app_api.h"

static const app_api_t *A;

__attribute__((section(".text.entry"), used))
void app_main(const app_api_t *api)
{
    A = api;
    A->backlight_on();
    for (;;) {
        if (A->get_key() == APP_KEY_EXIT)
            break;
        A->display_clear();
        A->print_bold("HELLO", 0, 127, 3);
        A->blit_full();
        A->backlight_update();
        A->delay_ms(20);
    }
}
```

- `app_main` must be in the `.text.entry` section: `app.ld` places that section
  first, at offset 0 of the code, where the loader jumps.
- **Never name a function `entry`.** With `-ffunction-sections`, GCC puts it in
  `.text.entry` too; it can then land at offset 0 instead of `app_main`, and
  the app freezes as it starts.
- Return from `app_main` to quit. `EXIT` is the usual key for it.
- `get_key()` returns the key held down (`APP_KEY_INVALID` when none), not a
  key press: keep the previous key to detect a new press or to repeat it, as
  `snake/` does.
- Call `backlight_update()` in the loop: it runs the backlight timeout and
  fade.

### Keys

The navigation keys give `APP_KEY_UP` and `APP_KEY_DOWN` on both radios. To
change a value with them, use `nav_dir(key)`: it follows `SetNav` and returns
-1, +1 or 0.

`app_api.h` also declares four keys, `APP_KEY_K10_AB`, `APP_KEY_K10_VM`,
`APP_KEY_K10_BAND` and `APP_KEY_K10_SIDE3`, that only the UV-K10 Pro has. A
UV-K1 or UV-K5 V3 never sends them: if your app uses them, give their functions
a second key too.

## The API

Everything the app uses comes from the `app_api_t` table that `app_main()`
receives: drawing and blits, keys, delays and clocks, the BK4829 registers,
RSSI and frequencies, transmit, broadcast FM, configuration, assets, hand-off
to another app, the serial ports, the memory channels and the live position.
`app_api.h` documents each service where it is declared.

### API levels

The table only grows: within ABI 1, a service never moves. A firmware release
that adds services raises the API level:

| Level | Adds |
|---|---|
| 1 | the baseline: display, keys, radio, TX, FM, config, BEAM bridge |
| 2 | `ticks_ms`, `rand32`, `asset_read`, division helpers, system information, stack margin |
| 3 | number formatters, RX audio capture, `cycles_48mhz`, `draw_frequency`, hand-off, `tx_prepare`, serial ports, `blit_page` / `lcd_feed` / `viewer_update`, `vfo_stage` |
| 4 | `mr`: memory channels and scan lists; `tx_power`: the TX power of the app's own transmissions; `gps_position`: a live position, sent by K5Viewer |
| 5 | the services of the next table |

| Level 5 service | For |
|---|---|
| `leaf_load` | [paged apps](#paged-apps) |
| `rec_log` | [a log](#record-log) written while the app runs |
| `mr` with `APP_MR_READ_FULL` | all the settings of a memory channel |
| `radio_ctl` | radio operations that depend on the model: RX path, AGC, filter, settled RSSI |
| `aprs_ctl` | the APRS receiver and the APRS log of the firmware |
| `rflog_ctl` | reading and clearing the RX/TX log |
| `my_call_set` | changing the `MyCall` callsign that `my_call` reads |
| `flash_ctl` | direct access to the external flash, for service apps such as AirCopy |
| `sys_debug` | the RAM layout, and the stack depth of the last apps in a debug firmware |

Set `APP_API_MIN` in `build.sh` to the highest level of the services the app
calls: the loader refuses an app whose level is above the firmware's. An app
with assets needs level 2 at least, a paged app level 5. To use a newer service
only when it is there, test `api->api_level` (or `api->api_size`) before
calling it.

### Capabilities

Some services exist only in builds that include them. An app that needs one
declares it with `--require` on the `pack_app.py` line of `build.sh`; a
firmware without it refuses the app at launch:

| `--require` | For |
|---|---|
| `fm` | broadcast FM (`fm_*`) |
| `beam2` | the BEAM channel bridge (`beam_prepare`, `beam_get`, `beam_save`, `beam_draw`) and `vfo_stage` |
| `sysinfo` | the `sys_*` system information |
| `cfgproxy` | an editor app that rewrites the settings block of another app |
| `serial` | `serial_read` / `serial_write` / `serial_ctl` |
| `flashrw` | `flash_ctl` |

A live position is not a capability, because it can be absent: `gps_position`
then returns `false`, and the app must handle it.

### Other packing options

| Option | Effect |
|---|---|
| `--assets FILE` | packs the read-only assets (API level 2) |
| `--leaf FILE`, `--win-size N` | [paged app](#paged-apps): its leaves, in order, and the size of the window |
| `--log-sectors N` | gives the app a [record log](#record-log) of N sectors of 4 KiB |
| `--shortcut NAME` | makes the app the target of a key action: `fm`, `foxhunt`, `beacon`, `beam`, `tonecall`, `spectrum`, `aprs` or `rflog` |
| `--screensaver` | lets the screen saver start while the app is idle: `get_key()` then returns `APP_KEY_SAVER` (skip the frame) and `APP_KEY_WAKE` (redraw) |
| `--exit-main` | goes back to the radio screen, not to the Apps menu, when the app returns |
| `--save-screen` | keeps the screen left at exit in the last 1024 bytes of the assets, for the next launch. The assets must then fit in 3840 bytes |
| `--silent-service` | lets the firmware run the app without a screen, for one job. Reserved for the official apps: only `APRS` uses it |

## Rules the code must follow

- **No firmware symbols and no C library.** Apps are built apart from the
  firmware with `-ffreestanding -nostdlib`; only `libgcc` is linked. Every
  service comes from the API table. If GCC emits a call to `memset` or
  `memcpy` (zeroing or copying a large struct), define it in the app, as
  `rapidroll/` does.
- **Division.** The Cortex-M0+ has no divide instruction. Instead of linking
  libgcc's division (a few hundred bytes), forward it to the resident helpers
  (API level 2), as `afscope/` does:

  ```c
  uint64_t __aeabi_idivmod(int32_t n, int32_t d) { return A->idivmod(n, d); }
  uint64_t __aeabi_idiv(int32_t n, int32_t d) __attribute__((alias("__aeabi_idivmod")));
  uint64_t __aeabi_uidivmod(uint32_t n, uint32_t d) { return A->uidivmod(n, d); }
  uint64_t __aeabi_uidiv(uint32_t n, uint32_t d) __attribute__((alias("__aeabi_uidivmod")));
  ```

- **Never write flash yourself.** The overlay is also the external flash's
  sector cache: an ordinary write while the app runs would overwrite the app.
  `cfg_save`, `fm_commit`, `beam_save`, `vfo_stage`, `my_call_set` and `mr`
  only stage the change; the loader writes it after `app_main()` returns.
  `rec_log` and `flash_ctl` are the two exceptions: they do not use the cache.
  Never touch the internal flash controller.
- **Configuration.** `cfg_load` reads `0xFF` bytes until the app has saved
  something: keep a magic number and a version in the saved bytes and fall
  back to defaults when they do not match.
- **Save when a setting changes, not only on `EXIT`.** The radio can be
  switched off while the app runs. At the next power-on, the firmware starts
  the app again with the last configuration given to `cfg_save`.
- **Transmit only when allowed.** Check `tx_state()` (0 means allowed) before
  keying, end with `tx_end()`, and transmit only where your licence allows it.
  To transmit at another power than the VFO's, call `tx_power(level)` before
  `tx_set_params()` or `tx_prepare()`: the VFO keeps its own power.
- **Leave the radio as you found it.** Restore the BK4829 registers and the AF
  mode the app changed, close an RX audio capture, turn the LED off.

### The stack

An app has about 3.7 KiB of stack. If it runs the firmware's
APRS receiver (`aprs_ctl`), only about 1.5 KiB remain, because the receiver uses
part of that RAM. Check the margin with `sys_stack_free_min()` (API level 2);
`sys_debug` gives the exact limits.

## Fitting in 4 KiB

The build fails when code, data and `.bss` together exceed 4096 bytes. What
the existing apps do:

- **Globals in one struct.** Thumb-1 code then reaches every field from one
  base address: one literal per function instead of one per global. Put the
  byte fields first, so that their offsets stay below 32 (`snake/`).
- **Buffers on the stack.** A local array in `app_main()` costs no overlay
  byte: `snake/` keeps its 1 KiB body ring there.
- **Data in the assets.** Texts, tables, bitmaps and title screens go in the
  assets, read into a stack buffer when needed.
  [`app_assets.py`](https://github.com/armel/uv-k1-k5v3-firmware-custom/blob/main/App/apps/app_assets.py)
  builds them: `gen_assets.py` declares each item and gets a header of offsets,
  so the code and the data cannot drift apart. `app_art.py` draws title
  screens.
- **Resident helpers.** `append_i32` / `append_u32` format numbers,
  `draw_frequency` draws a frequency as the main screen does, and the division
  helpers replace libgcc's.

If that is not enough, make it a paged app.

## Paged apps

A paged app keeps a **root** in RAM and loads its **leaves** one at a time into
a window at the end of the overlay:

```text
0x20000280  +---------------------------+
            | root: main loop, state,   |  stays in RAM while the app runs
            | shared functions          |
            +---------------------------+  4096 - LEAF_WIN_SIZE
            | window: leaf 0, or leaf 1,|  replaced by leaf_load()
            | or leaf 2...              |
0x20001280  +---------------------------+
```

All the leaves are linked at the address of the window. `leaf_load(id)` copies
a leaf there, unless it already is, and checks its CRC. The root may call the
leaf only if `leaf_load` returned `true`:

```c
if (A->leaf_load(LEAF_SKY))
    sky_draw();
```

### Rules

- **A leaf never calls another leaf.** It returns to the root, which loads the
  next one. `leaf_load` returns `false` when code in the window calls it, and
  the linker rejects a reference from one leaf to another (`NOCROSSREFS`).
- **A leaf can call the root and the API.** Put the functions that several
  leaves need in the root.
- **Whatever must last lives in the root or on the stack of `app_main()`.** A
  leaf that is loaded again starts from its image in flash: a variable stored
  in the leaf itself loses its value.
- **Loading takes time**, one or two milliseconds per KiB. Do not load a leaf
  in a loop that samples audio: `sonde/` keeps the decoder in the window and
  loads the display leaf only to redraw.

### Splitting an app

Cut by moments of use, not by source file. For instance:

- one leaf per screen or per page (`aprs/`);
- drawing, keys and start-up in different leaves (`spectrum/`);
- one leaf per decoder, all with the same functions (`sonde/`).

When several leaves offer the same functions, start each one with a structure
of function pointers placed first by the linker script. The root then finds it
at the address of the window, whichever leaf is loaded: `sonde_ops_t` in
`sonde/` and `aprs_leaf_ops_t` in `aprs/` do that.

A leaf can also hold only data: `badapple/` stores most of its film in leaves.

### Building one

`sonde/` is a good model to copy. In its `build.sh`:

- `LEAF_WIN_SIZE` is the size of the window, a multiple of 4: it must hold the
  largest leaf, and the root gets the rest of the 4 KiB;
- each leaf is extracted from the linked file with `objcopy` into its own
  `leafN.bin`;
- `pack_app.py` receives the root, then `--win-size` and one `--leaf` per
  leaf, in the order of their numbers.

`./compile-app.sh sonde` prints the size of the root and of each leaf, and
the range of `LEAF_WIN_SIZE` that fits. If the root is too large, move code to
a leaf. If a leaf is too large, split it.

## Record log

An app packed with `--log-sectors N` (1 to 15) owns a log in flash, which it
can write while it runs. It survives `EXIT` and a switch-off. Installing or
updating the app erases it.

The log holds records of 252 bytes at most. The newest replace the oldest, one
4 KiB sector at a time, so use two sectors or more if you do not want to lose
everything when the log wraps.

`rec_log(op, arg, rec)` does everything:

| Operation | Effect |
|---|---|
| `APP_LOG_OPEN` | call it once at launch, with the size of a record and the app's queue |
| `APP_LOG_COUNT` | number of records held |
| `APP_LOG_READ` | reads one record, 0 being the newest |
| `APP_LOG_FLUSH` | writes the queue to the log |
| `APP_LOG_CLEAR` | erases everything |

The queue (`app_log_queue_t`) is the list of recent records the app keeps in
its RAM. `READ` gives the records of the queue, then those of the log, so the
app reads both the same way. Call `FLUSH` when a pause does not matter: a
record takes about 1.5 ms, but a sector to erase takes 35 ms, and 300 ms at
worst.

`acarsrx/` and `pocsagrx/` keep their messages this way.

## Build

With Docker, as for the firmware, from the repository root:

```sh
./compile-app.sh myapp
```

The first run builds the Docker image from the repository's `Dockerfile`. The
`.app` lands in `build/Apps/`, with a table of the space used in the overlay
and in the pool. Without Docker, with `arm-none-eabi-gcc` on the `PATH`:

```sh
cd App/apps/myapp && ./build.sh
```

`build.sh` generates the assets, compiles and links at `0x20000280`, extracts
the binary, then [`pack_app.py`](https://github.com/armel/uv-k1-k5v3-firmware-custom/blob/main/App/apps/pack_app.py)
writes the `.app`: a 64-byte header, the code, then the assets. `pack_app.py`
reads the format constants (magic, ABI and API levels, sizes) from `app_api.h`
and `app_overlay.h`, so it always matches the firmware of the same tree.

In a paged app, the code part contains a directory (`FLV2`), the table of the
leaves, the root, then the leaves.

### The header

| Offset | Field | Content |
|---|---|---|
| 0 | `magic` | `FAP1` |
| 4 | `hdr_version` | 2 |
| 6 | `abi_major` | 1 |
| 7 | `api_min` | `APP_API_MIN` |
| 8 | `code_size` | bytes of code: 4096 at most, or root and leaves of a paged app |
| 12 | `code_crc32` | CRC-32 (zlib) of the code |
| 16 | `entry_off` | 0 |
| 18 | `flags` | committed, screen saver, exit to main, save screen, log sectors, shortcut, paged, silent service |
| 20 | `name` | `APP_NAME`, NUL-terminated, 16 bytes |
| 36 | `version` | `APP_VER`, NUL-terminated, 16 bytes |
| 52 | `link_vma` | `0x20000280` |
| 56 | `required_caps` | the `--require` bits |
| 60 | `asset_size` | bytes of assets |
| 62 | `asset_crc` | low 16 bits of the assets' CRC-32 |

The radio refuses an app whose magic, header version, ABI, API level,
capabilities, sizes, link address or CRCs do not match.
[Overlay apps](./Overlay-apps#compatibility-messages) lists the messages it
shows.

## Try it on a radio

1. Run Fusion on the radio, at an API level at least the app's `APP_API_MIN`
   (`APP_API_LEVEL` in the firmware's `app_api.h`).
2. In [UV Studio](./UV-Studio), open **Apps**, connect the radio and install
   the local `.app` file.
3. On the radio, open the Apps menu (`F` then `7`), select the app and press
   `M`.

You can also install it from a terminal, with Python and `pyserial`. Close UV
Studio first, because only one program can use the serial port:

```sh
python3 App/apps/install_app.py /dev/cu.usbmodemXXXX build/Apps/MyApp.app --verify
```

`--list` shows the installed apps and the use of the pool, and `--remove N`
removes the app of slot N. When an app of the same name is already installed,
the tool updates it and keeps its settings.

The UV Studio Live Viewer shows the radio's screen on the computer while the
app runs, if the app draws with `blit_full` or `blit_line`, or calls
`viewer_update`: `blit_page` and `lcd_feed` do not feed it.

## Work with other apps

`handoff(name, message, length)` asks the loader to start another installed app
when yours returns, with a message of 32 bytes at most. The other app reads it
with `handoff_read()`. This is how a radiosonde decoder opens
[GeoNav](./App-GeoNav) or [QR Map](./App-QR-Map). `handoff` returns `false`
when the app is not installed: tell the user.

## Share it

When the app works, open **Apps > Community > Propose an app** in UV Studio
with the radio connected and the app running. UV Studio checks the `.app`,
captures the screen from the radio, shows the card as the Community tab will
draw it, then opens the submission on GitHub: you only click **Create**. A bot
checks it, then a maintainer reviews it; once published, it appears in the
Community tab of the radios that can run it.

- UV Studio identifies an app by its name reduced to lower-case letters and
  digits, so `Sky Watch` and `SkyWatch` are the same app. It cannot be the
  name of an official app.
- The description is one sentence in English, 140 characters at most.
- To update a published app, submit a higher version from the same GitHub
  account.
- An app packed with `--silent-service` is refused.
- When a firmware release changes the ABI or the header version, published apps
  stop loading: submit a rebuilt version.

## Related pages

* [Overlay apps](./Overlay-apps)
* [Application catalog](./Overlay-applications)
* [UV Studio](./UV-Studio)
