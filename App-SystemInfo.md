> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-SystemInfo/).

# SystemInfo

This page documents the `SystemInfo` overlay application for Fusion in firmware `v8.0.0`. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps), then launch it from `F + 7`.

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 V3 or `LEFT` / `RIGHT` on UV-K1.

`SystemInfo` is a read-only diagnostic viewer for the running Fusion firmware and radio. It presents a smoothly scrolling report organized into seven sections:

| Section | Information shown |
| --- | --- |
| `FIRMWARE` | Edition, version, build date/time and commit |
| `SYSTEM` | MCU, CPU frequency, overlay ABI/API, uptime, temperature, reset source, Flash/RAM use and live memory statistics, clocks, protection, boot, watchdog, and Flash configuration |
| `BATTERY` | Voltage, estimated percentage, and configured battery type |
| `MEMORY` | Used channels and scan lists; channel counts by band, modulation, bandwidth, and selective-call type |
| `IDENTITY` | MCU unique-ID words |
| `CODE` | QR code for the firmware project |
| `WIKI` | QR code for this documentation |

![Firmware section of SystemInfo](images/systeminfo.png)

![System section of SystemInfo](images/systeminfo-system.png)

| Key | Action |
| --- | --- |
| `UP` or `DOWN` | Scroll one row; hold to repeat |
| `EXIT` | Exit the application |

Battery, uptime, temperature, and live memory values refresh while they are visible. Other keys have no action. `SystemInfo` does not modify radio settings. It is separate from the resident `SysInf` menu item, which provides a smaller firmware/build overview without installing an overlay app.

## Related pages

* [Menu](./Menu)
* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
* [UV Studio](./UV-Studio#apps)
* [Recent changes](./Recent-changes)

