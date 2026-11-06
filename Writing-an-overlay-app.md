> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/Writing-an-overlay-app/).

# Writing an overlay app

This page is for authors who want to write their own [overlay app](./Overlay-apps)
for the firmware and share it. It explains what an app is, how to build one
from the firmware repository and how to get it onto a radio and into
[UV Studio](./UV-Studio).

> [!NOTE]
> This page describes the v7 firmware, where the `Fusion` edition carries the
> overlay apps, at API level 4. In `v6.3.0`, they run on the `Labs` edition, at
> API level 3.

The source of truth is the code: [`App/apps/app_api.h`](https://github.com/armel/uv-k1-k5v3-firmware-custom/blob/main/App/apps/app_api.h)
(the services an app can call), [`App/apps/app_overlay.h`](https://github.com/armel/uv-k1-k5v3-firmware-custom/blob/main/App/apps/app_overlay.h)
(the `.app` format and the loader) and the apps of [`App/apps/`](https://github.com/armel/uv-k1-k5v3-firmware-custom/tree/main/App/apps),
which are all built the same way.

## What an overlay app is

An overlay app is native Cortex-M0+ code stored in the radio's external flash.
To run it, the loader checks its header and CRCs, copies its code into a 4 KiB
RAM overlay at `0x20000280` and calls `app_main()`. The app then owns the radio
until `app_main()` returns; the loader commits what the app staged (its
configuration, a VFO or memory selection) and goes back to the Apps menu.

- **4 KiB in all.** The overlay holds the code, the constants, the initialised
  data **and** the zero-initialised data (`.bss`) of the app. Large buffers go
  on the stack (it is outside the overlay) and large read-only data goes in
  the assets.
- **Assets, up to 3840 bytes.** Texts, tables and bitmaps packed with the app
  stay in external flash; the app reads them with `asset_read()`.
- **Configuration, 16 bytes.** `cfg_load()` / `cfg_save()` keep a few bytes
  per app across launches.
- **64 slots.** Fusion stores up to 64 apps; each slot holds the header, the
  configuration, the assets and the code.
- **No sandbox.** An app runs privileged with full access to memory and
  peripherals, transmitter included. A buggy app can crash the radio into a
  watchdog reset; a malicious one could brick it. The CRC is an integrity
  check, not an authentication.

## Start from an existing app

Each app is a folder of `App/apps/`:

| File | Role |
|---|---|
| `<name>_app.c` | the app; often one file |
| `build.sh` | its name, version, API level and packing options |
| `app.ld` | the linker script: everything in the 4 KiB overlay |
| `gen_assets.py` | optional: builds `<name>_assets.bin` and the `<name>_assets.h` of offsets |
| `README.md` | what the app does and how to use it |

Copy a small app close to yours and rename it: [`snake/`](https://github.com/armel/uv-k1-k5v3-firmware-custom/tree/main/App/apps/snake) (a game with assets, a
title screen and a saved best score) or [`resistor/`](https://github.com/armel/uv-k1-k5v3-firmware-custom/tree/main/App/apps/resistor) (a tool). In `build.sh`,
set `APP_NAME` (16 characters at most: it is the name the radio and UV Studio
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
  [`snake/`](https://github.com/armel/uv-k1-k5v3-firmware-custom/tree/main/App/apps/snake) does.
- Call `backlight_update()` in the loop: it runs the backlight timeout and
  fade.

## The API

Everything the app uses comes from the `app_api_t` table that `app_main()`
receives: drawing and blits, keys, delays and clocks, the BK4829 registers,
RSSI and frequencies, transmit, broadcast FM, configuration, assets, hand-off
to another app, the USB-C serial port and the memory channels. `app_api.h`
documents each service where it is declared.

### API levels

The table only grows: within ABI 1, a service never moves. Each firmware
release that adds services raises the API level:

| Level | Adds |
|---|---|
| 1 | the v6.0.0 baseline: display, keys, radio, TX, FM, config, BEAM bridge |
| 2 | `ticks_ms`, `rand32`, `asset_read`, division helpers, system information, stack margin |
| 3 | number formatters, RX audio capture, `cycles_48mhz`, `draw_frequency`, hand-off, `tx_prepare`, serial, `blit_page` / `lcd_feed` / `viewer_update`, `vfo_stage` |
| 4 | `mr`: memory channels and scan lists; `tx_power`: the TX power of the app's own transmissions |

Set `APP_API_MIN` in `build.sh` to the highest level of the services the app
calls: the loader refuses an app whose level is above the firmware's. An app
with assets needs level 2 at least. To use a newer service only when it is
there, test `api->api_level` (or `api->api_size`) before calling it.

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

Fusion provides all five.

### Other packing options

| Option | Effect |
|---|---|
| `--assets FILE` | packs the read-only assets (3840 bytes at most, API level 2) |
| `--screensaver` | lets the screen saver start while the app is idle: `get_key()` then returns `APP_KEY_SAVER` (skip the frame) and `APP_KEY_WAKE` (redraw) |
| `--exit-main` | goes back to the radio screen, not to the Apps menu, when the app returns |
| `--save-screen` | keeps the screen left at exit in the last 1024 bytes of the assets, for the next launch |

## Rules the code must follow

- **No firmware symbols and no C library.** Apps are built apart from the
  firmware with `-ffreestanding -nostdlib`; only `libgcc` is linked. Every
  service comes from the API table. If GCC emits a call to `memset` or
  `memcpy` (zeroing or copying a large struct), define it in the app, as
  [`rapidroll/`](https://github.com/armel/uv-k1-k5v3-firmware-custom/tree/main/App/apps/rapidroll) does.
- **Division.** The Cortex-M0+ has no divide instruction. Instead of linking
  libgcc's division (a few hundred bytes), forward it to the resident helpers
  (API level 2), as [`afscope/`](https://github.com/armel/uv-k1-k5v3-firmware-custom/tree/main/App/apps/afscope) does:

  ```c
  uint64_t __aeabi_idivmod(int32_t n, int32_t d) { return A->idivmod(n, d); }
  uint64_t __aeabi_idiv(int32_t n, int32_t d) __attribute__((alias("__aeabi_idivmod")));
  uint64_t __aeabi_uidivmod(uint32_t n, uint32_t d) { return A->uidivmod(n, d); }
  uint64_t __aeabi_uidiv(uint32_t n, uint32_t d) __attribute__((alias("__aeabi_uidivmod")));
  ```

- **Never write flash.** The overlay is also the external flash's sector
  cache: erasing or writing it while the app runs would overwrite the app.
  `cfg_save`, `fm_commit`, `beam_save`, `vfo_stage` and `mr` only stage the
  change; the loader writes it after `app_main()` returns. Never touch the
  internal flash controller.
- **Configuration.** `cfg_load` reads `0xFF` bytes until the app has saved
  something: keep a magic number and a version in the saved bytes and fall
  back to defaults when they do not match.
- **Transmit only when allowed.** Check `tx_state()` (0 means allowed) before
  keying, end with `tx_end()`, and transmit only where your licence allows it.
  To transmit at another power than the VFO's, call `tx_power(level)` before
  `tx_set_params()` or `tx_prepare()`: the VFO keeps its own power.
- **Leave the radio as you found it.** Restore the BK4829 registers and the AF
  mode the app changed, close an RX audio capture, turn the LED off.

## Fitting in 4 KiB

The build fails when code, data and `.bss` together exceed 4096 bytes. What
the existing apps do:

- **Globals in one struct.** Thumb-1 code then reaches every field from one
  base address: one literal per function instead of one per global. Put the
  byte fields first, so that their offsets stay below 32 ([`snake/`](https://github.com/armel/uv-k1-k5v3-firmware-custom/tree/main/App/apps/snake)).
- **Buffers on the stack.** A local array in `app_main()` costs no overlay
  byte: [`snake/`](https://github.com/armel/uv-k1-k5v3-firmware-custom/tree/main/App/apps/snake) keeps its 1 KiB body ring there. Check the margin with
  `sys_stack_free_min()` (API level 2).
- **Data in the assets.** Texts, tables, bitmaps and title screens go in the
  assets, read into a stack buffer when needed. [`app_assets.py`](https://github.com/armel/uv-k1-k5v3-firmware-custom/blob/main/App/apps/app_assets.py) builds them:
  `gen_assets.py` declares each item and gets a header of offsets, so the code
  and the data cannot drift apart. `app_art.py` draws title screens.
- **Resident helpers.** `append_i32` / `append_u32` format numbers,
  `draw_frequency` draws a frequency as the main screen does, and the division
  helpers replace libgcc's.

## Build

With Docker, as for the firmware, from the repository root:

```sh
./compile-app.sh myapp
```

The first run builds the Docker image from the repository's `Dockerfile`. The
`.app` lands in `build/Apps/`, with a table of the space used in the 4 KiB.
Without Docker, with `arm-none-eabi-gcc` on the `PATH`:

```sh
cd App/apps/myapp && ./build.sh
```

`build.sh` generates the assets, compiles and links at `0x20000280`, extracts
the binary, then [`pack_app.py`](https://github.com/armel/uv-k1-k5v3-firmware-custom/blob/main/App/apps/pack_app.py) writes the `.app`: a 64-byte header, the code,
then the assets. `pack_app.py` reads the format constants (magic, ABI and API
levels, sizes) from `app_api.h` and `app_overlay.h`, so it always matches the
firmware of the same tree.

### The header

| Offset | Field | Content |
|---|---|---|
| 0 | `magic` | `FAP1` |
| 4 | `hdr_version` | 1 |
| 6 | `abi_major` | 1 |
| 7 | `api_min` | `APP_API_MIN` |
| 8 | `code_size` | bytes of code, 4096 at most |
| 12 | `code_crc32` | CRC-32 (zlib) of the code |
| 16 | `entry_off` | 0 |
| 18 | `flags` | committed, screen saver, exit to main, save screen |
| 20 | `name` | `APP_NAME`, NUL-terminated, 16 bytes |
| 36 | `version` | `APP_VER`, NUL-terminated, 16 bytes |
| 52 | `link_vma` | `0x20000280` |
| 56 | `required_caps` | the `--require` bits |
| 60 | `asset_size` | bytes of assets, 3840 at most |
| 62 | `asset_crc` | low 16 bits of the assets' CRC-32 |

The radio refuses an app whose magic, header version, ABI, API level,
capabilities, sizes, link address or CRCs do not match. The community check
and UV Studio check the same things before a submission.

## Try it on a radio

1. Run Fusion on the radio, at an API level at least the app's `APP_API_MIN`
   (`APP_API_LEVEL` in the firmware's `app_api.h`).
2. In [UV Studio](./UV-Studio), open **Apps**, connect the radio, then **Community > Install
   a .app**: choose the `.app` and a free slot.
3. On the radio, open the Apps menu (`F` then `7`), select the app and press
   `MENU`.

The UV Studio Live Viewer shows the radio's screen on the computer while the
app runs, if the app draws with `blit_full` or `blit_line`, or calls
`viewer_update`: `blit_page` and `lcd_feed` do not feed it.

## Share it

When the app works, open **Apps > Community > Propose an app** in UV Studio
with the radio connected and the app running. UV Studio checks the `.app`,
captures the screen from the radio, shows the card as the Community tab will
draw it, then opens the submission on GitHub: you only click **Create**. A bot
checks it within a minute or two, then a maintainer reviews it; once
published, it appears in the Community tab of every UV Studio.

- UV Studio identifies an app by its name reduced to lower-case letters and
  digits, so `Sky Watch` and `SkyWatch` are the same app. It cannot be the
  name of an official app.
- The description is one sentence in English, 140 characters at most.
- To update a published app, submit a higher version from the same GitHub
  account.
- When a firmware release changes the ABI, published apps stop loading: submit
  a rebuilt version.

## Related pages

* [Overlay apps](./Overlay-apps)
* [Application catalog](./Overlay-applications)
* [UV Studio](./UV-Studio)
