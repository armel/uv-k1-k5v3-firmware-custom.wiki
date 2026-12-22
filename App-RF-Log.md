> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-RF-Log/).

# RF Log

This page documents the `RF Log` overlay application for Fusion in firmware `v8.0.0`. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps), then launch it from `F + 7`.

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 V3 or `LEFT` / `RIGHT` on UV-K1.

`RF Log` shows what the radio received and transmitted, newest first. In v8 it replaces the log screen that was built into the firmware.

![RF Log listing receptions and transmissions](images/rflog.png)

## Turn the log on

Set `RfLog` to `ON` in the `Radio` menu. It is `OFF` by default, and nothing is logged until you turn it on. The app can show and clear an existing log even when `RfLog` is `OFF`.

You can also open the app with a key assigned to the `RF LOG` action. The action shows `N/A` while the app is not installed.

## Display

Each row has its number, the channel name or frequency (bold for a transmission), `RX` or `TX`, and a detail. A horizontal line marks the start of a session: a power-on, or the moment `RfLog` was turned on.

## Controls

| Key | Action |
| --- | --- |
| `UP` / `DOWN` | scroll; hold to repeat |
| `F`, then `UP` / `DOWN` | go to the first or last row |
| `*` | change the detail: duration, S-meter peak (RX) or power (TX), lowest battery voltage |
| `M` | filter: `ALL`, `RX`, or `TX` |
| hold `M`, then hold `M` again | clear the log; any other key cancels |
| `EXIT` | quit |

## Storage

The log keeps 1024 entries in external Flash and survives a switch-off. The oldest entries are overwritten first. The app shows the 512 most recent transmissions and receptions. Nothing is logged while the app is open.

[UV Studio](./UV-Studio#rf-log) can show the activity live and export the log to CSV.

## Related pages

* [Menu](./Menu)
* [UV Studio](./UV-Studio#rf-log)
* [Button functions](./Button-functions#rf-log-action)
* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
