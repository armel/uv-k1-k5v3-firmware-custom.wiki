> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-ToneCall/).

# ToneCall

This page documents the `ToneCall` overlay application for the experimental `Labs` edition. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps-labs), then launch it from `F + 7`.

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 or `LEFT` / `RIGHT` on UV-K1. In the controls below, `UP/LEFT` and `DOWN/RIGHT` refer to these equivalent keys.

`ToneCall` sends an editable sequential selective call of up to eight digits using `ZVEI-1`, `ZVEI-2`, `CCIR-1`, or `CCIR-2`. Four presets are stored in the app. The call uses the selected channel's normal transmit frequency, power, and CTCSS/DCS setting, then the app returns to receive so that an acknowledgement can be heard.

One intended use is Canal E, the Alpine emergency channel, where the locally specified five-tone code is sent once before voice communication. Other ZVEI and CCIR systems have different purposes and rules; the app contains no fixed code and does not determine whether a transmission is authorized.

| Screen | Key | Action |
| --- | --- | --- |
| Preset list | `UP/LEFT` or `DOWN/RIGHT` | Select one of the four presets |
| Preset list | `M` or `PTT` | Send the selected call |
| Preset list | `F` | Edit the selected preset |
| Listen | `M` or `PTT` | Send the same preset again |
| Listen | `UP/LEFT` or `DOWN/RIGHT` | Return to the preset list |
| Either | `EXIT` | Exit the application |

In the preset editor, number keys append up to eight digits, `F` deletes the last digit, `*` selects the tone standard, `M` keeps the preset, and `EXIT` discards the draft. The app stores changed presets when it exits and remembers the last selected preset.

Assign the programmable `TONE CALL` action to `F1Shrt`, `F1Long`, `F2Shrt`, `F2Long`, or `M Long` to launch the installed app directly. The action shows `N/A` until a compatible ToneCall app is installed; triggering it without the app gives the normal error beep. See [Button functions](./Button-functions#tone-call-action).

> [!WARNING]
> ToneCall transmits as soon as `M` or `PTT` is pressed. Verify the selected channel, code, tone standard, power, antenna, and applicable operating rules. Sequential calls used by emergency or professional networks must not be sent without authorization.

## Related pages

* [Button functions](./Button-functions#tone-call-action)
* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
* [UV Studio](./UV-Studio#apps-labs)
* [Recent changes](./Recent-changes)

