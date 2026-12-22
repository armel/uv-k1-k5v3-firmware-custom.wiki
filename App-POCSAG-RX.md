> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-POCSAG-RX/).

# POCSAG RX

This page documents the `POCSAG RX` overlay application for Fusion in firmware `v8.0.0`. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps), then launch it from `F + 7`.

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 V3 or `LEFT` / `RIGHT` on UV-K1.

`POCSAG RX` receives `512` and `1200 baud` POCSAG pager transmissions simultaneously, including amateur DAPNET traffic. It identifies—but does not decode—`2400-baud` preambles. The app checks and corrects BCH-protected codewords, keeps the pages in external Flash (about 120 pages of 40 characters), and shows their address (RIC), function, signal level, age, and detected preamble rate. Select FM with wide bandwidth on the pager frequency before launching it.

![POCSAG RX showing a received page](images/pocsagrx.png)

| Key | Action |
| --- | --- |
| `UP` or `DOWN` | Scroll an overflowing page; at an end, select the newer or older page |
| `*` | Switch between normal and compact page views |
| `1` | Turn raw received audio on/off |
| `2` | Clear the pages, in Flash too, and the decoder counters |
| `3` | Switch the bottom row between page details and decoder statistics |
| `4` | Keep or discard tone-only pages; saved, off by default |
| `EXIT` | Exit the application |

Functions 1–3 are interpreted as text. Function 0 remains numeric by default, as specified by POCSAG, but is also decoded as 7-bit text: the text replaces the numeric view only when a conservative heuristic recognizes clean letters-and-spaces prose with several word-like groups and a clear score margin. Short, punctuated, numeric, or ambiguous non-standard pages remain numeric. A `?` marks characters from a codeword that could not be recovered. With key `4` enabled, pages containing no message are kept as `Tone Only`; a transmission whose message codewords arrived but could not be recovered is marked `Text Lost`. A bell in the status bar indicates that tone-only retention is enabled. Because corrupted shifted data can resemble an address without text, occasional false tone-only pages are possible.

Key `3` shows the rate of the last preamble (`512`, `1200`, or `2400`) plus decoder-lane counters. The `2400-baud` indication helps identify traffic that exceeds the usable audio bandwidth, but no 2400-baud page is decoded. New pages wake the backlight and flash the green LED twice. View, speaker, and tone-only settings are saved.

The page history survives `EXIT` and a switch-off; only pages not yet written are lost if the radio is switched off inside the app. When the log is full, the oldest half is dropped at once. Reinstalling or updating the app erases the history. The age is shown only for pages received since the radio was switched on.

## Related pages

* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
* [UV Studio](./UV-Studio#apps)
* [Recent changes](./Recent-changes)

