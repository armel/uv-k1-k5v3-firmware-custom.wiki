> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-Flash-Map/).

# Flash Map

This page documents the `Flash Map` overlay application for Fusion in firmware `v8.0.0`. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps), then launch it from `F + 7`.

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 V3 or `LEFT` / `RIGHT` on UV-K1.

`Flash Map` is a read-only view of the radio's physical `2 MiB` external-Flash layout.

![Flash Map on the first regions](images/flashmap.png)

A vertical ribbon links the regions in address order:

| Address | Region |
| --- | --- |
| `0x000000` | configuration bank 0 (`Main` channels and settings) |
| `0x010000` | calibration, `512 bytes`, then unused space |
| `0x011000` | boot logo |
| `0x012000` | free |
| `0x017000` | AirCopy workspace |
| `0x018000` | RX/TX log |
| `0x020000` | five firmware slots of `128 KiB` |
| `0x0C0000` | configuration banks 1 to 4 |
| `0x100000` | two multiboot state sectors |
| `0x102000` | app pool, pages 0 to 127 |
| `0x182000` | free |
| `0x188000` | background APRS log |
| `0x18A000` | app pool, pages 128 to 191 (numbered downward) |
| `0x1CA000` | five firmware-asset zones of `16 KiB` |
| `0x1DE000` | area reserved for Sonic 4K |

The three security registers of the Flash chip, which are outside this map, come last.

Each ribbon card uses three lines: the zone or stored name, a short explanation or details, then its hexadecimal range and size. A capsule at the right of the title gives the type: `CONF`, `CAL`, `LOGO`, `FREE`, `WORK`, `LOG`, `FW`, `MB`, `APP`, `ASSET`, `4K`, or the state of a security register. The firmware slot, configuration bank, multiboot state sector, and firmware-asset zone in use show `LIVE` instead. State cards report whether their record is erased, corrupt, legacy, or valid; a valid record also shows its generation and the selected firmware/configuration pair.

A firmware card shows the stored name, the version, and the space used out of the `118 KB` image limit. An app card shows the name, version, code size, and asset size. Pages 0 to 95 of the app pool have a card each, because an app's header page can be there; a page without a header is either free or holds a part of another app. The rest of the pool is shown as two blocks.

![Flash Map on the first pages of the app pool](images/flashmap-apps.png)

### Map controls

| Key | Action |
| --- | --- |
| `UP` or `DOWN` | Scroll one region; hold to repeat |
| `F`, then `UP` | Jump directly to the first region |
| `F`, then `DOWN` | Jump directly to the last region |
| `1` | Jump to `CONFIG 0` |
| `2` | Jump to `CALIBRATION` |
| `3` | Jump to `BOOT LOGO` |
| `4` | Jump to `RX/TX LOG` |
| `5` | Jump to the first firmware slot (`FW0`) |
| `6` | Jump to the first additional configuration bank (`CONFIG 1`) |
| `7` | Jump to the first multiboot state sector (`STATE A`) |
| `8` | Jump to the first page of the app pool |
| `9` | Jump to the first firmware-asset zone (`FW0 ASSETS`) |
| `0` | Jump to the security registers |
| `M` | Open the read-only dump of the region whose card is at the top |
| `EXIT` | Exit the application |

### Dump controls

The dump begins in hexadecimal mode with eight bytes per line. Text mode shows sixteen bytes per line and replaces non-printable bytes with a dot. The address at the start of every line is always hexadecimal.

![Flash Map dump in hexadecimal](images/flashmap-dump.png)

| Key | Action |
| --- | --- |
| `UP` or `DOWN` | Show the previous or next page; hold to repeat |
| `F`, then `UP` | Jump to the beginning of the region |
| `F`, then `DOWN` | Jump to the last page of the region |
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

