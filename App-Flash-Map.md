> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-Flash-Map/).

# Flash Map

This page documents the `Flash Map` overlay application for Fusion in firmware `v7.0.0`. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps), then launch it from `F + 7`.

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 or `LEFT` / `RIGHT` on UV-K1. In the controls below, `UP/LEFT` and `DOWN/RIGHT` refer to these equivalent keys.

`Flash Map` is a read-only view of the radio's physical `2 MiB` external-Flash layout. A vertical ribbon links each region in address order, including configuration banks, the `512 B` calibration window, the unused remainder of its sector, the separate boot-logo sector, free space, the RX/TX log, redundant multiboot state sectors, five firmware slots, `64` active app slots, reserved app expansion, five v7 firmware-asset zones, the Sonic 4K interoperability reserve, and the three security registers.

Each ribbon card uses three lines: the zone or stored slot name, a short explanation or slot details, then its inclusive hexadecimal range (`0x000000-0x00FFFF`) and size. A compact inverse-video capsule at the right of the title identifies the broad type: `CONF`, `CAL`, `LOGO`, `FREE`, `LOG`, `FW`, `MB`, `APP`, `ASSET`, `4K`, or security-register state. The firmware slot, configuration bank, multiboot state sector, and firmware-asset zone selected by the active multiboot record use a `LIVE` capsule instead. State cards report whether their record is erased, corrupt, legacy, or valid; a valid record also shows its generation and selected firmware/configuration pair.

For a committed firmware or app slot with a recognized header, the title shows its stored name, for example `FW1 Fusion` or `A03 SystemInfo`. A firmware card shows its version and occupied space against the `118 KB` image limit. An app card shows its version, rounded-up code size, and asset size when present. Each firmware-asset card covers `16 KiB` and corresponds to `Main` or user slot `1`–`4`. Erased slots are marked `EMPTY`; malformed or incomplete headers are marked `BAD HEADER`. A narrow solid band identifies the unallocated `CAL RESERVE`, `FREE`, and `APP RESERVE` regions. The coordinated Sonic 4K allocation covers `0x1DE000-0x1FFFFF` (`136 KB`).

### Map controls

| Key | Action |
| --- | --- |
| `UP/LEFT` or `DOWN/RIGHT` | Scroll one region; hold to repeat |
| `F`, then `UP/LEFT` | Jump directly to the first region |
| `F`, then `DOWN/RIGHT` | Jump directly to the last region |
| `1` | Jump to `CONFIG 0` |
| `2` | Jump to `CALIBRATION` |
| `3` | Jump to `BOOT LOGO` |
| `4` | Jump to `RX/TX LOG` |
| `5` | Jump to the first firmware slot (`FW0`) |
| `6` | Jump to the first additional configuration bank (`CONFIG 1`) |
| `7` | Jump to the first multiboot state sector (`STATE A`) |
| `8` | Jump to the first overlay-app slot (`A01`) |
| `9` | Jump to `APP RESERVE` |
| `0` | Jump to `SONIC 4K` |
| `M` | Open the read-only dump of the region whose card is at the top |
| `EXIT` | Exit the application |

### Dump controls

The dump begins in hexadecimal mode with eight bytes per line. Text mode shows sixteen bytes per line and replaces non-printable bytes with a dot. The address at the start of every line is always hexadecimal.

| Key | Action |
| --- | --- |
| `UP/LEFT` or `DOWN/RIGHT` | Show the previous or next page; hold to repeat |
| `F`, then `UP/LEFT` | Jump to the beginning of the region |
| `F`, then `DOWN/RIGHT` | Jump to the last page of the region |
| `0`–`9` | Jump to 0–90% of the region in 10% steps |
| `*` | Toggle between `HEX` and `TEXT` views |
| `M` or `EXIT` | Return to the map |

`F` arms only the next navigation key and can be pressed again to cancel it. `EXIT` returns from the dump to the map before it can close the application. `Flash Map` requires the resident `sysinfo` capability because it uses the overlay API's read-only external-Flash service. The map and dump do not modify radio settings or Flash contents.

## Related pages

* [Multiboot and Multiconfig](./Multiboot-and-Multiconfig)
* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
* [UV Studio](./UV-Studio#apps)
* [Recent changes](./Recent-changes)

