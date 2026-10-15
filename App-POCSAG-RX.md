> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-POCSAG-RX/).

# POCSAG RX

This page documents the `POCSAG RX` overlay application for the experimental `Labs` edition. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps-labs), then launch it from `F + 7`.

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 or `LEFT` / `RIGHT` on UV-K1. In the controls below, `UP/LEFT` and `DOWN/RIGHT` refer to these equivalent keys.

`POCSAG RX` receives `1200 baud` POCSAG pager transmissions, including amateur DAPNET traffic. It checks and corrects the BCH-protected codewords, keeps five text or numeric pages in RAM, and shows their address (RIC), function, signal level, and age. Select FM with wide bandwidth on the pager frequency before launching it.

| Key | Action |
| --- | --- |
| `UP/LEFT` or `DOWN/RIGHT` | Scroll an overflowing page; at an end, select the newer or older page |
| `*` | Switch between normal and compact page views |
| `1` | Turn raw received audio on/off |
| `2` | Clear pages and decoder counters |
| `3` | Switch the bottom row between page details and decoder statistics |
| `EXIT` | Exit the application |

The app supports `1200 baud` only. Function 0 is interpreted as numeric and functions 1–3 as text. A `?` marks characters from a codeword that could not be recovered. Tone-only pages and pages without text are not shown. Pages are discarded when the app exits; view and speaker settings are saved.

## Related pages

* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
* [UV Studio](./UV-Studio#apps-labs)
* [Recent changes](./Recent-changes)

