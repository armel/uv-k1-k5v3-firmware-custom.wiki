> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-CW-Mem-Edit/).

# CW Mem Edit

This page documents the `CW Mem Edit` overlay application for Fusion in firmware `v8.0.0`. It edits the callsign and the custom messages assigned to keys `7`, `8`, and `9` in [CW Mem](./App-CW-Mem).

Install both applications with [UV Studio](./UV-Studio#apps). Open the editor with key `0` in CW Mem, or launch it directly from `F + 7`. Without CW Mem, the editor reports `Install CW Mem` and does not save.

## Controls

The main list contains `CALL`, `7`, `8`, and `9`.

![CW Mem Edit list](images/cwmemedit.png)

| Key | Action |
| --- | --- |
| Navigation keys | Select a row. |
| `M` | Edit the selected row. |
| `EXIT` | Save the list and leave. |

Text entry uses multi-tap keys. Short presses on `2` to `9` cycle through their letters; a long press enters the digit. `0` enters a space, `1` cycles punctuation, navigation moves the cursor, and `F` erases the preceding character. In the editor, `M` keeps the change and `EXIT` cancels it.

The callsign accepts up to 10 characters and each message up to 31. `CALL` edits the radio's `MyCall` setting, shared by every app that sends a callsign and also available in the Radio menu. It shows `Set MyCall` when empty. The new callsign is written when the app exits. Installing or updating CW Mem resets its editable message block to the packaged defaults.

## Related pages

* [CW Mem](./App-CW-Mem)
* [CW Keyer](./App-CW-Keyer)
* [Overlay applications](./Overlay-applications)
