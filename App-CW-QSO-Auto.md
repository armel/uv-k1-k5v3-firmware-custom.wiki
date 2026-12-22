> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-CW-QSO-Auto/).

# CW QSO Auto

This page documents the `CW QSO Auto` overlay application for Fusion in firmware `v8.0.0`. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps), then launch it from `F + 7`.

`CW QSO Auto` sends up to 16 personalized Morse messages. Each slot has a number, a display name, and message content. The app supports letters, digits, spaces, `/`, `?`, and a dynamic `{RST}` field. Personalization is packaged into the `.app` file with the offline editor supplied by the application author; installing a fresh default file overwrites that personalization, so keep the customized file as a backup.

![CW QSO Auto with message 01 selected](images/cwqsoauto.png)

CW QSO Auto does not use the `MyCall` setting: the callsign is part of the text of the messages, written with the offline editor.

## Controls

| Key | Action |
| --- | --- |
| Navigation keys | Select message `01`–`16`. |
| `PTT` | Send the selected message once. |
| Side key 1 | Repeat the selected message at the configured interval. |
| Side key 2 | Stop repetition after the current message. |
| `0`–`9` | Change the three RST digits; the default is `599`. |
| `M` | Open settings. |
| `EXIT` or paddle during automatic TX | Cancel immediately and shut down RF normally. |
| `EXIT` while idle | Save settings and leave. |

Settings include repeat interval, straight-key/paddle mode, iambic mode, speed, tone, break-in, paddle reversal, crystal correction, and speaker. The app also provides manual keying from its settings screen.

> [!CAUTION]
> This application can transmit and repeat automatically. Personalize every callsign/name placeholder before use, verify the selected frequency and power, and keep the radio attended so automatic transmission can be stopped immediately.

## Related pages

* [CW Keyer](./App-CW-Keyer)
* [CW USB](./App-CW-USB)
* [Overlay applications](./Overlay-applications)
