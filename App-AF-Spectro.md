> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-AF-Spectro/).

# AF Spectro

This page documents the `AF Spectro` overlay application for Fusion in firmware `v8.0.0`. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps), then launch it from `F + 7`.

`AF Spectro` analyzes the demodulated audio produced by the BK4829 receiver. It shows an audio spectrum or scrolling sonogram, peak hold, the strongest tones, two-tone level difference, and Bell 202 twist. It is not an RF spectrum analyzer and does not replace [Spectrum3D](./App-Spectrum3D).

![AF Spectro showing the two tones of a 1200 baud AFSK signal](images/afspectro.png)

## Views

| View | Purpose |
| --- | --- |
| `SPECTRO` | Smoothed spectrum with peak hold, frequency axis, strongest-tone information, and a short sonogram strip |
| `SONO` | Full-height scrolling sonogram for bursts, sweeps, voice, tones, and data signals |

The app can recognize the broad `1200 / 2200 Hz` energy pattern of Bell 202 sufficiently to measure twist, but it does not identify or decode APRS or any other protocol. A displayed twist such as `TW -5.1dB` is the high-tone level relative to the low tone.

## Controls

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 V3 or `LEFT` / `RIGHT` on UV-K1.

| Key | Action |
| --- | --- |
| `M` | Switch `SPECTRO` → `SONO` → hand off to AF Scope |
| navigation keys | Select an `80`, `60`, or `40 dB` display range and sonogram contrast |
| hold `*` | Freeze the current samples; the view may still be changed |
| `1` | Switch the receive-audio path between `STD` and `RAW` |
| `2` | Turn speaker audio on/off |
| `3` | Select `9.6`, `19.2`, or `38.4 kHz` sampling |
| `0` | Clear peak hold, sonogram, minimum/maximum frequencies, and twist average |
| `EXIT` | Save settings and exit |

At `9.6`, `19.2`, and `38.4 kHz`, the displayed spectrum covers approximately `0–4.8`, `0–9.6`, and `0–19.2 kHz`. A closed squelch leaves sonogram rows blank in `STD`; `RAW` ignores the squelch bit and continuously displays/plays the discriminator path. View, path, speaker, sample rate, and range are saved.

## Practical use

On a second receiver, AF Spectro can show the tone pair and twist of APRS or KISS TNC while their AFSK is transmitted. Use a lawful simplex test frequency, low power or a dummy load/attenuated connection, and adjust the transmitter only when authorized. The spectrum and sonogram are also useful for DTMF pairs, call tones, homing-beacon sweeps, voice, and unidentified data bursts.

On the last view, `M` starts [AF Scope](./App-AF-Scope) and carries the audio path, speaker state, and accumulated twist data. The app has no transmitter, protocol decoder, calibrated level/deviation display, recording, or USB sample stream.

## Related pages

* [AF Scope](./App-AF-Scope)
* [APRS](./App-APRS)
* [KISS TNC](./App-KISS-TNC)
* [Spectrum3D](./App-Spectrum3D)
* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
