> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-Beam/).

# Beam

This page documents the `Beam` overlay application for the experimental `Labs` edition. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps-labs), then launch it from `F + 7`.

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 or `LEFT` / `RIGHT` on UV-K1. In the controls below, `UP/LEFT` and `DOWN/RIGHT` refer to these equivalent keys.

`Beam` transfers the selected VFO or memory-channel configuration between compatible radios. The sending radio transmits the channel data over the air; the receiving radio stores a valid packet in the first free memory.

| Key | Action |
| --- | --- |
| `UP/LEFT` or `DOWN/RIGHT` | Toggle between transmit (`BEAM TX`) and receive (`BEAM RX`) modes; also stop an active receive operation |
| `M` in TX mode | Send the selected channel configuration |
| `M` in RX mode | Start waiting for a Beam packet |
| `EXIT` | Stop receiving or exit the application |

The display reports `SENT`, `RECEIVED`, `MEM FULL`, or `ERROR` as appropriate. Only one received channel is committed per launch; exit and reopen Beam before receiving another.

## Related pages

* [AirCopy](./AirCopy)
* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
* [UV Studio](./UV-Studio#apps-labs)
* [Recent changes](./Recent-changes)

