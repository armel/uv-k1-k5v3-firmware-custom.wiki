> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-ChannelBook/).

# ChannelBook

This page documents the `ChannelBook` overlay application for Fusion in firmware `v8.0.0`. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps), then launch it from `F + 7`.

`ChannelBook` is a visual browser for the active Multiconfig bank. It organizes memories into three directories and selects a channel on the current VFO without writing external Flash while the app is running:

* `Scan lists` shows named or populated scan lists and their live channel counts.
* `Alphanum index` groups named memories by their first character; unnamed memories appear under `NO NAME`.
* `Mem num index` groups memories into ranges such as `0001-0100` through `1001-1024`.

![ChannelBook listing memory channels](images/channelbook.png)

Empty groups are hidden. A channel list shows five rows with the memory name and frequency, in memory-bank order. Selecting a memory and leaving the app makes it the active memory on the current VFO.

## Controls

| Key | Action |
| --- | --- |
| Navigation keys | Move through directories, groups, or channels; hold to repeat. |
| `M` | Open a group, confirm direct number entry, or use the selected memory. |
| `F` | Cycle between scan-list, alphanumeric, and memory-number directories. |
| `0`–`9` | Start or continue direct memory-number entry. |
| `*` | Delete the last entered digit. |
| `EXIT` | Delete a digit, return to the directory, or quit. |

The active directory, selected group, view, and memory are restored at the next launch.

## Related pages

* [Overlay applications](./Overlay-applications)
* [Multiboot and Multiconfig](./Multiboot-and-Multiconfig)
* [Scanning](./Scanning)
* [UV Studio](./UV-Studio#apps)
